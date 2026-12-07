# Architecture

Printty is one Go binary with six parts: web server, users and auth, job queue, print backend, status monitor and notifier. Each OS's printing code sits behind one interface and is chosen at build time.

## Components

| Part | Package | Responsibility |
| --- | --- | --- |
| Web server + UI | `internal/server`, `internal/web` | HTTP API, uploads with size limits, embedded static UI (`go:embed`) |
| Users and auth | `internal/auth` | Accounts, roles, invites, sessions, guest requests, approval policy |
| Job queue | `internal/queue` | Persist jobs to disk, run the job state machine, retry held jobs |
| Print backend | `internal/printer` | List printers and capabilities, print a job with options |
| Status monitor | `internal/status` | Decide whether each printer is really ready, from several signals |
| Notifier | `internal/notify` | Telegram Bot API and SMTP email, with a cooldown so one outage sends one message |
| Print worker | `internal/worker` | Runs rendering and printing in a short-lived child process (`printty worker`) |
| Memory trim | `internal/memtrim` | GC, return freed memory to the OS, trim the working set after work |
| Store | `internal/store` | Users, sessions, invites, jobs, settings in one JSON file, atomic writes |
| Config | `internal/config` | Environment variables and `printty.env` |
| Entry point | `cmd/printty` | Flags, `worker` mode, `service` and `tray` commands |

## Target hardware (v1)

