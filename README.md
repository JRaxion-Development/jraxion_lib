# jraxion_lib has moved to bp_lib

This library is now **[bp_lib](https://github.com/xDope7137/bp_lib)**. This repository is archived and gets no more updates.

**Download bp_lib:** [github.com/xDope7137/bp_lib/releases](https://github.com/xDope7137/bp_lib/releases)

## Switching from jraxion_lib

1. Download the latest bp_lib release. The zip unpacks to a folder called `bp_lib`.
2. Delete your old `jraxion_lib` folder and put `bp_lib` in `resources/`. Keep the folder name, because every BP Development script calls `exports['bp_lib']`.
3. In `server.cfg`, change `ensure jraxion_lib` to `ensure bp_lib`. Start it after your framework and ox_lib, and before the scripts that use it.

If you bought a script on the Cfx Portal, bp_lib may also be in your Granted assets.

## Links

- Docs: [docs.bhavikp.in/scripts/bp-lib](https://docs.bhavikp.in/scripts/bp-lib/)
- Scripts: [tebex.bhavikp.in](https://tebex.bhavikp.in/)
- Support: [docs.bhavikp.in/support](https://docs.bhavikp.in/support/)

The old jraxion_lib code stays here for reference under the MIT licence. bp_lib is a fork of peuren_lib by Peuren Development.
