# Publishing

Where the server is listed, and what each directory asks for. User-facing docs are in [README.md](README.md); the registry listing is [server.json](server.json).

## A. Official MCP Registry

The listing is `server.json`; the [registry docs](https://github.com/modelcontextprotocol/registry/tree/main/docs) are the reference. The name `ai.enverge/instances` is proven by a DNS record on `enverge.ai`.

1. Make a key: `openssl genpkey -algorithm Ed25519 -out key.pem` (needs OpenSSL 3; on macOS, Homebrew's `openssl@3`). Keep `key.pem` out of the repo.
2. Add a TXT record on the apex of `enverge.ai` (GoDaddy), not under a subdomain: `v=MCPv1; k=ed25519; p=<public key>`, where the public key is `openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64`.
3. Sign in: `MCP_PRIVATE_KEY="$(openssl pkey -in key.pem -noout -text | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n')" mcp-publisher login dns --domain enverge.ai`.
4. Publish from this folder: `mcp-publisher publish`.
5. For a change, raise `version` in `server.json` and publish again.

## B. Claude Connectors Directory

Submitted in the developer portal at claude.ai/directory/manage, choosing **MCP connector**; the [submission guide](https://claude.com/docs/connectors/building/submission) and [review criteria](https://claude.com/docs/connectors/building/review-criteria) are the reference. Before submitting, add the server as a custom connector in Claude and call every tool: the portal asks you to confirm it.

Answers for each portal step:

1. **Connection:** `https://api.enverge.ai/api/mcp`; one URL for every user.
2. **Tools:** five, synced from the server; each has a title; the three reads are read-only and `create_instance` and `delete_instance` are destructive.
3. **Listing:**
   - Name: Enverge
   - One-liner: Rent GPU machines from Claude: create, check and delete NVIDIA DGX Spark, RTX Pro 6000 and Mac Studio instances, reached over SSH and billed by the minute.
   - Description: Enverge rents GPU machines, called instances, that you reach over SSH. With this connector Claude can list your instances and SSH keys, show an instance's live status, create an instance on the GPU type you pick, and delete one. An instance is billed by the minute from creation until deletion, and deleting it erases its disks, so both are marked as changing your account and Claude asks you before running them. You sign in with your Enverge account and allow the connector once; you can disconnect it at any time under Settings, API keys, Connected apps.
   - Categories: developer tools, infrastructure (pick the closest the portal offers).
   - Documentation: this repository's README.
   - Privacy policy: https://enverge.ai/terms#privacy
   - Support: support@enverge.ai
   - Icon: https://enverge.ai/apple-touch-icon.png (300×300 PNG)
   - Slug: `enverge` (permanent once published)
4. **Use cases:** see "Try asking" in the README. Needs an Enverge account with a payment method and an SSH key. Reads and writes.
5. **Company:** Enverge Corp, https://enverge.ai
6. **Authentication:** required. OAuth with Enverge's own sign-in; Claude registers itself, so there is no client ID or secret to enter.
7. **Data handling:** Enverge's own API; no health data; no sponsored content.
8. **Test & launch:** confirm every tool was called from Claude. For Verified review, a reviewer asks by email for a test account.
9. **Compliance:** the seven acknowledgments. The connector creates billed instances but moves no money itself.

## C. Other directories

1. **GitHub MCP Registry, PulseMCP, Glama:** these import from the official registry, so publish A first and check each a few days later.
2. **Glama claim:** to manage the imported listing, Glama gives a token that is served at `https://api.enverge.ai/.well-known/glama.json`.
3. **Smithery:** add by URL at smithery.ai/new, with `https://api.enverge.ai/api/mcp`.
