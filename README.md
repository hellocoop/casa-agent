# casa-agent

AAuth agent provider metadata for the test agent that runs the authenticated OWASP ZAP
scan of `messages.connect.aauth.dev` (CASA AL1 assessment of AAuth for Messages, 2026-12).

- `.well-known/aauth-agent.json`: agent provider metadata
- `.well-known/jwks.json`: the agent's public key (Ed25519)

Public keys only. The private key never leaves the machine that runs the scan. The agent
acts only for a Hellō test account.
