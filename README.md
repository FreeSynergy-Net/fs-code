# fs-code

A program of descriptions only: it opens ONE project folder, shows its files, lets you edit and save a file, runs the checks of a Rust project (check, clippy, test), shows every message sorted by file and line, and lists the workflows of the project. This is the first version; the vibe-coding side (chat, an AI that proposes changes) comes in later steps.

Contents: `program.toml` (format `fsp/1`, role `program`: the modules files, build, workflow and settings, and the one frontend `code`), `forms/code.toml` (the layout: file tree at the side, code editor in the main area, a bottom panel with the tabs build runs, messages and workflows), `texts/en.mf2` (the words), `sample/project.toml` (sample data for `--sample`), `catalog/settings.toml` (no setting declared yet).

This repository holds no Rust, no logic and no own types (the program has zero own code): what is missing lives in the module or the component that owns it, listed as cards in `CHECKLIST.md`. Names the modules do not serve yet are marked "unproven" in `forms/code.toml`; nothing is faked.

Built with the help of an AI assistant (Claude Sonnet 5.5), reviewed by the FreeSynergy sessions.

License: MIT OR Apache-2.0.
