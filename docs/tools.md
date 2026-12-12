## Install

```sh
curl -fsSL https://github.com/huntrw6/lightkey-api/releases/latest/download/install.sh | sh
```

- **What it does:** it downloads the latest release, starts the agent at login, reads your fixtures, and checks the agent. Run it again to upgrade. Your settings stay.
- **Needs:** the sACN output on in the DMX Output settings of Lightkey, and Python 3 (`xcode-select --install` gives you Python 3). The agent is one 68 KB file and uses about 22 MB of memory.
- **Offline:** put `install.sh`, `lightkey_api.py`, `SHA256SUMS` (and `lightkey_cues.py` for `--cues`) in one folder, and run `sh install.sh` there. The installer checks every file against `SHA256SUMS` and downloads nothing. Without `SHA256SUMS` (a git clone), it copies the files as they are.
- **Allow the folders:** macOS asks once for each of Documents and Downloads. Click **Allow**. The agent uses the access only to find and read your Lightkey project. The installer starts the agent through a small signed app, **Lightkey API**, which it builds on your Mac.
- **If you clicked `Don't Allow`:** run the installer again, or switch on Lightkey API in System Settings > Privacy & Security > Files and Folders. `GET /health` shows the answer in `watch.folders`.

## Use it from another computer

The agent answers on the Lightkey Mac only, until you allow a network interface. Use Ethernet if you can. Pick one command:

```sh
# name the interface
curl -fsSL https://github.com/huntrw6/lightkey-api/releases/latest/download/install.sh \
  | sh -s -- --allow en0

# pick the interface that reaches the other computer (give its address)
curl -fsSL https://github.com/huntrw6/lightkey-api/releases/latest/download/install.sh \
  | sh -s -- --allow-for 10.30.0.5

# the other computer reaches this Mac on a different network (give this Mac's own address)
curl -fsSL https://github.com/huntrw6/lightkey-api/releases/latest/download/install.sh \
  | sh -s -- --allow-address 10.30.0.211
```

- `--allow-address` allows the interface that has that address. The installer then ignores `--allow-for`. You can use `--allow` and `--allow-for` together.
- The setup command of StagePilot passes both `--allow-for` and `--allow-address` when its Lighting address is a local IP.

Then poll the API from the other computer. Use the address of the Lightkey Mac:

```sh
curl http://10.30.0.211:8770/fixtures/state     # current fixture states
curl http://10.30.0.211:8770/fixtures/osc       # current fixture states in Lightkey OSC format
```

## Record during songs

```sh
curl -X POST http://10.30.0.211:8770/record/start -d '{"name": "Song 1"}'
curl -X POST http://10.30.0.211:8770/record/stop
curl http://10.30.0.211:8770/takes/Song%201
```

A take holds Lightkey OSC commands with times. To replay a take, send the commands to Lightkey on UDP port 21600. Operation Takes above has the details.

## Stream changes live

Other computers can subscribe to the UDP stream of every fixture change, with the DMX output and its timecode. [docs/relay.md](docs/relay.md) describes it. `examples/relay_client.py` is a receiver.

## When the fixtures change

Since 0.5.0 the agent keeps the fixture map current by itself. Every `project_check_s` seconds (default 180) it looks at the project that Lightkey has open. When that file changed, it reads the project again and replaces the map. A new project or a saved patch change counts as a change. A save with the same fixtures leaves the map and the map number of the live stream alone. If Lightkey is closed, has no saved project, or the file is unreadable, the agent keeps the earlier map and says why in `GET /health` (`watch.state`).

To read the project now, send `POST /fixtures/refresh`. The same read from the command line also takes a project path:

```sh
curl -X POST http://127.0.0.1:8770/fixtures/refresh
python3 ~/Library/Application\ Support/LightkeyAPI/lightkey_api.py export-fixtures
```

## Settings

The file is `~/Library/Application Support/LightkeyAPI/config.json`. All keys are optional.

| key | default | meaning |
|---|---|---|
| `allow_interfaces` | `[]` | interfaces whose address can use the API, for example `["en0"]` |
| `port` | `8770` | HTTP port |
| `relay_port` | `21700` | UDP port of the live stream |
| `sacn_universes` | `[1,2,3,4]` | universes to read |
| `project_check_s` | `180` | seconds between checks of the open project. Never below 30 |
| `cues` | `false` | read active cue names (needs `lightkey_cues.py`, see below) |

The API has no password. Allow only a trusted network.

## Optional: active cue names

Lightkey gives cue names only through its Shortcuts action. A second file, `lightkey_cues.py`, does this. It is off until you install it. It needs a logged-in desktop and one click:

```sh
curl -fsSL https://github.com/huntrw6/lightkey-api/releases/latest/download/install.sh | sh -s -- --cues
python3 ~/Library/Application\ Support/LightkeyAPI/lightkey_api.py install-shortcut
```

1. Click **Add Shortcut**.
2. Restart the agent, and run `lightkey_api.py check`.
3. Click **Allow** when macOS asks. If no prompt appears, quit Shortcuts and run `check` from Terminal.

This adds `GET /state`, `GET /log?since=N`, and `GET /events`.

## Uninstall

```sh
curl -fsSL https://github.com/huntrw6/lightkey-api/releases/latest/download/uninstall.sh | sh
```

Add `-s -- --purge` after `sh` to delete the settings.
