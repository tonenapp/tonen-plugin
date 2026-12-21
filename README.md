# Tonen for Codex

Read and discuss feedback pinned to a website, then make the changes you approve. This GitHub branch is Tonen's own Codex marketplace.

## Install

Run this in a terminal with a current Codex CLI.

```sh
codex plugin marketplace add tonenapp/tonen-plugin@codex && codex plugin add tonen@tonen
```

Open a new Codex session and select **Connect** for Tonen when prompted. Sign in at [tonen.app](https://tonen.app) as a project member. Review the permissions before allowing access. Tonen uses the projects and permissions of the connected account.

Ask Codex to list your Tonen projects. Then try “Summarize the open comments on my website. Leave the code and comments unchanged.”

If the marketplace is already configured, run `codex plugin marketplace upgrade tonen` and then `codex plugin add tonen@tonen`. If you already use a direct Tonen MCP connection, keep it until you have verified access through the plugin.

## Remove

```sh
codex plugin remove tonen@tonen
codex plugin marketplace remove tonen
```

To revoke access, open your Tonen account and remove the relevant agent under **Agents you allowed**.

[Support](https://github.com/tonenapp/tonen-plugin/blob/codex-docs/SUPPORT.md) · [Privacy](https://github.com/tonenapp/tonen-plugin/blob/codex-docs/PRIVACY.md) · [Terms](https://github.com/tonenapp/tonen-plugin/blob/codex-docs/TERMS.md)
