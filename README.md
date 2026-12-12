<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="header-svg"><img src="art/header.svg" alt="Monospace Lightkey API 0.5.0" width="92%" height="589" align="top"></a></div>

<div id="authenticated-connection"><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="section-authenticated-connection-svg"><img src="art/section-authenticated-connection.svg" alt="Authenticated Connection" width="92%" height="717" align="top"></a></div>

<div id="tag-fixtures"><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="tag-fixtures-svg"><img src="art/tag-fixtures.svg" alt="Operation Fixtures. Read the fixtures of the open Lightkey project and their live state." width="92%" height="82" align="top"></a></div>

<details id="op-listfixtures">
<summary><a name="op-listfixtures-row-svg"><img src="art/op-listfixtures-row.svg" alt="GET /fixtures. Returns every fixture of the open project." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-listfixtures-body-svg"><img src="art/op-listfixtures-body.svg" alt="Returns the name, profile, universe, address, and properties of each fixture. Responses: 200, 403, 409" width="92%" height="1762" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures'
```

**Response 200**

```json
{
  "project": "Show.lightkeyproj",
  "count": 2,
  "fixtures": [
    {
      "name": "P1",
      "profile": "Generic RGB Par",
      "personality": "3 channel",
      "universe": 1,
      "address": 1,
      "channels": 3,
      "properties": [
        "color",
        "lit"
      ]
    },
    {
      "name": "MH1",
      "profile": "Generic Moving Head",
      "personality": "16 channel",
      "universe": 1,
      "address": 4,
      "channels": 16,
      "properties": [
        "dimmer",
        "gobo",
        "lit",
        "panAngle",
        "tiltAngle",
        "zoom"
      ]
    }
  ]
}
```

</details>

</details>

<details id="op-getfixturestate">
<summary><a name="op-getfixturestate-row-svg"><img src="art/op-getfixturestate-row.svg" alt="GET /fixtures/state. Returns the state of every fixture now." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-getfixturestate-body-svg"><img src="art/op-getfixturestate-body.svg" alt="Returns the decoded properties of every fixture. A fixture lists only the properties that its profile has.
Values are 0 to 1. The panAngle and tiltAngle values are degrees, with the same zero as Lightkey OSC.
The lit value is true when the fixture makes light now.
 Responses: 200, 403, 409" width="92%" height="1238" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures/state'
```

**Response 200**

```json
{
  "fixtures": {
    "P1": {
      "color": [
        1.0,
        0.0,
        0.0
      ],
      "lit": true
    },
    "MH1": {
      "dimmer": 0.8,
      "panAngle": 90.0,
      "tiltAngle": 45.0,
      "gobo": 0.11,
      "zoom": 1.0,
      "lit": true
    }
  },
  "seq": 412,
  "server_time": 1794027080123
}
```

</details>

</details>

<details id="op-getfixtureosc">
<summary><a name="op-getfixtureosc-row-svg"><img src="art/op-getfixtureosc-row.svg" alt="GET /fixtures/osc. Returns Lightkey OSC commands that give the current state." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-getfixtureosc-body-svg"><img src="art/op-getfixtureosc-body.svg" alt="Returns the OSC commands that make Lightkey show the same state as the fixtures show now. Parameters: fixture Responses: 200, 403, 409" width="92%" height="1596" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures/osc'
```

**Response 200**

```json
{
  "commands": [
    {
      "a": "/fixture/MH1/overrides/panAngle",
      "v": [
        90.0
      ]
    },
    {
      "a": "/fixture/MH1/overrides/gobo1",
      "v": [
        5
      ],
      "approx": true
    }
  ],
  "notes": {},
  "server_time": 1794027080123
}
```

</details>

</details>

<details id="op-getfixturelog">
<summary><a name="op-getfixturelog-row-svg"><img src="art/op-getfixturelog-row.svg" alt="GET /fixtures/log. Returns the changes after a number." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-getfixturelog-body-svg"><img src="art/op-getfixturelog-body.svg" alt="Returns the fixture changes with a seq above the since value. Each change has the Lightkey OSC commands for it. Parameters: since Responses: 200, 400, 403, 409" width="92%" height="1985" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures/log'
```

**Response 200**

```json
{
  "events": [
    {
      "seq": 413,
      "t": 1794027081000,
      "universe": 1,
      "changes": {
        "MH1": {
          "panAngle": 91.0
        }
      },
      "osc": [
        {
          "a": "/fixture/MH1/overrides/panAngle",
          "v": [
            91.0
          ]
        }
      ]
    }
  ],
  "seq": 413,
  "server_time": 1794027081500
}
```

</details>

</details>

