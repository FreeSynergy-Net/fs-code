# Changelog

## Unreleased

- Changed (AI-written, Claude Sonnet 5.5): `forms/code.toml` carries the header of the fsf reader: `format = "fsf/1"` and `name = "code"`; `schema`, `kind` and `exec` are gone (written by the wave script of the format); `extends`, `title`, `style` and the body are unchanged.
- Changed (AI-written, Claude Sonnet 5.5): `program.toml` carries the header of the fsp reader: `format = "fsp/1"`, `role = "program"` (the old format word is gone); the sections are unchanged.
- First description of the program (AI-written, Claude Sonnet 5.5): `program.toml` (`fsp/1`, role `program`), `forms/code.toml` (one frontend `code`, header `fsf/1`), `texts/en.mf2`, `texts/de.mf2`, `sample/project.toml`, `catalog/settings.toml`. No release yet.