**Canon G1010 series** on Windows 11, USB (`USB001`), Canon driver. Colour inkjet, paper up to A4/Legal (A4 is Printty's default), photo sizes (4x6, 5x7, L, 2L). **No automatic duplex unit**: the driver's "Duplex" is Canon's manual mode, so Printty runs manual duplex itself (below). USB means Windows usually reports "Idle" even when the printer is off, so the stuck-job signal is the main offline detector.

For other printers, see the [compatibility guide](COMPATIBILITY.md).

## Users, roles and approval

| Role | How they get in | Printing |
| --- | --- | --- |
| Admin | Created on first run (setup screen on the host or a one-time setup code printed to the console) | Prints directly; approves or rejects others; manages users and settings |
| Member | Invite link or QR code made by the admin (single use, expires in 7 days); sets a name and password | Sends requests. Per member: `needs approval` (default) or `trusted` (auto-approved) |
| Guest | Optional, off by default. No account: enters a name and an optional note | Every request needs approval; rate-limited per IP (default 3 per hour); max pages per request |

- Passwords hashed with argon2id (`golang.org/x/crypto`). Sessions are random 32-byte tokens in an `HttpOnly`, `SameSite=Lax` cookie (`Secure` over HTTPS), stored only as SHA-256 hashes and revocable. Lax rather than Strict so links from Telegram and the share sheet arrive signed in. Passkeys are a later option.
- Admins can disable a member, revoke their sessions, or switch them between `needs approval` and `trusted`.
- Every request records who sent it (user or guest name + IP), and the job history shows it.

## Job lifecycle

```
submitted ──► pending_approval ──► approved ──► queued ──► printing ──► done
   │                 │                            │  ▲        │   ▲
   │ (admin/trusted) ▼                            ▼  │        ▼   │ (admin taps Continue)
   └──────────► approved              rejected   held     awaiting_flip
                                       expired   (printer   (manual duplex:
                                                  offline)   odd pages done)
                                                                  printing ──► failed
```

- `pending_approval` is the request inbox. Approving is the admin's signal that the printer is ready (powered on, paper loaded). Requests not acted on expire after a configurable time (default 24 h) and their files are deleted.
- `held` jobs resume automatically when the status monitor reports the printer ready.
- The requester sees their job's state live on the Queue screen (the page refreshes its job list every few seconds while visible).
- Uploaded files are deleted when a job reaches `done` or `failed`, and by a sweep after a configurable age.

## Memory budget: the worker process

The server must idle under 20 MB. Rendering a PDF loads Windows' PDF engine (Direct2D) and the printer driver, which leave about 100 threads and 200 MB committed behind if they run in the server. So the server never renders or loads drivers:

- `printer.NewLight()` gives the server printer names, status and spooler checks only (no `DeviceCapabilities`).
- Page counts, printer capabilities and printing run in `printty worker`: the same binary, started per job, JSON request on stdin, JSON reply on stdout, then exit. Capabilities are cached in the server after the first ask.
- The server also calls `debug.SetMemoryLimit(24 MB)`, `SetGCPercent(50)`, and trims its working set after jobs.

Measured on Windows 11 after two jobs: 3.4 MB working set idle, 5.9 MB while serving a page, 19 threads. A crashing printer driver only takes down the worker.

## Running in the background (Windows)

- `internal/service` uses `golang.org/x/sys/windows/svc` (no new dependency). `printty service install` creates an auto-start (delayed) service running as LocalSystem with restart-on-failure, and a Private-profile firewall rule for the program and port. If not elevated, the command re-runs itself through `ShellExecuteEx` "runas" (UAC).
- From the web UI, the admin presses **Install as a Windows service**: the user-run copy launches the elevated installer with `-start -result <file>`, waits for "ok", shows a switching page and exits; the installer waits for the port to free up, then starts the service.
- A service removes itself with `RemoveSelf` (delete + firewall rule + tray entry) and exits after replying.
- Tray icon (`internal/tray`, raw `Shell_NotifyIcon` + a hidden window, no dependency). A copy started by hand or at sign-in shows the icon itself (Exit stops it). A service lives in session 0 and can't, so install writes an HKLM `Run` entry for `printty tray -addr …`, started in every user's session: it polls the service state every 5 s through the SCM (grey icon when stopped) and quits when the service is gone. Install also sets the service DACL so interactive users (IU) may start and stop it, so the tray needs no UAC prompt. The icon is scaled from the embedded 192 px PNG to the tray size at startup (per-monitor DPI aware). Cost: about 1.6 MB and 2 threads in the server; the helper idles at about 2 MB.
- Start at sign-in writes `HKCU\...\Run\Printty` = `printty.exe -background -addr … -data …`; background mode detaches the console and logs to `<data>/printty.log`.
- Verified: `Windows.Data.Pdf` works in session 0 as LocalSystem (self-test), and the service sees the user-installed Canon G1010. Inside the service the Windows default printer is a different one, so Printty always uses its saved printer.

## Print backend interface

```go
type Backend interface {
    Printers(ctx context.Context) ([]Printer, error)          // name, default, capabilities
    Print(ctx context.Context, job Job) error                  // file + Options
}

type Options struct {
    Copies    int
    Pages     string     // "1-3,5", empty = all
    Duplex    Duplex     // Simplex | LongEdge | ShortEdge
    Color     bool       // false = monochrome
    PaperSize string     // "A4" (default), "Letter", "4x6", ...
}
```

`Printers()` reports each printer's capabilities, including whether duplex is automatic or manual only. The UI shows only the options a printer supports.

### Manual duplex

For printers without a duplex unit (the G1010):

1. Print the odd pages (1, 3, 5, …).
2. Job goes to `awaiting_flip`; the admin is notified: "Flip the stack and put it back in the tray, then tap Continue."
3. Print the even pages. The order and rotation needed for the reinsert depend on the printer's paper path, so they are a per-printer setting, set once with a two-page calibration print in Settings.
4. Odd sheet count: the last front gets a blank back, so fronts and backs pair up one to one and no back shifts by one.
5. Order: the stack is turned over between the passes, so the backs feed in the order the fronts printed. Reversing both passes (or neither) always pairs every back with its front; the setting "Print manual flips last page first" (on by default) only decides how the finished stack comes out. It's right for drivers that print a job last page first, like Canon's: sheet 1 prints first on both passes, and the finished stack, turned over, reads from page 1. The blank back then prints last, so a driver that skips blank pages changes nothing. `TestManualDuplexPaperPath` follows the paper for both kinds of driver.

### Windows (`printer_windows.go`)

1. PDF to page images: `Windows.Data.Pdf` (WinRT, built into Windows 10/11), called from Go through COM/WinRT interop. No bundled PDF engine.
2. Images (JPG/PNG): decoded with Go's standard library; skip step 1. iPhone HEIC/HEIF photos are converted to JPEG in the browser before upload (`editor.js`, Safari decodes them; the server never sees HEIC). If the browser cannot decode HEIC, the page says so.
   Several photos sent together are first combined into one PDF, a page per photo (`internal/printer/photos.go`, in the worker): JPEGs are embedded as they are (`DCTDecode`), PNGs stored losslessly (`FlateDecode`, with a soft mask for transparency), each page sized as the photo at 300 dpi. From then on the job is an ordinary PDF on every OS, with `Job.Photos` set so the editor offers photo controls.
3. Printing: Win32 via `golang.org/x/sys/windows` — `OpenPrinter`, `DocumentProperties` to get and modify the printer's `DEVMODE` (`dmDuplex`, `dmColor`, `dmPaperSize`, `dmCopies`), `CreateDC`, `StartDoc`/`StartPage`, `StretchDIBits`, `EndPage`/`EndDoc`.
4. Pages are rendered at the printer's DPI (300 by default) and scaled to the printable area.

Risk to retire in phase 0: `Windows.Data.Pdf` must work in a service running in session 0 with no user logged in.

### Linux and macOS (`printer_unix.go`)

`lp -d <printer> -n <copies> -P <pages> -o sides=<one-sided|two-sided-long-edge|two-sided-short-edge> -o print-color-mode=<color|monochrome> -o media=<size> <file>`. Printer list and status from `lpstat`. CUPS renders PDFs itself.

By default Printty composes the finished sheets itself (`compose.go`, in the worker): with pdfcpu it turns each source page into a form XObject (still vector) and places it on new pages the size of the paper, exactly where `layout.go` says, with a 0.17 in edge. CUPS then prints that file as it is (`-o print-scaling=none`, no `-P` or `number-up`). Page order, turned pages, 3/8/all per sheet, dragged photos and the binding margin all print as previewed, like on Windows. If a PDF can't be composed (damaged, password-protected), the job falls back to the next mode instead of failing.

The owner can switch this off in Settings ("Who lays out the pages: the print system", `Settings.SystemLayout`). CUPS then lays pages out itself and some of the shared layout is approximate: pages print in document order, "all on one sheet" and 3 or 8 per sheet become the next `number-up` CUPS supports (2, 4, 6, 9, 16), dragged positions are not applied, and the binding margin isn't offered.

### Later: direct IPP

For network printers that accept `application/pdf`, send the file over IPP with the same options as standard IPP attributes. Skips rendering on every OS.

## Status monitor

A printer is "ready" only when all available signals agree:

| Signal | Source | Catches |
| --- | --- | --- |
| OS status | WMI `Win32_Printer` (`PrinterStatus`, `WorkOffline`, `DetectedErrorState`) / `lpstat -p` | Paper out, error, paused, offline (when the OS knows) |
| Stuck job | Our own job sitting in the OS spooler longer than a threshold | USB printers switched off while Windows still says "Idle" |
| Reachability | TCP connect to port 631/9100 for network printers | Network printer off or unplugged |

When a printer goes not-ready while jobs are queued or printing, the queue holds them and the notifier fires once (cooldown per printer).

## Notifications

Events that notify the admin:

| Event | Message | Actions |
| --- | --- | --- |
| Incoming request | "Sam wants to print report.pdf: 6 pages, colour, A4, 2 copies" | Approve, Reject |
| Incoming job from admin/trusted member | "Printing report.pdf for Sam (6 pages). Make sure the printer is on." | none |
| Printer offline with jobs waiting | "Canon G1010 seems off. 2 jobs waiting." | none |
| Manual duplex flip | "Flip the stack for report.pdf, then tap Continue." | Continue, Cancel |
| Job printed (on by default) | "Printed: report.pdf", and for a manual flip "Turn the stack over: page 1 is on top." | none |
| Job failed (on by default) | which job, why | none |

Channels:

- **Telegram** (primary): `sendMessage` with an inline keyboard for the actions. Button presses arrive through **long polling** (`getUpdates`), so no public webhook or open port is needed. Only presses from the configured admin chat IDs are accepted; each callback carries a signed, single-use token.
- If the bot already has a webhook (another app such as n8n uses it), Telegram delivers button presses there. Printty checks `getWebhookInfo` at startup and, if a webhook is set, sends link buttons that open the Requests page instead of callback buttons, and doesn't poll.
- **Web Push** to the admin's installed PWA: planned, not built yet.
- **Email** (fallback): plain SMTP with STARTTLS; no actions, just a link.
- Requesters are told the outcome in the web UI (and by push, if they installed the PWA).
- Messages are short and actionable. Offline alerts have a per-printer cooldown so one outage sends one message.

## PWA and share target

The UI is an installable Progressive Web App, so people can share files to Printty from other apps.

- `manifest.webmanifest`: name, icons, `display: standalone`, and a `share_target`:
  ```json
  "share_target": {
    "action": "/share",
    "method": "POST",
    "enctype": "multipart/form-data",
    "params": { "title": "title", "text": "text", "files": [{ "name": "file", "accept": ["application/pdf", "image/jpeg", "image/png"] }] }
  }
  ```
- `POST /share`: the server stores the shared file (or several shared photos, combined into one PDF) as a **draft** (not yet a job), then redirects `303` to `/print?draft=<id>`, where the person picks options and confirms. Shared files never print without that confirmation. Drafts expire after an hour.
- Auth: if the session cookie is missing on `/share`, the server keeps the draft, redirects to login (or to the guest form, if guests are enabled), and returns to the draft afterwards. A shared file then follows the same approval rules as an upload.
- Service worker (`sw.js`): caches the app shell so the PWA opens instantly and shows "Printty is unreachable" when the server is down, instead of a browser error. It does not cache API responses or uploaded files.
- Platform support: Web Share Target works in Chrome/Edge on Android and desktop. iOS Safari can install the PWA but does not support share targets; iOS users upload from the page (a later option is an iOS Shortcut that posts to `/share`).

### HTTPS is required

Service workers, installation and share targets only work on a secure origin. `http://<LAN IP>` is not one. Options, in order of preference:

1. **Tailscale HTTPS**: `tailscale cert` issues a publicly trusted certificate for `<machine>.<tailnet>.ts.net`. No setup on phones beyond the Tailscale app; also gives remote access. Recommended default.
2. **Own domain + Let's Encrypt DNS-01**: e.g. `printty.example.com` resolving to the LAN IP; Printty renews the cert via the DNS provider's API. Trusted everywhere, no app needed.
3. **Local CA** (self-signed root installed on each device): works offline, but installing a root on phones is awkward (iOS needs a profile + trust toggle). Last resort.

Printty serves HTTPS itself (`crypto/tls`), loading the cert from a configured path and reloading it on change; plain HTTP on the same port only redirects to HTTPS.

## Security

- LAN only by default; bind address configurable. Remote access through Tailscale, never port forwarding.
- Every endpoint except login, invite redemption, the guest request form (when enabled) and static assets requires a session. Roles are checked on the server for every action.
- CSRF: `SameSite=Lax` cookies, plus every POST is rejected when `Origin` names another host or `Sec-Fetch-Site` is `cross-site`. The share target is the one exception: it only creates a draft that a signed-in person or guest must confirm.
- Strict CSP (`default-src 'self'`, no inline scripts or styles), `X-Frame-Options: DENY`, `nosniff`.
- Login and guest endpoints are rate-limited per IP.
- Upload limit (default 50 MB), allow-list of content types checked by magic bytes, files stored outside the web root with random names.

## Storage

A data directory (`%ProgramData%\Printty` on Windows, `/var/lib/printty` on Linux, `~/Library/Application Support/Printty` on macOS) holds `state.json` (users, hashed sessions and invites, jobs, settings, a signing secret) and `files/` (uploads under random names). No database server. Finished jobs are pruned after 72 hours; their files are deleted as soon as they finish.

## Build

- `CGO_ENABLED=0` everywhere; platform code split by build tags (`_windows.go`, `_unix.go`).
- Release targets: `windows/amd64`, `windows/arm64`, `linux/amd64`, `linux/arm64`, `darwin/arm64`.
- The UI font (Chivo Mono, SIL OFL) is embedded in the binary; the UI never loads anything from the internet.
