# CHANGELOG — bili bridge fork

Fork of `dsh-connect-qoder` 1.27.1 (MIT, Copyright (c) 2026 LaoDing). This fork only tunnels outbound chat requests through the local bili bridge; all other upstream traffic (auth, check-in, usage, catalog) stays direct.

## Modified files and change points

- `lib/bili-bridge.js` (new): copied from `dsh-workbuddy-bili-bridge/lib/bili-bridge.js`. Exports `bridgeChatRequest` / `resetBridgeCache`; discovers the conversation id from `http://127.0.0.1:18787/__bili/plugin/status?conversationId=dsh&fallback=latest` (cache TTL 5000 ms, `BILI_BRIDGE_SID` pins it), injects the four `x-bili-plugin*` headers, rewrites the URL to `${proxy}/bili/${upstreamUrl}`, fails open if the daemon is unreachable. Env: `BILI_BRIDGE_ENABLED=0` bypass, `BILI_BRIDGE_MODE=plugin|wire`, `BILI_BRIDGE_TTL_MS`, `BILI_PROXY`.
- `lib/host-heartbeat-BrpIt64I.js`:
  - ~L8: added `import { bridgeChatRequest } from "./bili-bridge.js";`.
  - `chatStream()` (~L1551–L1582): `const url = ${gateway}${chatPath}` and `pathSigFrom(url)` / cosy bearer signing still use the ORIGINAL upstream URL; immediately before the HTTP call insert `const bridged = await bridgeChatRequest(url, headers);` and change `this.fetchImpl(url, { headers, ... })` to `this.fetchImpl(bridged.url, { headers: bridged.headers, ... })`. No other request site changed.
  - Identity: `QODER_SETTINGS_NS` → `dsh-connect-qoder-bili`; all `/plugins/dsh-connect-qoder/...` route constants → `/plugins/dsh-connect-qoder-bili/...`; logger prefix, heartbeat document `package` field, heartbeat filename (`.qoder-bili-host-heartbeat.json`), version constant `0.1.0`.
- `lib/index.js`: providers `qoder` / `qoder-global` → `qoder-bili` / `qoder-bili-global` (incl. the adapter default `providerId`), display names suffixed " (bili bridge)", loader/entry id `dsh-connect-qoder-bili`, settings-namespace probe, retry-policy paths and logger prefixes updated; web route constants re-prefixed.
- `lib/client.js`: module id and `QODER_PACKAGE_NAME` → `dsh-connect-qoder-bili`; GitHub URL → `JYXxXYXxX/dsh-connect-qoder-bili`; `/plugins/dsh-connect-qoder-bili/...` route constants; settings namespace + candidates (`qoder-bili`), sidebar panel id, settings-section fallback id, model-label/composer provider ids, slot ids, style-injector keys, logger prefixes; inline locale `section.label` / `section.title` show "(bili bridge)" in zh/en; no separate `locale/*.json` files exist in this package.
- `lib/transfer-Bb_d81e3.js`, `lib/bin.js`, `lib/bin.d.ts`, `lib/index.d.ts`: incidental identity string updates (comments / usage text / constants) so no runtime `dsh-connect-qoder` spelling without the `-bili` suffix remains.
- `package.json`: `name` `dsh-connect-qoder-bili`, `version` `0.1.0`, `author` `JYXxXYXxX`, `copyright` keeps `Copyright (c) 2026 LaoDing` and adds `© 2026 JYXxXYXxX`, bin key renamed, displayName suffixed, repository/homepage/bugs point to `https://github.com/JYXxXYXxX/dsh-connect-qoder-bili`, icon path retained (`icons/dsh-connect-qoder-128.png`, asset copied unchanged), `dsh.bundle.patch` retained.
- `cordis.patch.yml`: insert entry `id: dsh-connect-qoder-bili`, `name: 'dsh-connect-qoder-bili'` (distinct from upstream to avoid route/provider collision).
- `README.md`: prepended fork notice (upstream MIT attribution, bridge scope, four headers and env vars), h1 renamed. `LICENSE` and upstream copyright preserved unchanged.

## Verification

Run from the fork root: `node --check` on every changed `.js`; `JSON.parse` on `package.json` and `screenshots.json`; grep for `dsh-connect-qoder` without the `-bili` suffix (expected: only asset filenames / upstream attribution in fork notice / docs links). See final report for the exact results.

## Notes

- Do NOT install or publish this fork here — the parent agent handles installation and release.
- No `git init` / commit / push was run.
