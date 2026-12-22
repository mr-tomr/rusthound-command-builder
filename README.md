# RustHound-CE Command Builder

### 🔗 [Open the live tool](https://mr-tomr.github.io/rusthound-command-builder/)

A single-file, client-side HTML tool for building correct **RustHound-CE** Active Directory collection commands. Pick a transport, authentication method, and collection scope; the page validates inputs and produces a ready-to-run invocation — plus output handling and a plain-English "steps taken" narrative you can download straight into a lab report.

> Collecting through a pivot first? The [Ligolo tunnel command builder](https://mr-tomr.github.io/ligolo-command-builder/) builds the tunnel (and has an inline RustHound step).

No build step, no dependencies, no server. One HTML file with inline CSS/JS that runs entirely in the browser.

> **Heads up:** clicking the `index.html` link from the GitHub file browser will **not** run the page — GitHub shows HTML as source. Use the live link above (GitHub Pages), or download the file and open it locally.

## Enabling GitHub Pages (fork)

Pages is deployed from `main` / root and the repo's **Website** link points at the live URL. For a fork, enable it under **Settings → Pages → Deploy from a branch → `main` → `/ (root)`** — because the file is named `index.html`, the URL loads it directly.

## What it does

1. **Collects the parameters** — domain, transport (LDAP/ADWS), channel (StartTLS/LDAPS), DC IP/FQDN, port override, auth method (password, NT hash, Kerberos, PFX, PEM cert), collection method, output dir, timeouts, workers, LDAP filter, and option toggles.
2. **Validates** — required domain, IPv4 DC IP, port range, NT-hash format, certificate-file presence, numeric ranges — with inline errors.
3. **Generates a correct `rusthound-ce` command** using canonical long flags, shell-quoting credentials (dropped automatically in `cmd.exe` mode), and adds a Kerberos `KRB5CCNAME` line or a certificate-auth note when relevant.
4. **Load Example** fills a valid sample so you can see it work end-to-end.
5. **Download Steps Taken** exports a dated narrative `.txt` report.

## Notable behavior

- Certificate auth (`--pfx`, `--crt`/`--key`) drops the username (the DC maps the cert to an account) and shows a note that StartTLS is used unless LDAPS is selected, and that SMB modules are skipped in cert mode.
- `cmd.exe` shell mode removes single quotes (cmd.exe chokes on them) and defaults the binary to `rusthound-ce.exe`.
- Defaults favor a complete lab census: `All` collection, 365-day computer expiry, raised timeouts, modest worker count — so aged or slow hosts aren't silently skipped.

## Why this is safe to run

Static, offline-first HTML — no backend, analytics, external scripts/fonts, and no data leaves the browser. Read the file top to bottom before trusting it; it's vanilla HTML/CSS/JS.

## Intended use

Lab and training environments to learn the correct RustHound-CE workflow and document it. Not a replacement/wrapper for RustHound-CE — see [RustHound-CE](https://github.com/g0h4n/RustHound-CE).

## Contributing

Issues and PRs welcome — additional auth/transport combinations or report-format tweaks.

## License

MIT — see [LICENSE](LICENSE).
