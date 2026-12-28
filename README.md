# hooksnode CLI

Forward live inbound webhooks from your [Hooksnode](https://hooksnode.com) project directly to `localhost`, with no tunnel setup.

`hooksnode listen` streams a copy of each incoming webhook to a local port while preserving the original HTTP method, path, headers, and raw body. Provider signatures (such as Paystack `x-paystack-signature`, Flutterwave `verif-hash`, Stripe `Stripe-Signature`, and GitHub `X-Hub-Signature-256`) continue to verify on your machine.

## Install

### macOS (Homebrew)

```bash
brew install mantissatech/tap/hooksnode
```

macOS builds are signed and notarized by Apple. Upgrade later with `brew upgrade hooksnode`.

### macOS and Linux (install script)

```bash
curl -fsSL https://github.com/mantissatech/hooksnode-cli/releases/latest/download/install.sh | sh
```

The script detects your OS and CPU architecture, downloads the matching release archive, verifies it against `checksums.txt`, and installs `hooksnode` into `/usr/local/bin` (or `~/.local/bin` if `/usr/local/bin` is not writable).

Optional environment variables:

- `HOOKSNODE_VERSION`: install a specific release tag (for example `v0.1.3`). Defaults to the latest release.
- `HOOKSNODE_INSTALL_DIR`: install into a custom directory.

### Windows

1. Download `hooksnode_windows_amd64.zip` (or `hooksnode_windows_arm64.zip` on ARM) from [GitHub Releases](https://github.com/mantissatech/hooksnode-cli/releases/latest).
2. Unzip the archive.
3. Move `hooksnode.exe` to a folder on your `PATH`.

### Manual download

Prebuilt binaries for macOS, Linux, and Windows (Intel/AMD64 and ARM64) are published on [GitHub Releases](https://github.com/mantissatech/hooksnode-cli/releases) along with `checksums.txt`.

Verify the installation:

```bash
hooksnode --version
```

## Quick start

### 1. Create an API key and log in

In the [Hooksnode dashboard](https://hooksnode.com), open your workspace, go to **API keys**, and create a key. Then run:

```bash
hooksnode login
```

Press Enter to accept the default host (`https://hooksnode.com`) and paste your API key. The CLI verifies the key and saves it to `~/.hooksnode/config.json` with `0600` permissions.

### 2. Forward live webhooks to localhost

```bash
hooksnode listen 3000
```

Send events to a specific local route or project:

```bash
hooksnode listen 3000 --project 7f3a... --path /webhooks/paystack
```

## Flags and configuration

### `hooksnode listen` flags

| Flag | Description |
| --- | --- |
| `<port>` | Local port to forward to (`http://localhost:<port>`). |
| `--project` | Project ID. Picked automatically if you have one project; lists projects if you have more than one. |
| `--path` | Override the destination path on `localhost` for every forwarded event. |
| `--host` | Hooksnode API host (defaults to `https://hooksnode.com`). |
| `--api-key` | Hooksnode API key. |

### Configuration precedence

Settings are resolved in this order:

1. CLI flags (`--api-key`, `--host`)
2. Environment variables (`HOOKSNODE_API_KEY`, `HOOKSNODE_HOST`)
3. Config file (`~/.hooksnode/config.json`)

Example with an environment variable:

```bash
HOOKSNODE_API_KEY=your_key hooksnode listen 3000
```

To remove saved credentials:

```bash
hooksnode logout
```

## How `listen` behaves

- **Copy only:** `listen` sends a copy of each incoming webhook to `localhost`. Your configured destinations still receive events, and `listen` does not change deliveries, retries, or the event log.
- **Live events only:** Only webhooks that arrive while `listen` is connected are forwarded. Use replay in the dashboard for older events.
- **Webhook and WhatsApp sources:** Mail and polled sources are not sent to `listen`.
- **Automatic reconnect:** If the stream drops, the CLI reconnects with backoff starting at 1 second up to 30 seconds. Events arriving while disconnected are not forwarded to `localhost`.

Tip: Use a separate development project with no production destinations so local testing never triggers live systems.

## About Hooksnode

[Hooksnode](https://hooksnode.com) is a cloud webhook multiplexer: give a provider one inbound URL and fan out events to multiple destinations with automatic retries and replay. Delivery is at-least-once (Hooksnode does not add an `Idempotency-Key` header on delivery).

Workspace plans (in USD, as of 28 December 2026, all with hard caps):

- **Free:** $0/month, 100,000 credits/month, 3 projects, 3 members, 30-day retention.
- **Starter:** $50/month, 2,500,000 credits/month, 100 projects, 10 members, 90-day retention.
- **Pro:** $200/month, 10,000,000 credits/month, 1,000 projects, 25 members, 90-day retention.

## Links

- [CLI install docs](https://docs.hooksnode.com/cli/install)
- [CLI listen docs](https://docs.hooksnode.com/cli/listen)
- [Free webhook signature verifier](https://hooksnode.com/tools/webhook-signature-verifier)
- [Provider integration guides](https://hooksnode.com/integrations) (Paystack, Flutterwave, Stripe, GitHub, WhatsApp, Shopify, Slack)
- [Hooksnode vs ngrok for webhook testing](https://hooksnode.com/alternatives/ngrok)
- [Pricing](https://hooksnode.com/pricing)
