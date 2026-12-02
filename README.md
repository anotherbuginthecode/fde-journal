<p align="center">
  <img src=".github/cover.svg" alt="FDE Journal: past client projects, turned into short, anonymized case studies" width="100%">
</p>

# FDE Journal

An Agent Skill that turns past client projects into short, anonymized case studies written from a Forward Deployed Engineer point of view.

Each project starts from three kinds of material: the proposal (what the customer was promised), the technical annex (how the team planned to build it) and the repository (what actually got built, and how it changed over time). The gap between plan and reality is where the interesting story usually is, so the pipeline is built around finding it.

```
proposal + annex ──> docs-analyst ─┐
                                   ├─> delta-analyst ─> interviewer ─> questions.md
repo + git history ─> repo-analyst ┘                                        │
                                                                     (you answer)
                                                                            │
          out/case-study.md <── check-output.pl <── anonymizer <── story-writer
```

**User documentation:** [`fde-journal/README.md`](fde-journal/README.md): install, quick start with a fictional demo, sub-commands, how client material is protected, settings, agent support.

**Example output:** [`fde-journal/examples/demo/expected/case-study.md`](fde-journal/examples/demo/expected/case-study.md).

## Install

Copy the `fde-journal/` folder into a skills folder your agent reads. For Claude Code:

```bash
git clone <this repository>
cp -R fde-journal/fde-journal ~/.claude/skills/
```

Then, in an empty folder for your case studies: `/fde-journal init demo`.

Or, in Claude Code, as part of the [anotherbuginthecode](https://github.com/anotherbuginthecode/skills) plugin, which installs all of that marketplace's skills:

```
/plugin marketplace add anotherbuginthecode/skills
/plugin install anotherbuginthecode@anotherbuginthecode
```

The command is then `/anotherbuginthecode:fde-journal`, for example `/anotherbuginthecode:fde-journal init demo`.

## Repository layout

```
fde-journal/            the skill
  SKILL.md              entry point and sub-command routing
  references/           rules, style, file formats, sub-command procedures, the 7 roles
  scripts/              init, status, preflight, redaction check, git hook
  assets/               templates copied into the user's workspace
  examples/demo/        fictional project and its expected case study
```

## Development

Contributor notes are in [`CLAUDE.md`](CLAUDE.md).

Never use this repository as your own workspace: keep client projects and your case studies in a separate folder.

## License

MIT, see [`LICENSE`](LICENSE).
