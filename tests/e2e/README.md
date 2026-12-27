# Isolated Endstone/BDS E2E drivers

These helpers exercise Exchange through a real Bedrock client and Endstone's
player/event paths. They are test-only components and must never remain installed
on a production server.

## Components

- `umoney_bds_e2e.js` connects with `bedrock-protocol`, keeps a deterministic
  offline identity per test username, records forms and command output, and can
  submit scripted form responses.
- `endstone_driver/` builds a temporary Python plugin whose `exchangee2e`
  command dispatches a small allowlist of Exchange commands as an online player.
  Its `umoneye2e` command uses UMoney's public API for isolated balance setup,
  and `umoneyfaulte2e arm` kills the process immediately after the next durable
  UMoney mutation to verify Exchange's pre-call balance recovery.
- `endstone_event_driver.cpp` builds a temporary C++ plugin whose
  `exchangeevente2e` command raises a real left/right `PlayerInteractEvent` for
  a selected block and can supply synthetic `exchanger` or `price` sticks. Its
  `break` and `place` actions raise real block events and apply the corresponding
  air/stone world change only when the event pipeline accepts the action.

The drivers assume an isolated offline-mode server, a disposable database, and a
dedicated `screen` session. Back up the test server before fault injection.

## Build

```sh
python3 -m pip wheel --no-deps ./tests/e2e/endstone_driver --wheel-dir build/e2e-dist
cmake -S . -B build-e2e -G Ninja -DCMAKE_CXX_COMPILER=clang++-20 \
  -DPython_EXECUTABLE="$(command -v python3)" -DEXCHANGE_BUILD_TESTS=ON -DEXCHANGE_BUILD_E2E_DRIVER=ON
cmake --build build-e2e --parallel
```

Install the resulting driver wheel and `endstone_exchange_event_e2e.so` only in
the disposable server. The normal release build leaves
`EXCHANGE_BUILD_E2E_DRIVER=OFF`.

## Bedrock client

Use Node.js 24 with the pinned test helper in `bedrock-protocol`. The client
uses offline NetherNet HTTP signalling on the server port. Only connect it
to an isolated test server you control. BDS 1.26.71 uses protocol 2259, which
`minecraft-data` calls `1.26.70`. Set `E2E_VERSION` to override this default.

```sh
client_dir=$(mktemp -d)
npm install --prefix "$client_dir" bedrock-protocol@3.62.0 minecraft-data@3.120.0
NODE_PATH="$client_dir/node_modules" \
E2E_HOST=127.0.0.1 \
E2E_PORT=19141 \
E2E_USERNAME=UMoneySmoke \
E2E_SCREEN_SESSION=exchange-test-19141 \
node tests/e2e/umoney_bds_e2e.js
```

Override `E2E_COMMANDS` with newline-separated `/exchange` commands and
`/exchangeevente2e <right|left|exchanger|price|break|place> <x> <y> <z>` commands, and set
`E2E_FORM_RESPONSES` with newline-separated JSON form responses. The default
`console_driver` mode routes commands through the temporary test plugins.
Set `E2E_DISPATCH_MODE=direct` to send player commands such as `/exchange status`
without the test plugins or a screen session.

For a player near an active market, set `E2E_EXPECT_HOLOGRAM=1` to require a
decoded label with text, scale 0.01, zero width and height, and an always-visible
name tag. The client logs the first match and reports the count as `hologramPackets`.

For a Bedrock version that the installed `bedrock-protocol` release can join but
cannot fully decode, `E2E_IGNORE_PARTIAL_READ_ERRORS=1` ignores only
`PartialReadError` decoder events. The first one is logged and the total appears
as `ignoredProtocolErrors` in `SUMMARY`; command, form, kick and all other errors
still fail the run. Use this opt-in only after confirming the ignored packets are
unrelated to the behavior under test.

Form response JSON must match the Bedrock form kind: an action-form button is a
numeric index, a message-form button is `true`/`false`, and a custom form is a
JSON array. Omit a response to leave a form unanswered; do not send `null` as a
synthetic close.

After testing, stop the server, remove both temporary E2E plugins, rebuild with
`EXCHANGE_BUILD_E2E_DRIVER=OFF`, and perform a clean production-like restart.
