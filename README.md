# Cursor

A workspace repository reserved for editor-assisted development experiments.

## Status

This repository currently contains no application code. It holds only the
baseline project scaffolding (this README, `.gitignore`, and `.editorconfig`)
so that the first contribution starts from a consistent foundation.

## Prerequisites

- [Git](https://git-scm.com/) 2.30 or later

No language runtime, package manager, or environment variables are required
yet. Update this section when the first runnable code is added.

## Getting started

```bash
git clone https://github.com/RaunakHighflier/Cursor.git
cd Cursor
```

## Repository layout

| Path            | Purpose                                              |
| --------------- | ---------------------------------------------------- |
| `README.md`     | Project overview and setup instructions              |
| `.gitignore`    | Excludes OS, editor, secret, and build artifacts     |
| `.editorconfig` | Shared whitespace and line-ending rules for editors  |

## Contributing

1. Create a feature branch from `main`. Do not commit directly to `main`.
2. Use clear, descriptive names for files, modules, and branches. Avoid
   placeholders such as `test2`, `final`, or `new`.
3. Never commit secrets. Keep credentials in a local `.env` file (ignored by
   Git) and document each required variable in a committed `.env.example`.
4. Do not include real customer or client names in code, sample data, or
   documentation. Use neutral synthetic names instead.
5. When adding code, document the prerequisites, setup, run, and test
   commands in this README in the same pull request.
6. Open a pull request and wait for review before merging.

## Troubleshooting

| Problem                                   | Resolution                                                                 |
| ----------------------------------------- | -------------------------------------------------------------------------- |
| `git clone` fails with a permission error | Confirm that your GitHub account has access to the repository and that you are authenticated (`gh auth status`). |
| Line-ending or whitespace changes appear in diffs | Install an EditorConfig plugin for your editor so `.editorconfig` is applied. |
