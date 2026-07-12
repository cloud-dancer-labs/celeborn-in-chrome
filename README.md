# Celeborn in Chrome — releases

Prebuilt releases of the **Celeborn-in-Chrome browser bridge**: the Chrome extension,
native-messaging host, bridge daemon, and MCP server that let Celeborn drive your real,
logged-in Chrome from Claude Code.

**This repo hosts release binaries only.** The source is not published.

## Install

You normally never download from here by hand — the
[Celeborn Code](https://celeborncode.ai) installer's `chrome` rung fetches the pinned
release, verifies its sha256, and installs everything. Stable download URL:

    https://celeborncode.ai/download/chrome

Manual install (macOS / Linux; needs Node.js 18+):

    tar -xzf celeborn-in-chrome-v<version>.tar.gz
    cd celeborn-in-chrome
    ./install.sh

Then load `extension/` via chrome://extensions → *Load unpacked* (the extension carries a
pinned key, so its ID is the same on every machine), restart Chrome, and register the MCP
server:

    claude mcp add celeborn-in-chrome -- node "$PWD/host/mcp-server.js"

## Verify

Every release ships a `SHA256SUMS`:

    shasum -a 256 -c SHA256SUMS

## Support

Chat only — the Support pill on your Celeborn board, or <https://celeborncode.ai/faq>.
