# IDT Leonardo CLI: OAuth client metadata

This repository publishes the OAuth Client ID Metadata Document of **IDT Leonardo CLI** (`idt-leo`), Denys Ivankov's
command-line tool for the official Leonardo.ai MCP server. Its URL is the client id:

https://divankovonseo.github.io/idt-leonardo-oauth/client-metadata.json

- Public client (no secret), PKCE S256, loopback redirects on 127.0.0.1 only.
- Scopes: `mcp.generate mcp.assets offline_access` (never `mcp.agent`).
- The document holds no secret. `idt-leo doctor` compares it with the copy shipped in the tool; a difference means
  do not sign in until it is explained.
- Changes go through a pull request reviewed by the owner only.
