# schnitzel-offsets

DataModel memory-offset profiles for SchnitzelBootstrapper, one per Roblox **Windows** build, keyed by the build hash.

`offsets.json` holds the newest builds. The bootstrapper fetches it, matches the running build's version hash, and **validates every offset live against the running client before using it** — fail-closed: a stale or wrong entry simply falls back to the built-in seed / AI mode, so a bad list can never cause a wrong memory write.

- Offsets are plain byte-offset numbers. No personal data.
- `-1` = that field is not pinned on any build yet (read-only extras such as ClockTime / Sun & Moon size / CurrentCamera).
- Builds `0.750` and `0.751.x` currently share the same DataModel layout, so their profiles are identical.

New builds are appended as they are dumped; the list keeps the newest few.
