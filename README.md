# Fingertip skills

Agent skills for [Fingertip](https://github.com/deadcode-labs/fingertip), which lets an agent see and drive an iOS simulator, a macOS app or a physical iPhone through Accessibility. They need the Fingertip app installed and its MCP server added to your agent.

- [fingertip](skills/fingertip/SKILL.md): how an agent runs a manual test with Fingertip: connect to the build being changed, read little, act by alias, wait in the server, and close the test with evidence.

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add deadcode-labs/fingertip-skills
/plugin install fingertip@fingertip-skills
```

`/plugin marketplace update fingertip-skills` brings later changes.

**Other agents**, with the [skills](https://www.npmjs.com/package/skills) installer:

```sh
npx skills add deadcode-labs/fingertip-skills
```

**By hand**: clone this repo and link each skill where your agent loads skills, for Claude Code `~/.claude/skills/`:

```sh
ln -s "$PWD/skills/fingertip" ~/.claude/skills/fingertip
```

## License

The skills are MIT, see [LICENSE](LICENSE). The Fingertip app has its own license.
