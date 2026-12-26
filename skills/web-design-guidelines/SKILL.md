---
name: web-design-guidelines
description: "Vercel Web Interface Guidelines review skill. Reviews UI code for accessibility, focus states, forms, animation, typography, performance, touch, navigation and theming, and reports findings as file:line. Source: vercel-labs/agent-skills (MIT)."
---

# Web Interface Guidelines

Review files for compliance with Web Interface Guidelines.

## How It Works

1. Read the bundled guidelines at references/command.md
2. Read the specified files (or ask the user for files or a pattern)
3. Check against all rules in the guidelines
4. Output findings in the terse file:line format

## Guidelines Source

The rules are bundled with this skill in references/command.md. Read that file before each review. Do not fetch rules from the network.

Source snapshot: vercel-labs/web-interface-guidelines commit 434b7f91364665f2f733b310ec54809bf8f37937 (command.md).

## Usage

When the user provides a file or pattern:
1. Read references/command.md
2. Read the specified files
3. Apply all rules from the guidelines
4. Output findings using the format in the guidelines

If no files are specified, ask which files to review.
