This project uses Node.js (22.18+) with npm. Do not use Bun.

- Run TypeScript directly with `node <file>.ts` (native type stripping). Don't use `ts-node`, `tsx` or a build step.
- Use `npm install`, `npm run <script>` and `npx <package>`.
- Only erasable TypeScript syntax is supported (no `enum`, `namespace` or parameter properties); `erasableSyntaxOnly` enforces this.
- Include the `.ts` extension in relative imports.
- Use built-in `node:` modules (e.g. `node:fs/promises`) rather than adding dependencies.

## Workflow

Events live in `calendar.ts`. After editing them, run `npm run build` to regenerate `calendar.ics`, and `npm run typecheck` to check types.
