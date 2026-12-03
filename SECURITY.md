# Security

Pi extensions run with the user's full system permissions. Review all changes and never expose credentials.

`web_fetch` treats fetched pages as untrusted, rejects URL credentials and private network destinations, validates redirects, and limits response size. `web_search` uses Pi's existing OpenAI Codex credential rather than storing another credential.

Report vulnerabilities privately through GitHub Security Advisories for `NhanChau2409/pi-extensions`. Do not include active credentials or sensitive host data.
