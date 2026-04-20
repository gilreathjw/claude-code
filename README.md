# claude-code

Marketplace (catalog) that lists multiple skill plugins, specifically for Claude Code

# Skills

## Creating a Skill

In the Claude desktop app, navigate to `Customize` → `Skills` → `skill-creator` official skill

It helps you build a skill through a process of

1) collaborative brainstorming
2) iterating and refining the skill contents, and
3) testing the skill on real scenarios to verify all of it behaves as expected

This can take take 2-3 hours per skill, and results in a `SKILL.md`

## The Right Skill For the Right Job

`SKILL.md` has several ways to help skills trigger only when you want them to:

1) `'description'` field: The description is the only field Claude sees until the skill is invoked, so this is where dispatch happens
2) `'when_to_use'` field: these explicit WHEN and WHEN NOT boundaries get added onto the `description` field that Claude sees
3) `'paths'` field: Claude only auto-loads the skill when working with matching files
4) `explicit handoff instructions` in the skill tell it when to use other skills for other tasks, and how to hand off information to it

Make use of these during the skill creation process

## Interactions With Other Skills

Skills can coordinate / hand off sub-tasks to other skills, you just have to make it explicit in `SKILL.md` when to do this, and which other skill you want to be used

**Example:** a `code-writer` skill and a `code-tester` skill

You can also have one skill 'inherit' from another skill as a base

**Example:** a language-agnostic `code-writer` skill, and a scala-specific `scala-code-writer` skill

Mention that you want these kinds of interactions during the skill creation process

## Portability Across Devices

This is accomplished with Plugins!

# Plugins

This is the official way to distribute skill bundles across machines or teammates

## Creating Your Plugin

A plugin is a directory with a `.claude-plugin/plugin.json` manifest plus `skills/`, `agents/`, `hooks/`, etc.

```bash
plugins/
    └── code-implementer/          ← plugin dir
        ├── .claude-plugin/plugin.json
        └── skills/
            ├── code-implementer/SKILL.md
            └── code-implementer-scala/SKILL.md
```

## Sharing Your Plugins / Using Across Devices

This is accomplished with Marketplaces!

# Marketplaces

A marketplace is a catalog that lists multiple plugins and where to fetch each one.

It has a `.claude-plugin/marketplace.json`, and a `plugins/` directory

```json
// github.com/gilreathjw/claude-code/.claude-plugin/marketplace.json
{
  "name": "gilreathjw-marketplace",
  "owner": { "name": "gilreathjw" },
  "plugins": [ ... ]
}
```

## Creating Your Marketplace

You host the marketplace in a git repository

```bash
github.com/gilreathjw/claude-code/
├── .claude-plugin/marketplace.json
└── plugins/
    ├── code-implementer/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/
    │       ├── code-implementer/SKILL.md
    │       └── code-implementer-scala/SKILL.md
    └── code-tester/
        ├── .claude-plugin/plugin.json
        └── skills/
            ├── code-tester/SKILL.md
            └── code-tester-scala/SKILL.md
```

## Using The Marketplace

1) Make sure each teammate has read access to the private marketplace repo on GitHub
2) Make sure each teammate's machine can already clone the repo from the terminal
3) For convenience, have teammates add a GITHUB_TOKEN with repo scope to their `~/.zprofile`
4) Using the marketplace is different depending on whether you are in Claude Code CLI or Claude Desktop.

- If you are using Claude Code CLI, run `/plugin` commands inside an interactive Claude Code session

```bash
/plugin marketplace add gilreathjw/claude-code
/plugin install code-implementer@gilreathjw-marketplace # install a specific skill from this marketplace
/plugin install code-tester@gilreathjw-marketplace
/plugin marketplace update gilreathjw-marketplace       # pull updates from this marketplace's git repository
```

- If you are using Claude Desktop, switch to the `Code` tab and navigate to `Customize` → `Personal Plugins +` → `+ Create Plugin` → `Add Marketplace`

## Using Multiple Marketplaces and Plugins

You can add as many marketplaces, and install as many plugins, as you'd like!
