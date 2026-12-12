# Third-party notices

SpireAutopsy reuses source code from two MIT-licensed projects. Vendored files carry a header naming their origin and
commit; `tools/sync_upstream.py` regenerates them from the commits pinned in `UPSTREAM.lock`.

## spire-advisor (https://github.com/YuuLuo/spire-advisor) — MIT

Commit 5ee19efb6a881a64a13aa5c5f99d633559843925. Used: `mod/vendor/**` (observation encoder HostSrc, client shims,
decision scanner, frame source, read-only input / selection / draw-knowledge hooks, TCP client, managed-server
launcher, log), `server/{infer,protocol,ux_guard,mirror_probe}.py`, `server/spire/*.py`, `server/start_server.*`,
`vocab/{vocab,removal-ratings}.json`. The bookkeeping in `mod/src/Autopsy/AutopsyLoop.cs` (asked decision -> taken
action, `SelectionStep`) follows `mod/src/Advisor/Advisor.cs`. Its license text: `server/UPSTREAM_LICENSE`.

## spirenet (https://github.com/YuuLuo/spirenet) — MIT

Commit 192d5c650e8156481db515c67fc5fa182e6c7a13. `host-patches/files/NullGodot.cs` and
`host-patches/files/prepare_game_dir.py` are modified versions of `host/SpireHost.Core/Boot/NullGodot.cs` and
`host/tools/prepare_game_dir.py`; `server/autopsy/wire.py` mirrors the wire layout of `py/spire/proto.py` and
`py/spire/schema.py`; the Windows Job Object code in `server/autopsy/host_pool.py` follows `py/spire/host.py`.
SpireHost itself and the SpireNet weights are not redistributed: users build / download them.

MIT License

Copyright (c) 2026 YuuLuo

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Slay the Spire 2 is a trademark of Mega Crit. This project is not affiliated with Mega Crit; it contains no game
files, no game texts and no decompiled game code.

## bcdec (https://github.com/iOrange/bcdec) — MIT (or The Unlicense)

`server/autopsy/bc7.py` is a Python port of `bcdec_bc7` from `bcdec.h` v0.985; its partition tables are generated from
that file. Used to decode the relic and potion pictures of the player's own installed game into their private art
cache. Chosen license: MIT.

MIT License

Copyright (c) 2022 Sergii Kudlai

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
