# CLAUDE.md

## Repository Overview

Fork of [`SwiftOnSecurity/sysmon-config`](https://github.com/SwiftOnSecurity/sysmon-config) containing a Microsoft Sysinternals Sysmon configuration template (`sysmonconfig-export.xml`, schema `4.50`, source version `74`, requiring Sysmon 13 or higher).

- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`). Preserve upstream attribution to `SwiftOnSecurity/sysmon-config` in `sysmonconfig-export.xml` and `README.md`.
- **Remotes:** `origin` (`svetlyobg/sysmon-config`) and `upstream` (`SwiftOnSecurity/sysmon-config`).

## Editing `sysmonconfig-export.xml`

- **Encoding & newlines:** Keep UTF-8 (no BOM) and UNIX (`LF`) line endings.
- **XML escaping:** Escape ampersands as `&amp;` — raw `&` breaks Sysmon XML parsing.
- **Literal matching only:** Sysmon does not support wildcards (`*`), alternate characters, or RegEx inside filter values.
- **Supported filter conditions:** `is`, `is not`, `contains`, `contains any`, `contains all`, `excludes`, `excludes any`, `excludes all`, `begin with`, `end with`, `less than`, `more than`, `image`.
- **Registry key prefixes:** Under schema `3.30+` (including `4.50`), use `HKLM`, `HKCR`, or `HKU` (Sysmon has no `HKCU` prefix; use `contains` or `end with` for per-user keys).
- **Avoid over-excluding:** Do not exclude broad top-level domains or generic paths that attackers can abuse. Never exclude `wpad` or IPv6 DNS lookups.

## Validation

Before committing any edit to `sysmonconfig-export.xml`, verify XML well-formedness:

```powershell
[xml](Get-Content -Raw .\sysmonconfig-export.xml) | Out-Null
```

To test on a Windows machine (elevated PowerShell/CMD):

```cmd
sysmon.exe -c sysmonconfig-export.xml
```

## Repo Hygiene

- Never commit Sysmon binaries, exported `.evtx` logs, `.log` files, `.bak` backups, or host/client-specific exclusions containing private hostnames or internal domains.
- Keep `README.md` bilingual (Bulgarian and English sections with matching content) and keep the file tree sorted alphabetically.
