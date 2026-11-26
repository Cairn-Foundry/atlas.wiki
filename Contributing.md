# Contributing

The legal side is in
[CONTRIBUTING.md](https://github.com/Cairn-Foundry/atlas/blob/main/CONTRIBUTING.md), the technical
side in [[Development]].

## Commits

- Conventional commits, ticket at the end of the subject: `type(scope): description, ATLAS-4`.
- Subject of 80 characters at most, in English, saying what the change brings:
  `fix(daemon): never leave an agent at work without a session, ATLAS-4`.
- Usual scopes: `daemon`, `web`, `desktop`, `workflow`, `orchestrator`, `bricks`, `contract`,
  `repo`.
- One logical change per commit.
- Every commit is signed off: `git commit -s`.

## Branches

`{type}/{ticket}/{name}`, for example `fix/ATLAS-4/sessionlessAgent`.

## Sign-off

Signing off certifies the [Developer Certificate of Origin 1.1](https://developercertificate.org/):
you wrote the contribution or have the right to submit it under the project's license.

```
Signed-off-by: Your Name <your.email@example.com>
```

Your real name and an address you can be reached at. Anonymous or pseudonymous contributions
cannot be accepted.

## License

- Atlas is under `AGPL-3.0-or-later`. You keep the copyright on what you write and license it
  under the same terms.
- Every source file (Rust, TypeScript, CSS, scripts) starts with the header, before the `//!` of a
  Rust module:

  ```rust
  // Copyright (C) 2026 Benjamin Bonneton and the Cairn Foundry contributors
  // SPDX-License-Identifier: AGPL-3.0-or-later
  ```

- The generated contract files get it from their generator; `components/ui/` is left as shadcn
  writes it.
- The license covers the code, not the name or the logo: see
  [TRADEMARK.md](https://github.com/Cairn-Foundry/atlas/blob/main/TRADEMARK.md).

## Languages

- Comments, names and documentation in English.
- **What the master reads is written in French and in English**, accents included: `tr!` and
  `refuse!` in Rust, both dictionaries in the front. The front never translates a text the daemon
  sends.
- **What only a model reads is written once, in English**: bricks, skills, subagents, prompts,
  descriptions and results of the MCP tools. Never ship a second version of a prompt.

## Code style

- A comment says why, not what. Each Rust module opens with a one-sentence `//!`.
- Rust: edition 2024, `rustfmt` at 120 columns, `clippy` without a warning, `unused_must_use`
  denied. Tests in a `mod tests` or a `tests.rs` next to the module.
- TypeScript: `import type` for types, `@/` alias for `front/src`, modules in kebab-case,
  components in PascalCase, booleans prefixed with `is`, `has` or `can`.
- No new dependency without a real need. `Cargo.lock` and `pnpm-lock.yaml` are committed and the
  CI requires them up to date.

## Before a pull request

- [ ] The commands of the part you touched pass (see [[Development]])
- [ ] Fixtures and contract regenerated on purpose, their diff read
- [ ] Texts for the master in both languages
- [ ] License header on every new file
- [ ] Commits signed off, one logical change each
