# Contributing

Thanks for helping with architect-crew. It's a small plugin, and we'd like to keep it that way:
four helpers, one page of rules, nothing to set up.

## Report a problem or an idea

[Open an issue](https://github.com/Strong-Force-Analytics/architect-crew/issues/new/choose). The
most useful reports say what you asked Claude, what you expected the helpers to do, and what
happened instead. Please leave out keys, client names and private code.

## Change something

1. For anything bigger than a typo, open an issue first, so we can agree on it before you spend time.
2. Make a branch and change one thing.
3. Load your copy in Claude Code and try it on a real task:

   ```text
   claude --plugin-dir /path/to/architect-crew
   ```

4. Check the plugin: `claude plugin validate .`
5. Open a pull request that says what you tried and what you saw.

## Where things are

| Path | What it is |
|---|---|
| `agents/` | The four helpers: their model, tools and instructions |
| `rules/session-shape.md` | The rules the main session reads at the start |
| `hooks/hooks.json` | Loads the rules |
| `CHANGELOG.md` | What changed in each version |

The base text in `rules/session-shape.md` is Brett Ragozzine's. Add to it rather than rewording it,
and mark the addition the way the file already does.

A change that users should get needs a new `version` in `.claude-plugin/plugin.json` and a line in
`CHANGELOG.md`. Claude Code only updates a plugin when its version changes.

A claim about cost or speed needs the measurement behind it: what ran, how many times, and what was
counted.

By contributing, you agree that your work is shared under the [MIT license](LICENSE).
