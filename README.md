# ImageVector Wizard

[![Version](https://img.shields.io/jetbrains/plugin/v/24723.svg)](https://plugins.jetbrains.com/plugin/24723)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/24723.svg)](https://plugins.jetbrains.com/plugin/24723)

ImageVector Wizard converts and optimizes SVG and Android Vector Drawable (XML) files into Compose `ImageVector` Kotlin source. Convert from the wizard, right in the editor, or just by asking an AI agent like Claude — the plugin connects to the IDE's built-in MCP server.


## Issue Tracker

This repository serves as the public issue tracker for [ImageVector Wizard](https://plugins.jetbrains.com/plugin/24723-imagevector-wizard). You can use this repository to report bugs, request features, and track known issues.

- **Bug reports**: If you encounter unexpected behavior, crashes, or compilation errors, please [open an issue](https://github.com/emertozd/ImageVectorWizard-issuetracker/issues/new) with your IDE version, plugin version, Kotlin version, and steps to reproduce.
- **Feature requests**: Have an idea for improving ImageVector Wizard? Open an issue describing your use case and the expected behavior.

## Convert
- Single file or whole folder at once
- Live preview updates as you change settings, so you see the result before converting
- Optional optimization pass — smaller, cleaner output (svgo for SVG, avocado for XML)
- **Simplify paths** slider (None / Light / Aggressive) for icons that don't need pixel-perfect fidelity
- Optionally emits a `@Preview` composable next to each generated icon
- Handles very detailed icons (illustrations, flag emblems with hundreds of paths) that other converters can't finish compiling

## Editor integration
- Rendered previews replace the generic `.kt` icon in the Project view, so ImageVector files stand out at a glance (toggle under Settings → Tools → ImageVector Wizard)
- Live gutter previews of every `ImageVector` property — at the declaration and at every usage site
- Click a gutter icon at a usage site to swap which icon the reference points to. Imports are updated automatically.
- Dynamic colors defined in sealed-class color hierarchies are resolved so previews show real colors

## AI agents (MCP)
- Adds a `convert_svg_to_imagevector` tool to the IDE's built-in MCP server, so Claude Code, Claude Desktop, or any MCP-connected agent can convert SVGs into ImageVector files in your open project. The agent can specify the accessor name, package, simplify level and preview per request, falling back to your last wizard settings for anything it omits. Enable the server under Settings → Tools → MCP Server and connect your client; the tool appears automatically.