<details id="op-getlevels">
<summary><a name="op-getlevels-row-svg"><img src="art/op-getlevels-row.svg" alt="GET /levels. Returns the raw DMX levels." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-getlevels-body-svg"><img src="art/op-getlevels-body.svg" alt="Returns the DMX levels of each universe, as a list of numbers from 0 to 255. Parameters: u Responses: 200, 403" width="92%" height="976" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/levels'
```

**Response 200**

```json
{
  "levels": {
    "1": [
      255,
      0,
      0,
      204
    ]
  },
  "server_time": 1794027080123
}
```

</details>

</details>

<details id="op-refreshfixtures">
<summary><a name="op-refreshfixtures-row-svg"><img src="art/op-refreshfixtures-row.svg" alt="POST /fixtures/refresh. Reads the open project again now." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-refreshfixtures-body-svg"><img src="art/op-refreshfixtures-body.svg" alt="The agent re-reads the open Lightkey project by itself every project_check_s seconds. Use this request to read it now,
for example after you add a fixture. The agent replaces the fixture map only when the fixtures differ.
One read runs at a time. Send an empty body.
 Responses: 200, 403, 409, 422" width="92%" height="1153" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X POST 'http://127.0.0.1:8770/fixtures/refresh'
```

**Response 200**

```json
{
  "ok": true,
  "project": "Show.lightkeyproj",
  "count": 66,
  "map": 1794027080,
  "changed": true
}
```

</details>

</details>

<div id="tag-takes"><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="tag-takes-svg"><img src="art/tag-takes.svg" alt="Operation Takes. Record changes in OSC format, then read or delete the saved takes." width="92%" height="82" align="top"></a></div>

<details id="op-startrecording">
<summary><a name="op-startrecording-row-svg"><img src="art/op-startrecording-row.svg" alt="POST /record/start. Starts a take." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-startrecording-body-svg"><img src="art/op-startrecording-body.svg" alt="Starts to record the changes of the fixtures in Lightkey OSC format. One take records at a time.
The agent saves the take when you stop it. All keys of the body are optional.
 Responses: 200, 400, 403, 409" width="92%" height="1465" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X POST 'http://127.0.0.1:8770/record/start' \
  -H 'Content-Type: application/json' \
  -d '{"name": "Song 1", "fixtures": ["MH1"], "scope": "changed"}'
```

**Request body**

```json
{
  "name": "Song 1",
  "fixtures": [
    "MH1"
  ],
  "scope": "changed"
}
```

**Response 200**

```json
{
  "name": "Song 1",
  "started_ms": 1794027080123,
  "scope": "changed"
}
```

</details>

</details>

<details id="op-stoprecording">
<summary><a name="op-stoprecording-row-svg"><img src="art/op-stoprecording-row.svg" alt="POST /record/stop. Stops the take and saves it." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-stoprecording-body-svg"><img src="art/op-stoprecording-body.svg" alt="Stops the take that records now and saves it as a file in the takes folder. Send an empty body. Responses: 200, 403, 409" width="92%" height="1044" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X POST 'http://127.0.0.1:8770/record/stop'
```

**Response 200**

```json
{
  "name": "Song 1",
  "path": "/Users/show/Library/Application Support/LightkeyAPI/takes/Song 1.take.json",
  "duration": 212.4,
  "events": 530,
  "commands": 1204,
  "truncated": false
}
```

</details>

</details>

<details id="op-getrecordingstatus">
<summary><a name="op-getrecordingstatus-row-svg"><img src="art/op-getrecordingstatus-row.svg" alt="GET /record. Returns the recording status." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-getrecordingstatus-body-svg"><img src="art/op-getrecordingstatus-body.svg" alt="Tells you whether a take records now. Responses: 200, 403" width="92%" height="942" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/record'
```

**Response 200**

```json
{
  "recording": true,
  "name": "Song 1",
  "seconds": 12.5,
  "events": 31,
  "fixtures": [
    "MH1"
  ]
}
```

</details>

</details>

<details id="op-listtakes">
<summary><a name="op-listtakes-row-svg"><img src="art/op-listtakes-row.svg" alt="GET /takes. Returns the saved takes." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-listtakes-body-svg"><img src="art/op-listtakes-body.svg" alt="Returns one entry for each saved take. Responses: 200, 403" width="92%" height="1005" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/takes'
```

**Response 200**

```json
{
  "takes": [
    {
      "name": "Song 1",
      "created": "2026-11-12T20:15:01-0800",
      "duration": 212.4,
      "events": 530,
      "fixtures": []
    }
  ]
}
```

</details>

</details>

