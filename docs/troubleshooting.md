# Troubleshooting

## Contribution room looks too low

Work through these in order:

1. **Is your full history entered?** Room is derived from transactions, not stored. An
   empty history produces maximum room; a partial one produces a figure that is wrong in
   whichever direction the gap falls.
2. **Is the current year in the limits table?** `src/utils/constants.ts` currently defines
   TFSA limits only through 2025. A missing year contributes **zero, silently** — no error,
   no warning. This understates room for any later year. See [Roadmap](./roadmap.md).
3. **Is your birth year right?** Check under Settings. It sets when accrual began.

## Contribution room looks too high

Usually a missing contribution rather than a bug. Also check that you have not entered the
same contribution twice under different dates — the history view lists everything.

## A withdrawal did not increase my room

Expected, if it was this year. TFSA withdrawal room returns on 1 January of the **following**
year. Check the date on the transaction; entering the wrong one shifts that by a year.

## `cra-cli: command not found`

For a standalone download, check that you named the executable `cra-cli.exe` on Windows or `cra-cli` on Linux and macOS. Put it in a directory on your `PATH`. On Linux and macOS, run `chmod +x cra-cli` if the shell reports a permission error.

For an npm install, confirm the global install and check that npm's global executable directory is on your `PATH`.

**Running from source:** install dependencies and link the CLI.

```bash
npm install
npm link
```

Installation and linking automatically build the gitignored `dist/` directory.

## `UnknownPromptTypeError: Prompt type "list" is not registered`

Current menus use Inquirer's `select` prompt. This error indicates that you are running
an older compiled copy that still uses `list`.

When running from source, rebuild and run with:

```bash
npm start
```

If you use the linked `cra-cli` command, run `npm run build` in the source checkout
first. If the error persists, check `which cra-cli` (or `where cra-cli` on Windows) to
ensure the command points to the checkout you rebuilt.

## Node version errors

For npm and source installs, use Node.js 22.22.2+ on the 22.x line or 24.15.0+ on the 24.x line. The standalone downloads include their runtime.

## I reset an account by mistake

There is no undo for reset. If you exported to CSV beforehand, re-enter from that;
otherwise the history is gone. Undo is single-step and applies to the last transaction
only.

## My data file disappeared

| Platform | Path |
| --- | --- |
| Windows | `C:\Users\<username>\.cra-cli\data.json` |
| macOS and Linux | `~/.cra-cli/data.json` |

Nothing can reconstruct it — there is no server copy. If the file exists but the tool does
not see it, check it is valid JSON; a hand edit that broke the syntax will prevent loading.

## The projection looks wrong

Projections assume the most recent **known** annual limit continues. Since limits are
indexed to inflation and announced yearly, and the table stops at 2025, projections inherit
that staleness. They also model no investment growth. See
[Contribution rules](contribution-rules.md#what-this-tool-does-not-model).
