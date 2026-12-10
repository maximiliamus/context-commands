# Development Principles

## Start with Conversation Problems

Add commands to address recurring friction in conversations with agents:
repeated clarification, premature conclusions, missing criticism, or loss of
discussion context. Shortcuts should reduce the effort of expressing intent.
The original example is `???`, replacing a repeated "What do you think?"

Leave room for uncertainty, alternatives, and critical feedback. A tentative
idea should remain open to discussion until the user makes a decision.

## Design for Keyboard Use

Use three characters as the base format for consistency and easy, repeatable
keyboard entry. A uniform format helps build muscle memory; this is the reason
for choosing three characters.

Use mnemonic letters where practical: `hhh` stands for help and `mmm` for
memory. Repeating one letter keeps each shortcut easy to type.

Consider actual keyboard layouts when selecting combinations. Prefer shortcuts
that are comfortable to type and avoid unnecessary layout switches.

Allow justified exceptions and document their purpose. For example, the `>`
alias for `>>>` avoids three nested quote levels in some Markdown renderers.
An alias retains the original command's meaning.

## Make Meanings Explicit and Composable

Define each command's meaning and placement: before, after, or between text
blocks, or on its own. Supply definitions explicitly instead of relying on an
agent to infer a marker's intended meaning.

Combine commands by preserving their individual meanings. For example,
`!!! ***` asks for a summary that retains the fixed condition. Combinations
should express intent without requiring a new command for every variation.

## Keep Discussion Separate from Action

A context command puts the chat in discussion mode, including after an earlier
action. The mode persists through later messages until the operator clearly
expresses an intent to have a specific action performed, including by confirming
a proposal. Judge authorization by meaning in context.
General agreement does not authorize action. Propose new actions and wait for
authorization; clarify unclear intent or scope. A marked
block, including an imperative or a reference to earlier work, is not an action
request. Quoted or supplied literal text is content. Work already started may
continue unless stopped. The `==?` command explicitly stops all work in progress
in the chat before the agent answers the question.

For `mmm`, derive a future instruction, show its wording and interpretation,
and ask whether to add it. Save only after explicit confirmation, preserving
unrelated memory. Skip, cancellation, and silence leave memory unchanged.

## Keep Customization and Documentation Clear

Support new commands, aliases, and explicit overrides through the Custom
Commands section in `CONTEXT_COMMANDS.md`.

Keeping built-in and custom definitions together gives the agent both sets
through one explicit read instruction. There is no additional file to discover
or second reference to keep in sync. A project can copy its complete command
setup as a single document.

The custom marker separates the maintained reference from user definitions.
Updates replace the content before the marker and preserve everything after it.

Include the release version in YAML front matter in the distributed file. Keep
it consistent with the release tag, and change it whenever distributed
definitions change. Link to the update instructions there so an agent reading
an installed copy can find them. Installation and update decisions compare only
the `version` values; matching versions leave the file untouched even when its
body has local edits. Do not use body comparisons or content hashes to decide
whether to update.

Use the README to introduce the project and show how to get started, install,
and update. Use a representative example to explain the command format. Add an
example when it teaches a different workflow.

Keep individual command definitions, examples, and list order in the command
reference. Place related commands together and keep the order in `hhh` aligned
with the reference. Keep design rationale here and preserve the conditions
needed to interpret each command.

Use the changelog to describe new capabilities, changes in behavior, and any
steps users need to take. Mention list order when the order itself changes how
users find or use commands.

## Test the Documented Meaning

Test command interpretation separately from file and memory changes. Cover
marked imperative blocks, prior task context, literal markers, custom aliases,
overrides, combinations, and the confirmation states of `mmm`.

Base criteria on documented behavior. Introduce numeric limits only when they
are part of the command definition or the user's request; a summary does not
have an implicit word limit.

When checking that an operation preserves a file or link, capture its state
before the operation and compare it afterward. Read a symlink destination
through the same API both times so the comparison respects the platform's
path format.

For release checks, follow the documented Windows and Linux test environments.
Report the environments used and the reason for each skip, and identify any
coverage still pending. [Test environments](tests/README.md#test-environments)

Use fresh participants and freeze inputs and criteria before a benchmark run.
Preserve original answers, failed attempts, and frozen inputs when grading a run.
Report the tested scope and limitations alongside the results.

To run the benchmark, ask your agent to follow
[the benchmark procedure](tests/BENCHMARK.md) and report the results.
See [test details](tests/README.md).
