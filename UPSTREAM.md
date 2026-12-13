# Attribution and local changes

This directory adapts SeEx 5.0.0 from https://github.com/kurveno/seex at commit 6925dc797f41088555d7b6e32c6601dbf8aa0b05, downloaded as a source archive. It incorporates the CLI and project scanner from kaouduo/seex-cli commit 8a0a1fba55b5d7ed16a6bd6692b4f79bab013e26. It is not an official upstream release. The upstream license and attribution are in LICENSE. The prior fork's attribution, SeEx by Ref42 (https://github.com/ref42/seex), and its previous license are preserved in LICENSE.Ref42.

The existing CLI commands and scanner are included. The GUI target is not configured in this CLI-focused port. Existing dependencies from the earlier CLI are retained with earcutr 0.5.0 added. Direct STEP export preserves original models instead of applying logo-removal by default. Compile with `cargo build --offline --bin seex-cli`; execute `target/debug/seex-cli.exe --help`. KiCad exports belong in a separate staging folder, with distinct output folder per library until merge/append behavior is explicitly implemented and tested.

The upstream archive hash is recorded in upstream-archive.sha256. Exports of C724143 and C724151 were exercised; footprint geometry, pin numbers, model placement and source licensing still require independent checks.