<details id="op-gettake">
<summary><a name="op-gettake-row-svg"><img src="art/op-gettake-row.svg" alt="GET /takes/{name}. Returns one take." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-gettake-body-svg"><img src="art/op-gettake-body.svg" alt="Returns the starting OSC state of the take and its timed OSC commands.

To replay a take, send the initial commands at once. Then send each events entry lead seconds before its at time.
OSC takes about lead seconds to reach the lights. When the take ends, send /fixture/&lt;name&gt;/overrides/clear for eac" width="92%" height="2651" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/takes/{name}'
```

**Response 200**

```json
{
  "format": 1,
  "name": "Song 1",
  "duration": 212.4,
  "lead": 0.045,
  "initial": [
    {
      "a": "/fixture/P1/overrides/dimmer",
      "v": [
        1.0
      ]
    }
  ],
  "events": [
    {
      "at": 3.25,
      "osc": [
        {
          "a": "/fixture/P1/overrides/color",
          "v": [
            1.0,
            0.0,
            0.0
          ]
        }
      ]
    }
  ]
}
```

</details>

</details>

<details id="op-deletetake">
<summary><a name="op-deletetake-row-svg"><img src="art/op-deletetake-row.svg" alt="DELETE /takes/{name}. Deletes one take." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-deletetake-body-svg"><img src="art/op-deletetake-body.svg" alt="Deletes the file of the take. Parameters: name Responses: 200, 403, 404" width="92%" height="785" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X DELETE 'http://127.0.0.1:8770/takes/{name}'
```

**Response 200**

```json
{
  "deleted": true
}
```

</details>

</details>

<div id="tag-status"><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="tag-status-svg"><img src="art/tag-status.svg" alt="Operation Status. Read the health of the agent and of the live stream." width="92%" height="82" align="top"></a></div>

<details id="op-gethealth">
<summary><a name="op-gethealth-row-svg"><img src="art/op-gethealth-row.svg" alt="GET /health. Returns the health of the agent." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-gethealth-body-svg"><img src="art/op-gethealth-body.svg" alt="Tells you whether the agent runs, whether Lightkey sends DMX, and whether the fixture map matches the open project.
A helper older than 0.5.0 has no version.
 Responses: 200, 403" width="92%" height="2722" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/health'
```

**Response 200**

```json
{
  "ok": true,
  "lightkey": true,
  "error": null,
  "dmx_age_ms": 23,
  "reads": 0,
  "version": "0.5.0",
  "fixture_map": {
    "project": "Show.lightkeyproj",
    "count": 66,
    "read_at": 1794027080123,
    "map": 1794027080
  },
  "watch": {
    "enabled": true,
    "interval_s": 180,
    "last_check_at": 1794027200000,
    "open_project": "Show.lightkeyproj",
    "state": "ok",
    "folder": null,
    "detail": null,
    "folders": {
      "Documents": "allowed",
      "Downloads": "allowed"
    }
  }
}
```

</details>

</details>

<details id="op-gettime">
<summary><a name="op-gettime-row-svg"><img src="art/op-gettime-row.svg" alt="GET /time. Returns the clock of the Lightkey Mac." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-gettime-body-svg"><img src="art/op-gettime-body.svg" alt="Use this request to measure the clock offset between your computer and the Lightkey Mac. Responses: 200, 403" width="92%" height="575" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/time'
```

**Response 200**

```json
{
  "t": 1794027080123
}
```

</details>

</details>

<details id="op-getrelaystatus">
<summary><a name="op-getrelaystatus-row-svg"><img src="art/op-getrelaystatus-row.svg" alt="GET /relay. Returns the status of the live stream." width="92%" height="38" align="middle"></a></summary>

<div><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="op-getrelaystatus-body-svg"><img src="art/op-getrelaystatus-body.svg" alt="Tells you about the UDP stream of changes. docs/relay.md describes the stream. Responses: 200, 403" width="92%" height="1341" align="top"></a></div>

<details>
<summary><a name="btn-copy-svg"><img src="art/btn-copy.svg" alt="Copy as text" width="145" align="middle"></a></summary>

**Request**

```bash
curl -X GET 'http://127.0.0.1:8770/relay'
```

**Response 200**

```json
{
  "enabled": true,
  "port": 21700,
  "stream": 1204411712,
  "subscribers": [
    {
      "address": "10.30.0.5:53211",
      "static": false,
      "packets": 812,
      "idle_s": 1.2
    }
  ],
  "packets_sent": 812,
  "dropped": 0
}
```

</details>

</details>

<div id="errors"><a name="spacer-svg"><img src="art/spacer.svg" alt="" width="17" height="1" align="top"></a><a name="section-errors-svg"><img src="art/section-errors.svg" alt="Errors" width="92%" height="285" align="top"></a></div>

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
