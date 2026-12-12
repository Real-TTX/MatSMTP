# MatSMTP: notes for working in this repository

An SMTP relay (smarthost) with rules, a queue over stored SMTP accounts, sender rewriting and webhooks: ASP.NET Core 10 Razor Pages, EF Core 10 on **SQLite**,
one container (web **2525**; SMTP 2025/2587/2465 inside, 25/587/465 outside). The user-facing text is **German**; code, comments and docs are English.
The infrastructure (setup, sign-in, TOTP, sessions, backup with NAS, UI kit) came from `../MatBill` / `../KommasKorrektus` and keeps their style: when in doubt,
look there. The look follows `../MatDesign` (MatUi toolkit, rule book).

## Commands

```powershell
./scripts/redeploy.ps1            # always: rebuild the image and redeploy the dev stack (web 2525, sqlite-web 2526, Mailpit 2527 / SMTP 2528)
./scripts/redeploy.ps1 -Fresh     # the same with an empty volume (setup page again)
dotnet build MatSmtp.slnx         # build locally BEFORE a redeploy: a compile error otherwise shows up as "docker compose failed"
dotnet test MatSmtp.slnx          # everything in memory: SQLite in a temp folder, the SMTP receiver on free ports, a fake upstream (FakeUpstream), a webhook receiver
./scripts/check-matui.ps1         # is there news in MatDesign for the toolkit copy in wwwroot/ui?
./scripts/sync-matui.ps1 -Archive <matui.zip> -Commit <sha>   # take a new toolkit version
NODE_PATH=<folder with playwright-core>/node_modules node tools/icons.js   # PNG icons from logo.svg / img/icon-maskable.svg (Playwright's headless shell)
```

Test and look at changes by **rebuilding the container and redeploying the stack**, not with a watcher. Wait for `http://localhost:2525/health`. A real mail:
`curl --url smtp://localhost:2025 --user <relay user>:<password> --mail-from a@example.com --mail-rcpt b@example.org -T mail.txt` (SMTP account "mailpit", port 1025,
no TLS, no auth catches it). Only the loopback relays without a sign-in; from the host into the dev stack the client is the Docker gateway (`tests/e2e/flow.js` adds
`172.16.0.0/12` to the trusted networks of the dev stack for its plain mails).
A migration: `dotnet ef migrations add <Name> -p src/MatSmtp -s src/MatSmtp -o Data/Migrations` (`dotnet tool restore` first).

## Layout

- `src/MatSmtp.Core`: no web types. `Relay/` = `AddressPattern` (the patterns of rules), `IpNetwork(s)` (CIDR), `RuleEngine` + `SenderRewrite` (the decision),
  `RetrySchedule`, `WebhookSignature`, `Dkim` (record name/value, keys, which key signs a From domain, comparing the DNS answer); `Security/` (TOTP, password
  hashing). Covered by `tests/.../Core/RelayRuleTests.cs` and `DkimTests.cs`.
- `src/MatSmtp/Services/Relay/`: `SmtpListener` (hosted, SmtpServer library: endpoints, trusted networks / AUTH, restarts on a change of the settings),
  `RelayService` (receive: parse, rules, rewrite, Received header, spool file, message row with history, webhook deliveries), `DeliveryService` + `DeliveryWorker`
  (the spooler: MailKit, limits, retries, permanent vs temporary), `WebhookService`, `SpoolStore` (`{data}/spool/yyyy/MM/dd/<guid>.eml`, keys checked before they
  become paths), `CertificateService` (uploaded PFX/PEM or a kept self-signed one), `SpoolSignal`, `DkimService` (the keys for the pages, the DNS lookup, and
  `SignAsync`: the spooler signs as the **last** change before sending, after the forced sender of the account; the message is prepared for 7 bit first, so MailKit
  does not re-encode it and break the signature).
- `Pages/`: `Index` (overview), `Messages/` (list + queue share `MessageListModel` and `_MessageList`, `Details`), `Rules/`, `RuleTest`, `Accounts/`, `RelayUsers/`,
  `Webhooks/`, `Dkim/`, `Tools/Send`, `Share/Index` (`/s/{token}`, anonymous), `Admin/` (Smtp, Delivery, Users, Shares, Backup, Security, Connections, Activity, System), `Account/`.
  `Admin/Connections` is only MatPlatform's `<mat-connections />` (the Connections area; its forms post to `/api/connections/form`, `ConnectionsAccess` = administrators).
- `Services/Relay/` also holds the business layer of the pages: `RelayUserService` (pages, management API, the bindings of `mail.smtp`, SMTP AUTH), `AccountService`, `RelayStatusService`
  (overview, menu badges, platform tiles and health), `RelaySettingsService` (the platform settings), `MessageService`. **No `MsDbContext` or EF LINQ in a page model,
  an endpoint or a view**: a page calls a service.
- `Api/ManagementApi.cs`: the engine API `/api/v1` for Mattiverse (key `MATSMTP_API_KEY`, see README; `SendPort` = the port and TLS mode an app in the Docker network uses).
  `Platform/`: `SmtpPlatform` (the MatApiDefinition and its values; contract 2: provides `mail.smtp`, consumes `identity.oidc` optionally), `SmtpBindings` (the
  `IMatBindingHandler` of `mail.smtp`: a binding is a relay user of the API made by `RelayUserService.UpsertBindingAsync`, the values are host/port/TLS/user/password/from)
  and `SmtpIdentityUsers` (sign-in through MatIdentity). `MatPlatform/` is a **copy** from MatDesign (`node tools/matplatform-copy.js` there, 2.1.0): never edit it here.
  The shared Connections area speaks German like the pages: `UiLanguage = _ => "de"` in the AddMatPlatform options (MatPlatform 2.2.0); the culture stays invariant.
