# KasraCode and KasraYara for OpenCode V2

This server plugin discovers models from both Kasra providers:

- KasraCode: `https://code.kasracloud.ir/v1/models`
- KasraYara: `https://yara.kasracloud.ir/v1/models`

It targets OpenCode 2.3.2.

1. Install the plugin globally with the OpenCode CLI:

   ```sh
   opencode plugin add github:naserdehghan/kasracode-opencode-provider
   ```

2. In OpenCode, connect to **KasraCode** and enter its API key, or supply `KASRA_API_KEY` in the OpenCode server's environment. Connect to **KasraYara** separately with its API key, or use `KASRA_YARA_API_KEY`.
3. Open `/models` and select an available chat model. References are `kasracode/<exact model ID>` and `kasrayara/<exact model ID>`, including any slashes in the IDs.

Each provider refreshes on load, on its own credential changes, and every five minutes. Each successful response replaces that provider's previous inventory, including when `data` is empty. A temporary failure keeps the last successful inventory for that connection. To troubleshoot an empty list, check the server log for the provider's model discovery failure message; HTTP 401/403 indicates the key or its permissions should be checked.

Chat models that advertise the Responses API use OpenCode's Responses runtime. Image and video entries retain their type and are not offered for chat. Entries marked hidden or unsupported by the API are omitted. `/tmp/models.json` is only a development fixture; the plugin does not read it.
