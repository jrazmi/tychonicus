# Tychonicus

Planning space for an independent TypeScript framework built around TanStack
Start.

Current thesis:

- Borrow the useful philosophy: explicit layers, package-owned interfaces,
  generated files versus owned extension files, and a `doctor` command that
  catches drift before runtime.
- Collapse the application story to one TanStack Start path instead of
  multiple app/aesthetics/deploy variants.
- Prefer vertical resource slices over pure hexagonal folder separation:
  resources own their repository ports and resource-specific adapters, while
  infrastructure stays generic.
- Build as a monorepo so optional datastore/feature packages can be installed
  only when an app asks for them. Drizzle-backed SQL and Airtable-backed
  resources should both fit the same repository/bridge rails.
- Treat dependency pinning and import boundaries as first-class guardrails for
  AI-assisted contributors.

Documents:

- [framework-plan.md](./framework-plan.md) - first-pass architecture plan.
