# OnAir: file structure

Every tracked file in the private source repository, 190 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── .github/
│   └── workflows/
│       └── ci.yml
├── docs/
│   ├── media/
│   │   ├── demo.gif
│   │   ├── demo.mp4
│   │   ├── diagnostics.png
│   │   ├── home.png
│   │   └── player.png
│   ├── ADAPTERS.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── FAILOVER.md
│   └── IPC_API.md
├── resources/
│   ├── icon.png
│   └── icon.svg
├── scripts/
│   ├── install-local.sh
│   └── render-icon.sh
├── src/
│   ├── main/
│   │   ├── adapters/
│   │   │   ├── sources/  (8 files)
│   │   │   ├── base.ts
│   │   │   ├── intercept.ts
│   │   │   ├── pool.ts
│   │   │   └── registry.ts
│   │   ├── channels/
│   │   │   ├── canonical.ts
│   │   │   ├── listings.ts
│   │   │   └── scheduler.ts
│   │   ├── db/
│   │   │   ├── queries/  (5 files)
│   │   │   ├── connection.ts
│   │   │   ├── maintenance.ts
│   │   │   └── migrations.ts
│   │   ├── dev/
│   │   │   ├── fixture-adapter.ts
│   │   │   └── hls-fixture.ts
│   │   ├── discovery/
│   │   │   ├── fetcher.ts
│   │   │   ├── normalizer.ts
│   │   │   └── scheduler.ts
│   │   ├── engine/
│   │   │   ├── cache.ts
│   │   │   ├── candidates.ts
│   │   │   ├── index.ts
│   │   │   ├── matcher.ts
│   │   │   ├── prober.ts
│   │   │   ├── scoring.ts
│   │   │   ├── targets.ts
│   │   │   └── warmer.ts
│   │   ├── ipc/
│   │   │   └── handlers.ts
│   │   ├── playback/
│   │   │   ├── adblock.ts
│   │   │   ├── cors.ts
│   │   │   ├── failover-session.ts
│   │   │   ├── manager.ts
│   │   │   ├── off-air.ts
│   │   │   ├── proxy.ts
│   │   │   ├── webview-verify.ts
│   │   │   └── webview.ts
│   │   ├── sources/
│   │   │   └── bulk-add.ts
│   │   ├── index.ts
│   │   └── types.ts
│   ├── preload/
│   │   └── index.ts
│   └── renderer/
│       ├── src/
│       │   ├── components/  (25 files)
│       │   ├── context/  (2 files)
│       │   ├── hooks/  (4 files)
│       │   ├── lib/  (3 files)
│       │   ├── playback/  (3 files)
│       │   ├── screens/  (8 files)
│       │   ├── styles/  (1 files)
│       │   ├── App.module.css
│       │   ├── App.tsx
│       │   ├── css-modules.d.ts
│       │   ├── env.d.ts
│       │   └── main.tsx
│       └── index.html
├── tests/
│   ├── adapters/
│   │   ├── builtins.test.ts
│   │   ├── intercept.test.ts
│   │   ├── pool.test.ts
│   │   ├── registry.test.ts
│   │   └── stub.test.ts
│   ├── browser/
│   │   ├── globals.d.ts
│   │   └── never-black.test.ts
│   ├── channels/
│   │   ├── canonical.test.ts
│   │   ├── listings.test.ts
│   │   └── scheduler.test.ts
│   ├── db/
│   │   ├── queries/
│   │   │   ├── channels.test.ts
│   │   │   ├── events.test.ts
│   │   │   ├── games.test.ts
│   │   │   ├── reliability.test.ts
│   │   │   └── sources.test.ts
│   │   └── migrations.test.ts
│   ├── discovery/
│   │   ├── normalizer.test.ts
│   │   └── scheduler.test.ts
│   ├── engine/
│   │   ├── cache.test.ts
│   │   ├── candidates.test.ts
│   │   ├── integration-cache.test.ts
│   │   ├── integration.test.ts
│   │   ├── matcher.test.ts
│   │   ├── prober.test.ts
│   │   ├── scoring.test.ts
│   │   ├── targets.test.ts
│   │   └── warmer.test.ts
│   ├── fixtures/
│   │   ├── channel-pages/
│   │   │   ├── ntv-st.json
│   │   │   ├── streamsports99-ru.json
│   │   │   └── zlive-st.json
│   │   ├── media/
│   │   │   ├── a/  (7 files)
│   │   │   └── b/  (7 files)
│   │   └── hls-fixture.test.ts
│   ├── helpers/
│   │   ├── db.ts
│   │   ├── electron-mock.ts
│   │   └── playwright-mock.ts
│   ├── playback/
│   │   ├── adblock.test.ts
│   │   ├── continuity.test.ts
│   │   ├── cors.test.ts
│   │   ├── error-classify.test.ts
│   │   ├── failover-session.test.ts
│   │   ├── manager-failover.test.ts
│   │   ├── manager.test.ts
│   │   ├── off-air.test.ts
│   │   ├── stall-machine.test.ts
│   │   ├── webview-verify.test.ts
│   │   └── webview.test.ts
│   ├── renderer/
│   │   └── guide.test.ts
│   └── sources/
│       └── bulk-add.test.ts
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── electron-builder.yml
├── electron.vite.config.ts
├── eslint.config.js
├── jest.config.js
├── package-lock.json
├── package.json
├── tsconfig.json
├── tsconfig.node.json
└── tsconfig.web.json
```
