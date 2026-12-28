<p align="center">
  <picture>
    <img alt="discord.rt. Build Discord bots in Rattle. Commands, buttons, voice and more" src="https://raw.githubusercontent.com/discord-rt/.github/main/profile/wordmark-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://discord.gg/mjQnPc2yMW"><img alt="Join the Discord server" src="https://img.shields.io/badge/Discord-join%20the%20server-555"></a>
</p>

<p align="center">
  <b>
    <a href="https://github.com/discord-rt/discord.rt/blob/main/docs/SETUP.md">Set up your first bot</a> &nbsp;·&nbsp;
    <a href="https://github.com/discord-rt/discord.rt/blob/main/docs/GUIDE.md">Guide</a> &nbsp;·&nbsp;
    <a href="https://github.com/discord-rt/discord.rt/tree/main/examples">Examples</a> &nbsp;·&nbsp;
    <a href="https://github.com/discord-rt/discord.rt/blob/main/CONTRIBUTING.md">Help out</a>
  </b>
</p>

**discord.rt** is an open-source library for making Discord bots in [Rattle](https://github.com/anthropics/rattle). A slash command takes a few lines:

```rust
let hello = Action::new(Command::slash("hello", "Says hello"), |call| {
    call.say("Hello from Rattle!")
});
client.run_framework(Framework::new().add(hello))?;
```

### What you get

<table>
  <tr>
    <td width="50%" valign="top"><b>Commands</b><br>Slash commands, buttons, menus and forms</td>
    <td width="50%" valign="top"><b>Voice</b><br>Play music and sounds, with end-to-end encryption</td>
  </tr>
  <tr>
    <td valign="top"><b>Framework</b><br>Cooldowns, permission checks and automatic <code>/help</code></td>
    <td valign="top"><b>Safe by default</b><br>Messages ping nobody unless you say so</td>
  </tr>
</table>

> [!WARNING]
> Rattle is a research preview, and no expert has reviewed this library's security. Don't use it for anything important yet.

<p align="center"><sub>An unofficial project. It has nothing to do with Discord Inc. or Anthropic.</sub></p>
