# AGENTS.md

## Cursor Cloud specific instructions

This repository (`bench_crud`) is a benchmark/profiling suite for the Tarantool
[`crud`](https://github.com/tarantool/crud) module. It is not a standalone app:
the benchmark scripts `require('bench_crud.*')` and `require('crud.*')`, so they
must run from inside a checkout of `crud` that has `bench_crud` symlinked into it
and the `crud` rocks installed.

### Layout (set up by the update script)
- The `crud` repo is cloned at `~/crud`.
- `~/crud/bench_crud` is a symlink to this repo at `/workspace`.
- Rocks (`crud`, `vshard`, `ddl`, `luatest`, `luacheck`, `luabench`) are installed
  into `~/crud/.rocks`.
- Always run benchmarks/profiles from the `~/crud` directory (not `/workspace`),
  so that `require('bench_crud.*')` and the `crud` rock resolve correctly.

### System dependencies (already installed in the VM snapshot; NOT in the update script)
- `tarantool` + `tt` (from the official tarantool.io apt repo) and `tarantool-dev`
  (needed for the Lua headers when building rocks such as `luabench`).
- If a fresh pod is ever missing these, reinstall with:
  `curl -L https://tarantool.io/release/3/installer.sh | sudo bash` then
  `sudo apt-get install -y tarantool tt tarantool-dev`.

### Running the benchmarks (the "application")
The benchmarks use the `luabench` runner installed in `~/crud/.rocks/bin`:
```bash
cd ~/crud
.rocks/bin/luabench -d 1s bench_crud/get_bench.lua      # single file
.rocks/bin/luabench -d 1s bench_crud/                   # discover *_bench.lua
```
Available bench files: `get_bench`, `replace_bench`, `insert_bench`,
`update_bench`, `upsert_bench`, `delete_bench`, `multiple_bench`. Each compares a
raw `box.space` operation against the equivalent `crud` storage-API call.

`bench_crud/setup.lua` is auto-required by every bench file; it runs `box.cfg`,
creates the `customers` space, and removes `*.xlog`/`*.snap` from the current
directory on start (harmless `rm: cannot remove '*.xlog'` warnings appear on a
clean dir).

### CPU profiling / flamegraphs (secondary feature — currently broken upstream)
The `profile_*.lua` scripts (`tarantool ./bench_crud/profile_crud_replace.lua`)
use `misc.sysprof` in `mode = 'C'`. On the current Tarantool 3.7.0 build the
sysprof **C-stack** sampler (`sysprof_signal_handler`/`stream_guest`) segfaults
under sustained load, so these profile scripts crash. This is an upstream
Tarantool sysprof limitation, not an environment/setup problem (sysprof
`mode = 'D'` works; `mode = 'C'`/`'L'` crash). The benchmark suite itself is
fully functional.

### Lint / test
- The repo's own `crud` lint/test (`make lint`, `make test`) require the
  Tarantool Enterprise SDK pulled from a private S3 bucket and are not runnable
  here. `luacheck` is installed in `~/crud/.rocks/bin` if ad-hoc linting is needed.
