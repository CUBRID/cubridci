[![image size](https://img.shields.io/docker/image-size/cubridci/cubridci/test_rl8.10?label=image%20size)](https://hub.docker.com/r/cubridci/cubridci/tags?name=test_rl8.10)

# CUBRID test image — Rocky Linux 8.10

This branch defines `cubridci/cubridci:test_rl8.10`, the image that runs the CUBRID QA
categories through CTP. It unifies the two older test images, `test_shell` and
`test_sqlmedium`, into one image that covers every category below.

**CUBRID is not baked in.** The image carries the CTP runtime and its OS dependencies only.
Inject a build into `$CUBRID` before running a test. To produce that build, use the
[`build_rl8.10`](https://github.com/CUBRID/cubridci/tree/build_rl8.10) branch and its image.

The image definition is `docker/ci/` — `Dockerfile` and `docker-entrypoint.sh`.

## The tag

Jenkins multibranch on `ci.cubrid.org` builds `docker/ci` on every push to this branch and
pushes the result as `cubridci/cubridci:test_rl8.10`. The tag appears on Docker Hub about a
minute after the push. A new branch needs no job registration — Jenkins picks it up on its own.
Jenkins itself is reachable only from the internal network.

|            |                                                                                       |
| ---------- | ------------------------------------------------------------------------------------- |
| Base       | `rockylinux/rockylinux:8.10`                                                           |
| Size       | 786 MB on disk, 266 MiB to pull                                                        |
| Runtime    | JDK 8 (`java-1.8.0-openjdk-devel-1:1.8.0.462.b08-2.el8`, as on the regression hosts of gha-ci's categories), gcc/g++, make, gdb, git, valgrind |
| Tools      | csh, expect, dos2unix, lcov, bc, jq, lsof, file, diffutils, net-tools, telnet, wget    |
| ssh        | `openssh-server` with host keys generated; CTP reaches nodes and shell cases over ssh   |
| Locales    | `en_US.UTF-8`, `ko_KR.UTF-8`, `ko_KR.EUC-KR`                                            |
| TZ         | `Asia/Seoul`                                                                           |
| Node acct  | `qa` (`$NODE_USER`), no password baked in — see [Multi-node categories](#multi-node-categories) |

The toolchain stays in the image on purpose: several categories compile at run time. isolation
builds ctltool with make and gcc, ha_repl and cdc_repl build their helpers with gcc, and the
jdbc category compiles cases with javac.

## Usage

```
/entrypoint.sh checkout [<category>]
/entrypoint.sh test [<category>]
/entrypoint.sh node
/entrypoint.sh coverage [<category>]
/entrypoint.sh <command> [<args>...]
```

A CI that splits a category across containers has [four more](#verbs-for-a-split-run).

One category per run. The argument overrides `$TEST_SUITE`; give it either way.

| Verb       | What it does                                                                         |
| ---------- | ------------------------------------------------------------------------------------ |
| `checkout` | Clones `cubrid-testtools` into `/home`, then checks out the category's test-cases repo there with that CTP's `prepare_tc`. Retries five times with a growing delay. `rqg` gets a third repo, narrowed to the one directory it needs. |
| `test`     | Runs the category through CTP, collects JUnit XML, and judges the result.              |
| `node`     | Prepares this container as a CTP node and waits. Needed on every host the controller does not run on. |
| `coverage` | Writes an lcov file for this container alone. `test` collects the controller itself and runs this on the other nodes, so it is only for collecting by hand. |

`test` never checks out on its own — run `checkout` first, or mount the trees. `$GHI_TOKEN` lives
inside `checkout` only; the git credential is removed when `checkout` exits, so the test step
never sees it.

### Where the cases and CTP come from

Two ways, both supported, and `test` treats them alike:

- **`checkout` inside the container**, what the CI does. It checks `cubrid-testtools` and the
  category's cases repo out into `/home` at what `$BRANCH_TESTTOOLS` and `$BRANCH_TESTCASES`
  name. `cubrid-testtools` is a clone the first time and a fetch and reset after that. The
  cases repo comes through `CTP/common/script/prepare_tc` of that `cubrid-testtools`, the one
  test-case checkout CUBRIDQA-1735 gives every consumer; a `cubrid-testtools` without the script
  stops `checkout`. `$ENGINE_COMMIT`, when set, goes to `prepare_tc` as the engine commit under
  test (`-e`). Its line reads `[checkout] <cases repo> @ <branch or commit> -> <40-hex>`.
- **Trees prepared on the host and mounted** at `/home/cubrid-testtools` and `/home/<cases repo>`,
  with no `checkout` at all. `test` only asks that the directories be there, so a host copy — a
  `git worktree`, a tree carrying local edits — works as it stands.

`$BRANCH_TESTCASES` and `$BRANCH_TESTTOOLS` are read by `checkout` and say nothing about a mounted
tree. `$BRANCH_TESTTOOLS` decides two things: the branch `cubrid-testtools` is cloned at — and
`cubrid-testtools-internal` for `rqg` — and `$CTP_BRANCH_NAME`, the revision name CTP reports for
itself. Use `develop`: CTP's `master` has not moved since January 2021.

**Once a run starts, neither tree moves.** Two paths could move them and both are off. CTP's own
case-tree update is one: `test` forces `testcase_update_yn=false` into the conf of every
shell-runner category — `shell`, `shell_heavy`, `shell_long`, `cci`, `ha_shell`, `rqg`, the only
ones that read the key — because its upstream default has flipped before and a mounted CTP copy
brings whatever value its owner left. Every one of those confs is a copy `test` writes, so a
mounted CTP tree keeps the files CTP ships as they are; `checkout rqg`'s one-line patch of the
generator is the one edit still made in place. CTP's self-update is the other path, off through
`CTP_SKIP_UPDATE=1`.

**Running `checkout` a second time does move the tree.** It fetches the branch again and resets to
the remote tip, so a tree at an earlier commit — or on another branch, if `$BRANCH_TESTCASES`
changed — is moved, and `git clean -df` drops uncommitted edits. For `cubrid-testtools` it prints
what the tree held first and warns when the branch differs, but it never refuses: a retry re-runs
`checkout`, and that is a normal path. Mount the tree instead if local edits have to survive.

**The `[provenance]` lines say what actually ran.** `test` prints them at the start and again as
soon as CTP returns:

```
[provenance] CUBRID 11.5.0 (11.5.0.2538-0364689) (64bit optdebug build for Linux) (Sep  7 2026 17:04:42)
[provenance] cubrid-testtools @ develop -> bdd79ed0e4a0a7b0d0c8fd6c1b6f8e6d0a4a0b2c <subject>
[provenance] cubrid-testcases @ develop -> 3f2a1c9d8b7e6f5a4b3c2d1e0f9a8b7c6d5e4f3a <subject>
```

`rqg` adds a fourth line for `cubrid-testtools-internal`. The two blocks agreeing is the proof
that the run held one revision of everything from end to end; the closing block also catches the
two cases that install a release build over `$CUBRID` (see [Known limits](#known-limits)). Every
value is read out of the container itself, from `cubrid_rel` and `git`, never from the `BRANCH_*`
variables — and the hash is the identity, since the local branch of `cubrid-testtools` only
records what its first checkout asked for. **Mount a tree's `.git` along with it**, or its line reads
`@ unknown -> unknown (no usable git metadata)`; that is a note, not a failure.

### Running part of a category

Two variables narrow a run. Every category but `jdbc` takes `TEST_SCENARIO`, and every category
but `jdbc` and `sql_by_cci` takes `TEST_EXCLUDE`. `test` reads them, not `checkout`: a path can
only be checked once the tree holding it is there.

| Variable        | Value                              | Unset                           | Set empty               |
| --------------- | ---------------------------------- | ------------------------------- | ----------------------- |
| `TEST_SCENARIO` | absolute path to **one directory** | the category's own scenario     | same as unset           |
| `TEST_EXCLUDE`  | absolute path to **one file**      | the category's own exclude list | **nothing is excluded** |

`test` checks both before it starts anything: an absolute path, and a directory or a file that is
really there. A relative path, a missing directory or a missing exclude file stops the run. The
last of those is deliberately stricter than the runners are — the sql runner excludes nothing at
all when the file it was handed is missing, and the shell runner dies only once the containers are
up and the cases are checked out.

`jdbc` refuses both. Its scenario is the project root, `JdbcLocalTest` collects cases by
annotation rather than by path, so a subdirectory yields no cases at all, and it reads no exclude
list. `sql_by_cci` refuses `TEST_EXCLUDE`: the key sits in its conf, but `ccqt` is never handed it.

**What a line in an exclude file means differs by runner.** The image passes the file through
untouched, so it has to be written for the runner that will read it.

| Runner | One line is | A line naming a directory |
| ------ | ----------- | ------------------------- |
| `sql`, `medium`, either under `MEMORY_LEAK` | a substring of the case path relative to the scenario root — a `sql/` prefix matches nothing | excludes everything under it |
| the six shell-runner categories | a substring of the case path, starting at the category directory: `shell/_06_issues/...` | excludes everything it matches |
| `isolation` | a substring of the `.ctl` path: `_01_ReadCommitted/.../x.ctl` | **one case only** — the first match ends that line |
| `ha_repl` | a substring of the `.test` path: `sql/_04_.../cases/1005.test` | one case only |

**`isolation` excludes nothing by default**, and neither does the nightly regression: CTP's
`run_isolation.sh` never writes the key. The cases repo does carry a list of 18 — the cases whose
`.answer` holds an issue key and nothing else, see [Known limits](#known-limits) — so name it
yourself to skip them:

```
-e TEST_EXCLUDE=/home/cubrid-testcases/isolation/config/daily_regression_test_excluded_list_linux.conf
```

**There is no entry point for a case list.** CTP's `scenario` is one directory, and no runner takes
a list of cases to include. To run an arbitrary set — the failures of an earlier run, or one
container's share of a split — build a partial tree on the host and mount it where the cases repo
goes.

### Categories

| Category      | Test cases repo               | `GHI_TOKEN` | Cases           | One container | JUnit XML |
| ------------- | ----------------------------- | ----------- | --------------- | ------------- | --------- |
| `sql`         | `cubrid-testcases`            | no          | 17,451          | about 30 min  | yes       |
| `medium`      | `cubrid-testcases`            | no          | 975             | about 3 min   | yes       |
| `shell`       | `cubrid-testcases-private-ex` | **yes**     | 3,468 case dirs | tens of hours | yes       |
| `shell_heavy` | `cubrid-testcases-private-ex` | **yes**     | 142             | hours         | yes       |
| `shell_long`  | `cubrid-testcases-private`    | **yes**     | 131             | days          | yes       |
| `cci`         | `cubrid-testcases-private`    | **yes**     | 322             | 90 min (est.) | yes       |
| `isolation`   | `cubrid-testcases`            | no          | 6,778           | 5 to 9 hours  | no        |
| `sql_by_cci`  | `cubrid-testcases`            | no          | 17,451          | about 41 min  | yes       |
| `jdbc`        | `cubrid-testcases-private`    | **yes**     | 2,407           | about 3 min   | yes       |
| `ha_repl`     | `cubrid-testcases`            | no          | scenario-driven | see below     | no        |
| `ha_shell`    | `cubrid-testcases-private`    | **yes**     | 373 case dirs   | see below     | yes       |
| `rqg`         | `cubrid-testcases-private`    | **yes**     | 104             | hours (est.)  | yes       |

`shell`, `shell_heavy`, `shell_long`, `isolation`, `ha_shell` and `rqg` are too slow to run
whole in one run; split them by scenario directory with `$TEST_SCENARIO`, which now reaches
`shell` too — see [Running part of a category](#running-part-of-a-category). The other categories
finish in one run.

`shell_heavy` and `shell_long` are the shell runner over other case trees — `shell_heavy` for
cases that need a lot of disk or memory, `shell_long` for cases that take an hour or more
each. CTP ships no conf for either, so `test` derives one from `conf/shell_ci.conf` and
overrides five keys: the scenario, its exclude list, the case timeout (7,200 s for
`shell_heavy`, 54,000 s for `shell_long`), the retry count (0) and the report label. The other
categories get a copy of their stock conf at `conf/<category>_runtime.conf`; `test` never edits a
conf CTP ships. Their results land under `result/shell/`, like `shell`, but the JUnit XML is named
after the category.

`cci` tests the CCI driver itself: every case compiles a small C program against
`$CUBRID/include` and `libcascci` and then runs it. It is not `sql_by_cci`, which runs the SQL
cases through cci instead of jdbc. It is another shell variant, so its conf is derived from
`conf/shell_ci.conf` like the others, with the nightly regression's case timeout of 7,200 s and
no retry. **It passes no exclude list.** There is no general one in the cases repo — not on any
of its 57 branches — and the only lists there belong to the driver-server compatibility test,
which are keyed by version and stop at 11.2.0. The nightly names a list that is not in the repo
at all and gets away with it because it does not run cci through CTP; CTP refuses to start when
that key points at a missing file, so the key is left empty instead. `$TEST_SCENARIO` runs part
of the tree. Results land under `result/shell/`, and the report is `test-cci.xml` (`<os>_<category>_<bits>_<build type>.xml` with CUBRID/cubrid-testtools#797). A run over more than one case shares one
`ccidb` database, and that costs cases — see the known failures below.

`ha_repl` runs the public `cubrid-testcases/sql` tree, and CTP converts those SQL cases to their
HA form. The whole default scenario is large — `sql/_01_object` alone is 3,327 cases and took
2 hours 30 minutes on two containers — so point `$TEST_SCENARIO` at part of it.

`ha_shell` is the shell runner over `HA/shell`, so it is derived from `conf/shell_ci.conf` the
same way `shell_heavy` and `shell_long` are, with a 7,200 s case timeout — CTP's own
`conf/ha_shell.conf` holds nothing but comments and a scenario pointing at the public cases
repo. On top of the five shell keys it writes the master node as an env instance and the slave
as that instance's `relatedhosts`; the ports and the HA port come from the `default.*` keys it
inherits. Each case builds its own HA pair by calling `setup_ha_environment` from
`$init_path/make_ha.sh`, which reaches the slave over ssh. The report is `test-ha_shell.xml` (`<os>_<category>_<bits>_<build type>.xml` with CUBRID/cubrid-testtools#797)
under `result/shell/`.

`rqg` generates random queries against a database and checks that the server survives them.
It is the shell runner again — CTP routes `rqg` through it and only splits the result directory
apart — so its conf comes from `conf/shell_ci.conf` like the other shell variants, with the
nightly regression's case timeout of 36,000 s and its exclude list,
`random_query_generator/config/daily_regression_test_exclude_list_RQG.conf`, which is empty
upstream — so nothing is excluded, and the one known failure below is enough to make a
whole-tree run exit 1. Results land under `result/rqg/`, and the report is `test-rqg.xml` (`<os>_<category>_<bits>_<build type>.xml` with CUBRID/cubrid-testtools#797).

The generator itself is not in the test-cases repo. It is perl, it lives in
`cubrid-testtools-internal`, and `checkout rqg` fetches that repo too; `test rqg` points
`$RQG_HOME` at it. That repo is 1.1 GB and rqg needs 5.5 MB of it, so the clone is filtered
down to `random_query_generator` alone; `--depth 1` by itself still fetches every blob at that
depth.
The tool reaches CUBRID from perl through `DBI` and `DBD::cubrid`, both of which the image
carries. `checkout` also patches one line of the tool: `GenTest/Properties.pm` uses
`defined(@array)`, which perl 5.22 turned into a fatal error, so the tool cannot start
unpatched. If the patch ever finds nothing left to do because the tool was fixed upstream,
`checkout` still succeeds — it checks the file, not the edit.

**`rqg` needs a build with debug symbols**, the same as a memory-leak run. Its cases kill the
server in the middle of a run and then count the cores it left, and the `fault_injection` cases
hand those cores to CTP's `analyzer.sh`, which comes with the `cubrid-testtools` checkout and
is already on `$PATH`; a release build is `-O2 -DNDEBUG` with no `-g`, so nothing readable comes
out of them and the run passes anyway. `test` reads the build type out of
`cubrid_rel` and refuses anything that is not a `debug` or `optdebug` build. Inject what the CI
publishes as its debug artifact.

**Inject a fresh CUBRID for every rqg run.** The runner deletes
`$CUBRID/lib/libcubrid_all_locales.so` before each case, so a build whose
`conf/cubrid_locales.txt` still lists locales loses the library those entries need and
`createdb` fails — with a locale error, then a chain of connection failures that read like
something else entirely. A freshly installed build has that file empty, so this only bites when
one build is reused across runs. The image cannot prevent it: pre-building the library does not
help when the runner removes it, and `conf/` is restored from the runner's own snapshot.

`ha_repl` and `ha_shell` need two hosts. Every other category runs in a single container.

### Memory-leak runs

`MEMORY_LEAK=yes` runs `sql` or `medium` under valgrind. It is not a category of its own: CTP
reads `enable_memory_leak` from the `[sql]` section of the conf, and the SQL runner then starts
the server and the broker through valgrind's memcheck. No other category reads that key.

**It needs a build with debug symbols.** A release build is `-O2 -DNDEBUG` with no `-g`, so
memcheck can only report bare addresses — the run would still finish and pass, leaving reports
nothing can be read out of. `test` reads the build type out of `cubrid_rel` and refuses anything
that is not a `debug` or `optdebug` build. What the CI publishes as its debug artifact is an
`optdebug` build, and that is what to inject.

`test` derives `conf/memoryleak_<category>.conf` from the category's own conf and sets three
keys — `enable_memory_leak=yes`, and the two `cubrid.conf` parameters the nightly regression
raises for this run, `log_compress=false` and `shutdown_wait_time_in_secs=2147483647`. Under
valgrind a shutdown takes far longer than the default wait allows. Point `$TEST_SCENARIO` at a
subdirectory to run part of a tree; the whole of `sql` under valgrind is not practical.

The valgrind logs are collected into `$TEST_REPORT` as `memory_<category>_<build>_<timestamp>/`.
**Leaks do not decide the exit code** — the verdict is the same case-by-case SQL result as a
plain run. Memcheck reports reachable blocks for a healthy server too, and the image has no
baseline to judge them against, so read the reports yourself. A run that produced no report at
all does fail, because the SQL verdict alone would hide it.

```console
$ nerdctl run --rm -v /path/to/CUBRID:/home/CUBRID \
    -e TEST_SUITE=sql -e MEMORY_LEAK=yes \
    -e TEST_SCENARIO=/home/cubrid-testcases/sql/_01_object/_01_type/_004_integer \
    cubridci/cubridci:test_rl8.10 test
```

### Code coverage runs

`CODE_COVERAGE=yes` collects gcov data after the run, for **any** category. Unlike a
memory-leak run it needs no conf key and is not a category of its own: the instrumented
binaries write their `.gcda` by themselves.

**It needs a coverage build, and that build's source tree.** Make both in the build image:

```console
$ nerdctl run --rm -v /shared:/out -e GCOV_OUTPUT_DIR=/out \
    cubridci/cubridci:build_rl8.10 bash -lc '/entrypoint.sh checkout develop && /entrypoint.sh coverage'
```

That leaves two archives, named as the code coverage guide names them:

| Archive                                     | Holds                                                  |
| ------------------------------------------- | ------------------------------------------------------ |
| `CUBRID-<version>-gcov-Linux.x86_64.tar.gz`     | the install tree — unpack it so it lands at `/home/CUBRID` |
| `cubrid-<version>-gcov-src-Linux.x86_64.tar.gz` | the source tree with the `.gcno` — unpack it so it lands at `/home/cubrid` |

**Unpack the source archive so its tree lands where it was built.** The `.gcda` paths are
compiled into the binaries, and both images build and test under `/home`, so a tree at
`/home/cubrid` needs no path rewriting at all — neither `GCOV_PREFIX` nor lcov's
`geninfo_adjust_src_path`, which is all the nightly regression's rewriting is for. The archive's
top-level directory is `cubrid`, so `tar -C /home -xzf <source archive>` is the whole of it.
Point `$COVERAGE_SRC` elsewhere only if the build used a different path.

**Unpack it, do not bind-mount a shared tree.** The run writes its `.gcda` into that tree, so
two containers sharing one would mix their results, and the tree would be left dirty for the
next run. Each container needs its own copy.

`test` refuses a build that is not a coverage build — it reads the type out of `cubrid_rel`,
which prints `coverage debug` for one. Every container also clears its own tree of `.gcda`,
because gcov merges into an existing one and the two runs would be mixed together: the
controller before the run starts, and each container again once it has collected — a `node`
container outlives the run that used it.

**CUBRID is stopped before the data is read.** An instrumented process writes its `.gcda` only
when it exits, and no runner reliably stops the server — the SQL runner skips its own cleanup
whenever the run produced a core, and the shell runner never stops anything, since starting and
stopping is the case's job. Anything still running when the container exits is killed with
SIGKILL and its coverage is gone.

**The build type is read again after collecting.** A handful of cases install a release build
over `$CUBRID` from ftp.cubrid.org and are in no exclude list — `shell` `cbrd_26350` and
`ha_shell` `cbrd_24700`, the latter on the slave too. Every case after one of those leaves no
`.gcda` at all, and the collected file would still look like a full run, so `test` fails and
says so. The lcov file is still written, holding what ran before the replacement.

One lcov file per node is collected into `$TEST_REPORT`, named
`cubrid_[<category>]_<user>-<host>_<timestamp>.lcov` — the name the nightly regression's own
collector builds, so the category stays legible. **Merging and publishing are outside this
image**; it stops at the lcov file. Note that cc4c cannot merge these as they are: its
`coverage_monitor.sh` picks files up by a `.info` sidecar naming them, and rewrites their `SF:`
paths against a `cubrid-<build id>` source directory this layout deliberately does not have.
Every node and category here reports the same `/home/cubrid/...` paths, so plain `lcov -a`
merges them with no rewriting at all.

For `ha_repl` and `ha_shell` the slave runs its own server, so it holds coverage the controller
never sees. Give **every** node the same source tree at the same path and `CODE_COVERAGE=yes`;
the controller then collects each node's file over ssh, with the same `qa` account and
`$HA_NODE_PASSWORD` CTP itself uses, and a node it cannot reach fails the run.

`MEMORY_LEAK=yes` and `CODE_COVERAGE=yes` cannot both be on. There is nothing to gain — a
coverage build is already 7.5 times slower and memcheck multiplies that again — and a shutdown
that slow overruns the stop above, which puts the run back into the failure it exists to
prevent.

A coverage build is `-O0 --coverage`, so expect a run to take considerably longer than the same
one on a release build — `medium` took 1,236 s against 164 s on a release build (measured), a
factor of 7.5. At that factor `sql` is four to five hours and `isolation` is tens of hours, so
a whole category in one container is not always practical even though every category works.
The system headers are removed from the file afterwards. On the `medium` run above that took it
from 15,659 source files to 734 and from 51 MB to 8.2 MB, leaving the `.c` and `.cpp` count and
the coverage totals untouched — most of what goes is `/usr/include`, and the rest is the
duplicate records lcov emits once per object that included a header. Nothing wants them, and
cc4c strips the same `/usr/*` at merge time. The rest of cc4c's remove patterns are publishing
policy and stay out — this file is the raw product coverage.

`test` prints the rate it collected:

```
[coverage]   lines......: 38.2% (181577 of 474865 lines)
[coverage]   functions..: 48.9% (12376 of 25322 functions)
```

That is one category on its own, so it reads low, and it is not the figure the guide publishes:
that one is every category merged, with cc4c's publishing patterns removed as well. Do not
compare it against the QA homepage one for one.

```console
$ nerdctl run --rm -v /shared:/shared -e TEST_SUITE=medium -e CODE_COVERAGE=yes \
    cubridci/cubridci:test_rl8.10 bash -lc '
      tar -C /home -xzf /shared/CUBRID-*-gcov-Linux.x86_64.tar.gz &&
      tar -C /home -xzf /shared/cubrid-*-gcov-src-Linux.x86_64.tar.gz &&
      /entrypoint.sh checkout && /entrypoint.sh test'
```

### Environment

| Variable            | Default                    | Used by                                     |
| ------------------- | -------------------------- | ------------------------------------------- |
| `TEST_SUITE`        | (empty)                    | `checkout`, `test` — the category           |
| `BRANCH_TESTTOOLS`  | `develop`                  | `checkout` — branch of `cubrid-testtools`, and of `cubrid-testtools-internal` for `rqg`; every verb — `$CTP_BRANCH_NAME` |
| `BRANCH_TESTCASES`  | `develop`                  | `checkout` — test-cases branch, or a full commit SHA on `$TC_BRANCH` |
| `TC_BRANCH`         | (unset)                    | `checkout` — the branch of the commit in `$BRANCH_TESTCASES`; required when that is a commit, unused otherwise |
| `ENGINE_COMMIT`     | (unset)                    | `checkout` — the engine commit under test, given to `prepare_tc` as `-e`; unused when `$BRANCH_TESTCASES` is a commit |
| `GHI_TOKEN`         | (unset)                    | `checkout` of a private repo; required for `shell`, `shell_heavy`, `shell_long`, `cci`, `jdbc`, `ha_shell` and `rqg` |
| `TEST_REPORT`       | `/tmp/tests`               | `test` — where JUnit XML, leak reports and lcov files are collected; `node` creates it for the node account |
| `CUBRID_DATABASES`  | `/home/CUBRID/databases`   | every category — where CUBRID keeps `databases.txt`; `node` and `test` on an HA topology create it and give it to the `qa` account |
| `HA_NODE_PASSWORD`  | (unset)                    | `node`, and `test ha_repl` / `test ha_shell` — password for the `qa` account |
| `HA_SLAVE_HOST`     | (unset)                    | `test ha_repl`, `test ha_shell` — hostname of the slave node |
| `TEST_SCENARIO`     | the category's own scenario | `test` — the one directory to run instead; every category but `jdbc` |
| `TEST_EXCLUDE`      | the category's own exclude list | `test` — the exclude list to use instead, empty for none; every category but `jdbc` and `sql_by_cci` |
| `MEMORY_LEAK`       | `no`                       | `test sql`, `test medium` — run under valgrind |
| `CODE_COVERAGE`     | `no`                       | `test`, `node`, `coverage` — collect gcov data |
| `COVERAGE_SRC`      | `/home/cubrid`             | `test`, `node`, `coverage` with `CODE_COVERAGE=yes` — the coverage build's source tree |

Paths the image fixes: `$WORKDIR` = `/home`, `$CUBRID` = `/home/CUBRID`,
`$CTP_HOME` = `/home/cubrid-testtools/CTP`. `test rqg` also sets
`$RQG_HOME` = `/home/cubrid-testtools-internal/random_query_generator`.

`test` and `node` also read the build's `$CUBRID/share/scripts/cubrid.sh`, without its `CUBRID=`
line, as the installers do when they turn it into `~/.cubrid.sh`. The cases then run with the
variables an installed CUBRID gets, `MALLOC_TRIM_THRESHOLD_=0` among them, and a change to that
file reaches the tests with the build that makes it. An `[env]` line names the variables it set.
A build without the file stops `test` and `node`.

### Result and exit code

`test` exits 0 when every case passed and 1 otherwise. It does not trust CTP's own exit code —
several runners return 0 even when cases fail, or when java died with an exception. The verdict
comes from the runner's own result file: `summary_info` for sql and medium, `summary.info` for
sql_by_cci, `test_status.data` for the five shell categories, isolation, jdbc, ha_repl and rqg.
A run in which no case started is a failure, not a pass.

JUnit XML from the run is copied into `$TEST_REPORT`. isolation and ha_repl write no XML, and
sql_by_cci writes none with a `cubrid-testtools` that lacks
[CUBRID/cubrid-testtools#797](https://github.com/CUBRID/cubrid-testtools/pull/797). For those
`test` prints one warning line and judges the run from the result file as usual.

### Verbs for a split run

A CI that runs one category over many containers decides the split itself: which container gets
which cases, and when the whole run passes. These verbs do the parts that need to know CTP and the
case trees, for `sql`, `medium` and `shell`; `results` takes `sql_by_cci` too. Each takes paths,
writes only under them, and knows nothing of the CI or of the other containers. The category is an
argument here, never read from `$TEST_SUITE`.

| Verb | Arguments | What it does |
| ---- | --------- | ------------ |
| `cases` | `<category> <dir>` | Prints every case file under `<dir>`, one a line. A shell case is `<name>/cases/<name>.sh`. |
| `keep` | `<unit> <root> <list>` | Deletes every unit under `<root>` that `<list>` does not name. Entries are relative to `/home`. With `dir` they are top-level directories, kept whole; with `case` they are case files, and the `cases/` directory holding each is kept. |
| `results` | `<category> <out>` | Copies the result file into `<out>` (`summary_info`, merged from the whole result tree, or `test_status.data`) and the JUnit XML into `<out>/test-results`; for `shell`, `feedback.log` into `<out>/artifacts` as well. For `sql_by_cci` it copies the JUnit XML alone, and `<out>/test-results` stays empty when CTP wrote none. Works after a `test` that was killed part way. |
| `evidence` | `<category> <out> <cap>` | Archives the CTP log tree into `<out>/artifacts/ctp_log.tgz` and copies `ERROR_BACKUP` into `<out>/artifacts/ERROR_BACKUP`. A file larger than `<cap>` (`10G`, `500M`) is listed in `oversized.tsv` instead. |

`checkout` also takes full commit SHAs, and fails if a tree does not end on the commit asked for.
`$BRANCH_TESTCASES` takes one with its branch in `$TC_BRANCH`, as `prepare_tc` takes `-s` with
`-b`; the local branch then carries that name. `$BRANCH_TESTTOOLS` takes one only for a tree that
already has its `.git` (mounted, or checked out before; a fresh clone takes branches only).

### Run a container

`sql`, a public repo, so no token:

```bash
docker run --rm \
  -v "$PWD/CUBRID:/home/CUBRID" \
  -v "$PWD/reports:/tmp/tests" \
  cubridci/cubridci:test_rl8.10 \
  bash -lc '/entrypoint.sh checkout sql && /entrypoint.sh test sql'
```

`jdbc`, a private repo, so a token:

```bash
docker run --rm \
  -v "$PWD/CUBRID:/home/CUBRID" \
  -v "$PWD/reports:/tmp/tests" \
  -e GHI_TOKEN \
  cubridci/cubridci:test_rl8.10 \
  bash -lc '/entrypoint.sh checkout jdbc && /entrypoint.sh test jdbc'
```

`/home/CUBRID` must hold an installed CUBRID tree — `bin/cubrid_rel` has to be executable, and
`test` refuses to start without it.

To keep the container up and run several categories by hand, give it a PID 1 that reaps
zombies:

```bash
docker run -d --name cubrid-test \
  -v "$PWD/CUBRID:/home/CUBRID" \
  cubridci/cubridci:test_rl8.10 \
  bash -c 'while :; do sleep 3600 & wait $!; done'

docker exec cubrid-test /entrypoint.sh checkout medium
docker exec cubrid-test /entrypoint.sh test medium
```

`sleep` alone as PID 1 does not reap. Without a reaper, the `cub_server` of the first run stays
a zombie and the second run hangs in `cubrid server stop`, waiting on it forever.

### Multi-node categories

`ha_repl` and `ha_shell` each need two containers, and **their hostnames must differ**. CTP
builds its `ha_node_list` by running `hostname` over ssh on each node, so a single container —
and a single pod with two containers, which shares the UTS namespace — cannot host both. One
host runs the controller and the master; the other runs the slave.

Both need the same `HA_NODE_PASSWORD`. CTP authenticates to nodes by password only, so the `qa`
account gets its password at run time from that variable; the image bakes in none.

**Give each container its own CUBRID.** Both nodes rewrite `$CUBRID/conf` and create databases
under it, and the shell runner keeps a copy of the whole tree in the node account's home, so two
containers cannot share one host directory.

**`ha_shell` needs `CUBRID_DATABASES` to stay at `$CUBRID/databases`.** `node` and `test` create
whatever that variable names and give it to the `qa` account, so a node can register a database
outside the install tree, and `ha_repl` passes that way. `ha_shell` does not: CTP's HA setup
scripts `cd $CUBRID/databases` before `createdb`, and 85 of its case directories address that
path directly, so the database and its registry end up in different places — three of the four
`_37_elderberry` cases then fail with `Failed to connect to database server`. To give each node
its own storage, mount a host directory over `$CUBRID/databases` instead of moving the variable.

**Start the slave first**, then the master:

```bash
# slave
docker run -d --name han2 --hostname han2 \
  -v "$PWD/CUBRID-slave:/home/CUBRID" \
  -e HA_NODE_PASSWORD \
  cubridci/cubridci:test_rl8.10 \
  bash -lc '/entrypoint.sh checkout ha_repl && /entrypoint.sh node'

# controller and master
docker run --rm --name han1 --hostname han1 \
  -v "$PWD/CUBRID-master:/home/CUBRID" \
  -e HA_NODE_PASSWORD \
  -e HA_SLAVE_HOST=han2 \
  -e TEST_SCENARIO=/home/cubrid-testcases/sql/_01_object \
  cubridci/cubridci:test_rl8.10 \
  bash -lc '/entrypoint.sh checkout ha_repl && /entrypoint.sh test ha_repl'
```

`ha_shell` has the same shape. Its cases live in a private repo, so both containers also need
`GHI_TOKEN`:

```bash
docker run --rm --name has1 --hostname has1 \
  -v "$PWD/CUBRID-master:/home/CUBRID" \
  -e HA_NODE_PASSWORD -e GHI_TOKEN \
  -e HA_SLAVE_HOST=has2 \
  -e TEST_SCENARIO=/home/cubrid-testcases-private/HA/shell/_22_ha \
  cubridci/cubridci:test_rl8.10 \
  bash -lc '/entrypoint.sh checkout ha_shell && /entrypoint.sh test ha_shell'
```

The two containers must resolve each other by hostname. A docker or nerdctl bridge network
writes the peer into `/etc/hosts` for you. In Kubernetes, put the two pods behind a headless
Service and add `dnsConfig.searches`, or use `hostAliases`.

`test ha_repl` writes `conf/ha_repl_ci.conf` itself, because the master and slave hostnames are
only known at run time. It passes the nightly regression's exclude list —
`sql/config/daily_regression_test_exclude_list_ha_repl.conf`, 202 cases — so this image and the
nightly run agree on which cases are known to fail. `test ha_shell` writes
`conf/ha_shell_ci.conf` the same way and passes `HA/shell/config/daily_regression_test_excluded_list_linux.conf`,
which is empty upstream.

**The node account's environment lives in `/etc/environment`.** CTP opens a node session with a
non-login shell that inherits none of the image's `ENV`, so `test` writes the variables the
runners need into that file, and those the build's `cubrid.sh` set. `HOME` there is `/home`,
whatever the controller's is, and `/home` is also the `qa` account's home directory in `/etc/passwd` — ten ha_shell cases address the build
as `~/CUBRID`, and an ssh session starts in the account's home directory no matter what `HOME`
says, so the two have to agree. The shell runner and the cases write next to it: `$CUBRID` is
copied to `~/.CUBRID_SHELL_FM`, a failing case is saved under `~/ERROR_BACKUP`.

**The image turns ssh host-key checking off** (`/etc/ssh/ssh_config.d/99-cubridci.conf`). Eleven
ha_shell cases spawn `ssh` themselves and drive it with `expect`, and their patterns expect the
`(yes/no)?` prompt of an older OpenSSH — OpenSSH 8 asks `(yes/no/[fingerprint])?` instead, which
those patterns never match, so the case hangs until its own timeout. CTP already disables the
check for its own connections, and the nodes are containers created per run.

The node account is deliberately not `root`. CTP's cleanup kills every process owned by the node
account except its own ancestors, so a node running as the same user as the controller kills the
controller.

## Known limits

**Give the containers a cgroup without tight limits.** One CUBRID server uses about 219
threads. Two servers under a single systemd slice capped at 8 GiB and 1000 pids run out of
both, and the server that starts second aborts on `pthread_create`. With `nerdctl` or `docker`
on a Kubernetes node, pass `--cgroup-parent=qatest.slice` to leave `/system.slice`; the systemd
cgroup driver wants the name without a leading slash. In Kubernetes, set pod limits with room
to spare.

**Known failures, by category.** These are product or test-data matters, not image matters:

| Category     | Cases                                                                | Why |
| ------------ | -------------------------------------------------------------------- | --- |
| `sql`        | `_35_fig_cake/grant_revoke_redefine`: `cbrd_25486_05`, `cbrd_25596`  | Flaky only in a whole-suite run — every case shares one `basic` database. A partial run passes. |
| `isolation`  | `_01_ReadCommitted/dml_ddl`: `altertable_update_02`, `droptable_update_01`; `_02_RepeatableRead/dml_ddl/altertable_update_02` | Product issue CBRD-26983, already in the nightly regression. |
| `isolation`  | 13 cases whose `.answer` holds only an issue key                     | No expected output exists, so they cannot pass. They also dominate the wall clock: each burns the 300-second case timeout five times over. |
| `sql_by_cci` | 13 cases that have an `.answer_cci`                                  | NUMERIC precision and a `%TYPE` return error. |
| `jdbc`       | `TestAPIS833.test1()`, `TestAPIS833.test3()`, `TestCUBRIDDataSource.test2()` | Known failures. |
| `jdbc`       | `testsuite/simple/StatementsTest.testCancelStatement`                | Never finishes. `Statement.cancel()` does not take effect and the runner has no per-case timeout. Exclude it, or the run hangs forever. |
| `cci`        | `_01_simple`: `_10_stest10`, `_11_stest11`, `_14_stest14`, `_19_stest19`, `_20_stest20`, `_21_stest21`, `_23_stest23`, `_27_stest27`, `_29_stest29` | Only when an earlier case built the shared `ccidb` first. `create_ccidb` caches the database as `databases/ccidbbak`, so whichever case runs first fixes the table options for the rest. These nine set `create_table_reuseoid=no` themselves — CBRD-23708 made `REUSE_OID` the default, and such a class returns no instance OIDs — but `_01_stest1` builds the cache without it. Each passes alone once `ccidbbak` is gone, and the nightly's own `init.sh` caches the same way. |
| `ha_repl`    | 202 cases in the nightly exclude list                                | Excluded automatically. |
| `ha_shell`   | `_40_guava/cbrd_26062`                                               | Its answer file has no room for the connect error the master's `copylogdb` prints while the case keeps the slave stopped, and the case blanks JSON values only, so the message survives the diff. |
| `ha_shell`   | `_22_ha/bug_xdbms2760`                                               | The case waits 200 s and then counts rows, but its writer script ends by dropping the table; on hardware this fast the writer finishes first and the count finds no table. |
| `rqg`        | `_02_issues/bug_bts_16290`                                           | Its `checkdb_catalogs.txt` names catalog classes without an owner qualifier, which `cubrid checkdb -i` has rejected since owner-qualified names arrived. It is the only case that passes `-i`. Only 17 of the 104 cases have been run here, so this list is not exhaustive. |

**Two cases replace the injected build with a release one.** `shell` `cbrd_26350` and
`ha_shell` `cbrd_24700` both call `run_cubrid_install` on an `ftp.cubrid.org` release build and
install it over `$CUBRID`; the `ha_shell` one does the same on the slave. Neither is in an
exclude list. They restore the original on their normal path, but not on every branch, and they
need outbound network — `run_cubrid_install` does not stop when its download fails, and removes
`$CUBRID` anyway. On a coverage run this ends the collection for every case after it, which is
why `test` re-reads the build type before it finishes.

**`sql_by_cci` compares against a different answer file.** Where a case has an `.answer_cci`
next to it, the cci runner uses that instead of `.answer` — the cases whose cci output differs
from the jdbc output were split off that way. When reading a `sql_by_cci` failure, check which
answer file it was compared against first.

**A memory-leak run rewrites `$CUBRID/bin`.** CTP's `run_memory.sh` moves `cub_server` and
`cub_cas` aside as `server.exe` and `cas.exe`, and puts small valgrind shims under their old
names. It puts them back only if it reaches its last step, so a run killed part-way leaves the
injected build replaced by the shims. `test` refuses to start when it finds them; re-inject
CUBRID, or rename the two files back by hand.

**A JUnit XML absence is not an error.** isolation and ha_repl write none, and sql_by_cci writes
none with a `cubrid-testtools` that lacks CUBRID/cubrid-testtools#797.