- `UiKit/` (table with optional selection, toolbar, pager, shell/menu, labels), `Controls/` (tag helpers `ms-*`), `wwwroot/` (app.css, app.js, `ui/` = MatUi copy).

## Conventions

- **Database**: SQLite in `{data}/db/matsmtp.db`, WAL, tables PascalCase, `Id` long (SQLite INTEGER = 64 bit), audit columns `CreateDate/CreateUserId/UpdateDate/UpdateUserId`
  (filled by `MsDbContext`), `UpdateState` (0 deleted, 1 created, 2 updated) for soft delete (`ISoftDeletable`: User, SmtpAccount, RelayUser, Webhook, Rule), enums as text,
  a `Token` uuid for what acts as a secret (`UserSession`, `ShareLink`). JSON is for configuration (`{data}/config/app.json`: Server, Smtp, Delivery, Security, Backup);
  logic lives in the database. Search uses `EF.Functions.Like(x, Like.Contains(text), Like.Escape)` (no ILIKE in SQLite).
- **Rules** are evaluated like a firewall (`RuleEngine`): every matching rule applies its changes, the first with a decision (Relay, WebhookOnly, Reject, Drop) ends it,
  no decision = default account. Keep the engine pure and tested; pages and the receiver only map entities to `RuleSpec` (`RelayService.ToSpec`).
- **Never lose a message**: content first (spool file), then the row; a message being sent is `Sending` (conditional update), `RecoverAsync` puts it back after a crash.
  5xx = permanent, everything else is retried. Webhook deliveries are rows too (survive restarts).
- **UI**: the look is `airy` (`data-look` on `<html>` in every layout, MatDesign rule COLOR-12); lists = toolbar (search, filter, sort) above, table, pager directly below, actions below on the left (delete spaced apart with `mat-btn-row__spacer`);
  create / edit on a separate page; buttons in one row positive to negative (`ms-buttons`). Dependent fields with `show-if` / `data-show-if` (hidden fields are disabled
  and not posted). No inline scripts or styles (CSP); a value that is data is a `data-*` attribute that `app.js` turns into a custom property (`data-bar`). Icons from the
  sprite (`Ui.Icon`); `IconTests` checks every name. A toolkit switch hides its checkbox: browser tests click the `label.mat-switch`.
- **No open relay**: without signing in only from `Smtp.TrustedNetworks` (default: the loopback only; Docker's userland proxy makes internet clients look like
  172.17.0.1). **AUTH without TLS** only on the internal port `Smtp.Port` (2025, not published by Mattiverse) and there only from `Smtp.PlainAuthNetworks`
  (default: private ranges, the Docker network); submission and TLS port always need TLS. EHLO offers AUTH per session (`SmtpListener.CommandFactory`), an AUTH
  that was not offered is answered 538. A relay user's allowed senders are checked for the envelope and the header From.
- **Colour**: the registry's sun yellow `#f5b800` with dark text on it (`#0b1020`) and a dark amber for links (`#8a6100`), from the toolkit (`matui.apps.css`); the logo SVGs
  use the same, the PNGs come from `tools/icons.js`.
  Colour is never the only signal (pills carry words and icons).
- **Formatting**: invariant request culture; numbers and dates for people with `Fmt` (de-DE).
- **Razor**: `@` in a German hint must be written `@@`; Razor encodes `ü` as an entity (tests use `AppFixture.TextAsync`).
- **Code**: little nesting, early returns, several related business functions per class are fine; Microsoft C# guidelines; comments say *why*.

## Gotchas

- Shell strings with backticks, `$"`, apostrophes or `$$` get mangled by the tool that runs Bash (heredocs fail on them): write files with the editor tools.
- The dev compose mounts the volume into sqlite-web at `/matsmtp`, never `/data`: the image would copy its root-owned `/data` into a fresh volume and the app could not write.
  sqlite-web runs as uid 1654 (the app user) for the same reason.
- SmtpServer 11: `EndpointListener` has no public constructor (no custom listener factory); the receiver binds IPv4 `0.0.0.0`. A filter refuses with
  `SmtpResponseException`; MailKit reports a 530 as `ServiceNotAuthenticatedException`.
- The namespace `MatSmtp.Pages.Dkim` hides the class `MatSmtp.Core.Relay.Dkim` in the pages: they use the alias `DkimRules`.
- A minimal API takes a method `BindAsync` on the type of a parameter for its own binding (and fails at startup when it does not fit): a service that endpoints
  inject never has a method of that name (`RelayUserService.UpsertBindingAsync`).
- A refused POST (an empty 403) is shown by re-executing the same POST on `/Error`: that page ignores the anti-forgery token, else the answer becomes 400.
- On Windows a certificate for TLS needs a persisted key (`CertificateService.KeyFlags`); in the container keys stay ephemeral.
- SMBLibrary only talks SMB over TCP port 445. The dev compose has an explicit subnet (`10.253.26.0/24`).

## Git

Branches: `main` (release), `dev` (development). Commit and push **under the user's name** only: no `Co-Authored-By` trailer, no "Generated with" line (the global rule of
the user overrides any default). Versions: release `<major>.<minor>.<build>-<date>`, dev `nightly-<build>-<date>`, local `local-<date>` (`Directory.Build.props`, set by the
GitHub action). Screenshots in `docs/images` show sample data only.
