# DevMirror Wiki

Welcome to the DevMirror wiki! DevMirror captures 100% of browser console output using Chrome DevTools Protocol.

## Quick Links

- [Setup Wizard Guide](Setup-Wizard-Guide) - Complete guide to the configuration wizard
- [Quick Start](Quick-Start) - Get up and running in under 2 minutes
- [Integration Guide](Integration-Guide) - How to integrate with your workflow
- [Troubleshooting](Troubleshooting) - Solutions to common issues
- [Technical Architecture](Technical-Architecture) - How DevMirror works under the hood

## Getting Started

1. Install the extension from VS Code marketplace
2. Open a project with `package.json`
3. Look for "DevMirror Scripts" in the Explorer sidebar
4. Click the gear icon next to any script to open the Setup Wizard
5. Configure your settings and click "Generate Configuration"

## Features

- **100% Console Capture** - Never miss a log, even during page refreshes
- **Setup Wizard** - Visual configuration with smart defaults
- **Multi-Mode Support** - Works with CEF and CDP
- **Auto-Reconnect** - Handles dev server restarts
- **Monorepo Ready** - Detects all package.json files
- **Interactive CLI Compatible** - Works with menu-driven tools

## Latest Version

**v0.4.65** - Released September 22, 2025
- Browser auto-refresh on CEF reconnection
- Auto-navigation to CEF DevTools (bypasses index page)
- Fixed autoOpenBrowser setting inclusion in configs
- Fixed CEF reconnection context tracking

See [CHANGELOG](https://github.com/ivg-design/devMirror/blob/main/CHANGELOG.md) for full history.
