# YSM to Bedrock Converter - Issue Tracker

> [!IMPORTANT]
> **This repository is only a place to report issues.**
> The YSM to Bedrock Converter is **closed source**. No source code lives here, and pull requests are not accepted.

This repository is the public issue tracker for **YSM to Bedrock Converter**.

## What is YSM to Bedrock Converter?

YSM to Bedrock Converter is a web tool that takes a [Yes Steve Model](https://modrinth.com/mod/yes-steve-model) (YSM) model and turns it into a resource pack you can use in Minecraft Bedrock Edition.

## Why does it exist?

Yes Steve Model is a mod for Minecraft Java Edition that lets players use custom player models with their own animations. Bedrock Edition can't run Java mods, so those models can't be used there directly. This tool exists to bring them to Bedrock players by converting them into a normal Bedrock resource pack, with no mods needed.

## Known issues

- **Not compatible with Actions & Stuff.** Converted packs don't work together with the Actions & Stuff add-on.
- **Multiplayer models are not supported.** The output is a resource pack, and resource packs are only processed on the client side, so your model can't be synced to other players in multiplayer.

Please don't open new issues for these; they are known limitations.

## What you can do here

- 🐛 **Report a bug**: something doesn't convert correctly, the tool errors out, or the output pack doesn't work in Bedrock.
- 💡 **Request a feature**: ideas or improvements for the converter.
- ❓ **Ask a question** about using the tool.

👉 [Open a new issue](https://github.com/AsakiYuki/ysm-to-bedrock-converter/issues/new)

Before opening one, please [search existing issues](https://github.com/AsakiYuki/ysm-to-bedrock-converter/issues?q=is%3Aissue) to avoid duplicates.

## When reporting a bug, please include

- The tool version you used
- Your Minecraft Bedrock version and platform (Windows, Android, iOS, console…)
- The model you tried to convert (or a link to it), if you can share it
- What you expected to happen and what actually happened
- Screenshots or error messages, if any

## About the source code

The source code is kept in a private repository and is not published. This repository will only ever contain this README and issue-related files.
