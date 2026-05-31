# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **single-package ESM TypeScript library** (`@soshi1822/libxml2js`) that wraps **libxml2 compiled to WebAssembly**. There is no HTTP server, Docker Compose stack, or monorepo.

### Services

| Component | Notes |
|-----------|--------|
| **Node.js** | Required (≥ 16; CI uses 20.x). No long-running service—use one-off `node` scripts against `dist/`. |
| **`lib/libxml2-wasm.mjs`** | **Required** for compile and runtime. Not committed (`lib/` is gitignored). |
| **Emscripten** | Only needed to **rebuild** WASM from `libxml2` submodule—not for normal TS/library work. |

### Standard commands

See `package.json` and `.github/workflows/release.yml`:

| Task | Command |
|------|---------|
| Install deps | `npm ci` |
| Typecheck / build | `npx tsc` → outputs `dist/` |
| Lint / unit tests | **None** in this repo (no ESLint, no `test` script) |

### WASM artifact (non-obvious)

After `npm ci`, if `lib/libxml2-wasm.mjs` is missing, fetch prebuilt artifacts from the latest GitHub release (same as CI publish output):

```bash
mkdir -p lib
curl -sL "https://github.com/soshi1822/libxml2js/releases/download/v0.9.6/libxml2js-v0.9.6.tar.gz" -o /tmp/libxml2js-release.tar.gz
tar -xzf /tmp/libxml2js-release.tar.gz -C /tmp lib/libxml2-wasm.mjs lib/libxml2-wasm.d.mts
cp /tmp/lib/libxml2-wasm.* lib/
```

Adjust the version in the URL to match `package.json` `version` when newer tags exist.

To **rebuild** WASM locally: `git submodule update --init --recursive`, install Emscripten, then follow the `configure` / `make` / `emcc` steps in `.github/workflows/release.yml`.

### Hello-world smoke test

```bash
npx tsc
node --input-type=module <<'EOF'
import { XmlDocument } from './dist/index.mjs';
const doc = XmlDocument.from('<root><child>ok</child></root>');
console.log(doc.root.name, doc.xpathGet('//child')?.content);
doc.dispose();
EOF
```

Expected: `root ok`
