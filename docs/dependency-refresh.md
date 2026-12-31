# Dependency refresh

The Next.js range in `package.json` starts at `^16.4.5`, and `pnpm-lock.yaml`
resolves 16.4.5. This patch raises the security floor from 16.4.1. Next.js
16.4.5 was published on 2026-11-03 and cleared the seven-day release cooldown
on 2026-11-10. The cooldown in `pnpm-workspace.yaml` still applies to new
resolutions.

The smoke workflow uses Node 24. The lint tooling stays on `eslint-config-next`
16.3.8 because it bundles its own `@next/eslint-plugin-next` rules and can be
updated independently of the runtime.

Patched transitive versions are constrained by pnpm overrides so a new resolution
cannot reinstall vulnerable source-map-js, Sharp, YAML, URI, brace-expansion,
HTTP middleware, or browser-download dependencies.

Run `pnpm run audit:high` to check the production dependency gate and
`pnpm audit` to include development dependencies. A passing production gate
can still include moderate findings.

ESLint stays on version 9 because the React and accessibility plugins declare
support through that major.

CI runs Jest with coverage, enforces the floors in jest.config.js, and retains
the unit-coverage artifact. Browser tests verify the rendered static site;
Lighthouse verifies the audit tooling after the transitive updates.
