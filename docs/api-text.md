# Monospace Lightkey API

<img src="badges/version.svg" alt="version 0.5.0" height="20">

**Read live fixture states over HTTP and stream in OSC format over UDP for capture and replay.**

The agent runs on the Mac that runs Monospace Lightkey. It reads the DMX output of Lightkey over sACN.
It tells you the color, intensity, pan, tilt, and every other state of the fixtures in the open project.
It also records the changes in Lightkey OSC format, so you can replay them later.

The agent has no password. A client **MUST NOT** reach it from an untrusted network.
Use `allow_interfaces` in the settings to choose the networks that can reach it.

Send Lightkey OSC commands to Lightkey on UDP port 21600. A command is `{"a": "/fixture/MH1/overrides/panAngle", "v": [90.0]}`.
The `a` key is the address. The `v` key is the list of arguments: a decimal is a float, a whole number is an integer, and text is a string.
The key `approx` is `true` when the DMX value fell inside a wheel slot, so the command picks the nearest slot.

A color command follows a `dimmer` command. A fixture without a dimmer channel gets `dimmer 1.0`.

The agent can also send every change to other computers as OSC over UDP. See `docs/relay.md`.

License: [GNU GPL v3.0](https://spdx.org/licenses/GPL-3.0-only.html)

> [!TIP]
> The full reference page has filters, tables, and the dark theme: [`index.html`](index.html).

## Contents

- [Authenticated Connection](#authenticated-connection)
- [Operation Fixtures](#operation-fixtures) (6)
- [Operation Takes](#operation-takes) (6)
- [Operation Status](#operation-status) (3)
- [Errors](#errors)

## Authenticated Connection

### Base URL

Add the path of each operation to this address.

```text
http://127.0.0.1:8770
```

The address is `http://{host}:{port}`. Change these values to match your setup.

| Name | Default | Description |
|---|---|---|
| `host` | `127.0.0.1` | The address of the Lightkey Mac. Use 127.0.0.1 on that Mac. |
| `port` | `8770` | The `port` setting of the agent. |

### Authentication

This API has no authentication. Send each request without credentials.

### Limits

- The fixtures show the result of cues, overrides, and effects. The agent cannot say which one caused a change.
- A replay holds the fixtures that it controls. Send `/fixture/<name>/overrides/clear` to give them back to the cues.
- Wheel and gobo positions replay to the right slot, not to the exact DMX value. Pan speed and tilt speed have no OSC command.
- Over OSC, Lightkey sees a multi-beam fixture as one fixture. It gets the average color.
- Over Wi-Fi, the sACN timing is not reliable. Use a wired network.

## Operation Fixtures

Read the fixtures of the open Lightkey project and their live state.

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/fixtures</code> &nbsp;Returns every fixture of the open project.</summary>

Returns the name, profile, universe, address, and properties of each fixture.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `409` | The agent has no fixture map yet. Run `lightkey_api.py export-fixtures` or `POST /fixtures/refresh`. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `project` | string | The file name of the open Lightkey project. |
| `count` | integer | The number of fixtures. |
| `fixtures` | array of object | The fixtures. |
| `fixtures[].name` | string | The name of the fixture in Lightkey. |
| `fixtures[].profile` | string | The name of the fixture profile. |
| `fixtures[].personality` | string | The name of the mode of the profile. |
| `fixtures[].universe` | integer | The DMX universe of the fixture. |
| `fixtures[].address` | integer | The first DMX channel of the fixture. The first channel is 1. |
| `fixtures[].channels` | integer | The number of DMX channels that the fixture uses. |
| `fixtures[].properties` | array of string | The properties that the profile has. Only these properties show in the state. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/fixtures/state</code> &nbsp;Returns the state of every fixture now.</summary>

Returns the decoded properties of every fixture. A fixture lists only the properties that its profile has.
Values are 0 to 1. The `panAngle` and `tiltAngle` values are degrees, with the same zero as Lightkey OSC.
The `lit` value is `true` when the fixture makes light now.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `409` | The agent has no fixture map yet. Run `lightkey_api.py export-fixtures` or `POST /fixtures/refresh`. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `fixtures` | map of string to object | The state of each fixture, by fixture name. Each value is an object of properties. |
| `seq` | integer | The number of the last change. Use it as `since` in the change log. |
| `server_time` | integer | The clock of the Lightkey Mac, in milliseconds since the Unix epoch. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures/state'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/fixtures/osc</code> &nbsp;Returns Lightkey OSC commands that give the current state.</summary>

Returns the OSC commands that make Lightkey show the same state as the fixtures show now.

**Parameters**

| Name | In | Type | Description |
|---|---|---|---|
| `fixture` | query | string | The name of a fixture. Repeat the parameter to select more fixtures. Without it, the response has every fixture. |

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `409` | The agent has no fixture map yet. Run `lightkey_api.py export-fixtures` or `POST /fixtures/refresh`. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `commands` | array of OscCommand | The OSC commands. |
| `commands[].a` | string | The OSC address, for example `/fixture/MH1/overrides/panAngle`. |
| `commands[].v` | array of any | The arguments. A decimal is a float, a whole number is an integer, and text is a string. |
| `commands[].approx` | boolean | The value is `true` when the DMX value fell inside a wheel slot. The command picks the nearest slot. |
| `notes` | map of string to array of string | The messages about fixtures that the agent cannot convert fully, by fixture name. |
| `server_time` | integer | The clock of the Lightkey Mac, in milliseconds since the Unix epoch. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures/osc'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/fixtures/log</code> &nbsp;Returns the changes after a number.</summary>

Returns the fixture changes with a `seq` above the `since` value. Each change has the Lightkey OSC commands for it.

**Parameters**

| Name | In | Type | Description |
|---|---|---|---|
| `since` | query | integer | A change number. The response has only the changes with a higher number. Default: `0`. |

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `400` | The request has a wrong value. `application/json` · Error (see [Errors](#errors)) |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `409` | The agent has no fixture map yet. Run `lightkey_api.py export-fixtures` or `POST /fixtures/refresh`. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `events` | array of object | The changes, oldest first. |
| `events[].seq` | integer | The number of the change. |
| `events[].t` | integer | The time of the change, in milliseconds since the Unix epoch. |
| `events[].universe` | integer | The DMX universe that changed. |
| `events[].changes` | map of string to object | The new values, by fixture name. Each value is an object of properties. |
| `events[].osc` | array of OscCommand | The OSC commands for the change. |
| `events[].osc[].a` | string | The OSC address, for example `/fixture/MH1/overrides/panAngle`. |
| `events[].osc[].v` | array of any | The arguments. A decimal is a float, a whole number is an integer, and text is a string. |
| `events[].osc[].approx` | boolean | The value is `true` when the DMX value fell inside a wheel slot. The command picks the nearest slot. |
| `seq` | integer | The number of the last change. |
| `server_time` | integer | The clock of the Lightkey Mac, in milliseconds since the Unix epoch. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/fixtures/log'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/levels</code> &nbsp;Returns the raw DMX levels.</summary>

Returns the DMX levels of each universe, as a list of numbers from 0 to 255.

**Parameters**

| Name | In | Type | Description |
|---|---|---|---|
| `u` | query | integer | A universe number. Repeat the parameter to select more universes. Without it, the response has every universe. |

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `levels` | map of string to array of integer | The levels of each universe, by universe number. |
| `server_time` | integer | The clock of the Lightkey Mac, in milliseconds since the Unix epoch. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/levels'
```

</details>

<details>
<summary><img src="badges/post.svg" alt="POST" height="22" align="absmiddle"> <code>/fixtures/refresh</code> &nbsp;Reads the open project again now.</summary>

The agent re-reads the open Lightkey project by itself every `project_check_s` seconds. Use this request to read it now,
for example after you add a fixture. The agent replaces the fixture map only when the fixtures differ.
One read runs at a time. Send an empty body.

**Responses**

| Code | Description |
|---|---|
| `200` | The agent read the project. |
| `403` | The agent cannot read the folder, or the request came in on an interface that the settings do not allow. `application/json` · object |
| `409` | The agent cannot read the project now. The earlier map stays in use. `application/json` · object |
| `422` | The agent cannot read the file. The earlier map stays in use. `application/json` · object |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `ok` | boolean | The value is always `true`. |
| `project` | string | The file name of the open project. |
| `count` | integer | The number of fixtures. |
| `map` | integer | The number of the fixture map. It is the modification time of `fixtures.json`, in seconds. |
| `changed` | boolean | The value is `false` when the fixtures are the same as in the current map. The map and its number stay as they are. |

```json
{
  "ok": true,
  "project": "Show.lightkeyproj",
  "count": 66,
  "map": 1794027080,
  "changed": true
}
```

**Example request**

```bash
curl -X POST 'http://127.0.0.1:8770/fixtures/refresh'
```

</details>

## Operation Takes

Record changes in OSC format, then read or delete the saved takes.

<details>
<summary><img src="badges/post.svg" alt="POST" height="22" align="absmiddle"> <code>/record/start</code> &nbsp;Starts a take.</summary>

Starts to record the changes of the fixtures in Lightkey OSC format. One take records at a time.
The agent saves the take when you stop it. All keys of the body are optional.

**Request Body**

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `name` | string | The name of the take. It is also the file name. |
| `fixtures` | array of string | The names of the fixtures to record. Without it, the take can hold every fixture. |
| `scope` | string | The value `changed` starts only the fixtures that change during the take. The value `all` starts every fixture. Possible values: `changed`, `all`. Default: `"changed"`. |

```json
{
  "name": "Song 1",
  "fixtures": [
    "MH1"
  ],
  "scope": "changed"
}
```

**Responses**

| Code | Description |
|---|---|
| `200` | The take started. |
| `400` | The request has a wrong value. `application/json` · Error (see [Errors](#errors)) |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `409` | A take records now, or the agent has no fixture map. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `name` | string | The name of the take. |
| `started_ms` | integer | The start time, in milliseconds since the Unix epoch. |
| `scope` | string | The value is `changed` or `all`. |

```json
{
  "name": "Song 1",
  "started_ms": 1794027080123,
  "scope": "changed"
}
```

**Example request**

```bash
curl -X POST 'http://127.0.0.1:8770/record/start' \
  -H 'Content-Type: application/json' \
  -d '{"name": "Song 1", "fixtures": ["MH1"], "scope": "changed"}'
```

</details>

<details>
<summary><img src="badges/post.svg" alt="POST" height="22" align="absmiddle"> <code>/record/stop</code> &nbsp;Stops the take and saves it.</summary>

Stops the take that records now and saves it as a file in the `takes` folder. Send an empty body.

**Responses**

| Code | Description |
|---|---|
| `200` | The agent saved the take. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `409` | No take records now. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `name` | string | The name of the take. |
| `path` | string | The path of the saved file on the Lightkey Mac. |
| `duration` | number | The length of the take, in seconds. |
| `events` | integer | The number of timed events. |
| `commands` | integer | The number of OSC commands in the take. |
| `truncated` | boolean | The value is `true` when the take reached the event limit and lost later events. |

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

**Example request**

```bash
curl -X POST 'http://127.0.0.1:8770/record/stop'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/record</code> &nbsp;Returns the recording status.</summary>

Tells you whether a take records now.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `recording` | boolean | The value is `true` when a take records now. |
| `name` | string | The name of the take. It is present only while a take records. |
| `seconds` | number | The time since the take started. It is present only while a take records. |
| `events` | integer | The number of events so far. It is present only while a take records. |
| `fixtures` | array of string | The fixtures that the take records. It is present only while a take records. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/record'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/takes</code> &nbsp;Returns the saved takes.</summary>

Returns one entry for each saved take.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `takes` | array of object | The saved takes. |
| `takes[].name` | string | The name of the take. |
| `takes[].created` | string | The time that the agent saved the take. |
| `takes[].duration` | number | The length of the take, in seconds. |
| `takes[].events` | integer | The number of timed events. |
| `takes[].fixtures` | array of string | The fixtures that the take records. An empty list means that it records every fixture. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/takes'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/takes/{name}</code> &nbsp;Returns one take.</summary>

Returns the starting OSC state of the take and its timed OSC commands.

To replay a take, send the `initial` commands at once. Then send each `events` entry `lead` seconds before its `at` time.
OSC takes about `lead` seconds to reach the lights. When the take ends, send `/fixture/<name>/overrides/clear` for each fixture.
Send it twice. A single wildcard clear can leave fixtures held.

**Parameters**

| Name | In | Type | Description |
|---|---|---|---|
| `name` **\*** | path | string | The name of the take. Encode a space as `%20`. |

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `404` | No take has this name. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `format` | integer | The version of the take file format. It is `1`. |
| `name` | string | The name of the take. |
| `created` | string | The time that the agent saved the take. |
| `project` | string | The Lightkey project that Lightkey had open. |
| `duration` | number | The length of the take, in seconds. |
| `scope` | string | The value is `changed` or `all`. |
| `fixtures` | array of string | The fixtures that the take records. An empty list means every fixture. |
| `initial` | array of OscCommand | The OSC commands that set the starting state. Send them at once. |
| `initial[].a` | string | The OSC address, for example `/fixture/MH1/overrides/panAngle`. |
| `initial[].v` | array of any | The arguments. A decimal is a float, a whole number is an integer, and text is a string. |
| `initial[].approx` | boolean | The value is `true` when the DMX value fell inside a wheel slot. The command picks the nearest slot. |
| `events` | array of object | The timed changes. |
| `events[].at` | number | The time from the start of the take, in seconds. |
| `events[].osc` | array of OscCommand | The OSC commands to send. |
| `events[].osc[].a` | string | The OSC address, for example `/fixture/MH1/overrides/panAngle`. |
| `events[].osc[].v` | array of any | The arguments. A decimal is a float, a whole number is an integer, and text is a string. |
| `events[].osc[].approx` | boolean | The value is `true` when the DMX value fell inside a wheel slot. The command picks the nearest slot. |
| `lead` | number | The seconds that OSC takes to reach the lights. Send each command this long before its `at` time. |
| `truncated` | boolean | The value is `true` when the take reached the event limit and lost later events. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/takes/{name}'
```

</details>

<details>
<summary><img src="badges/delete.svg" alt="DELETE" height="22" align="absmiddle"> <code>/takes/{name}</code> &nbsp;Deletes one take.</summary>

Deletes the file of the take.

**Parameters**

| Name | In | Type | Description |
|---|---|---|---|
| `name` **\*** | path | string | The name of the take. Encode a space as `%20`. |

**Responses**

| Code | Description |
|---|---|
| `200` | The agent deleted the take. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |
| `404` | No take has this name. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `deleted` | boolean | The value is always `true`. |

```json
{
  "deleted": true
}
```

**Example request**

```bash
curl -X DELETE 'http://127.0.0.1:8770/takes/{name}'
```

</details>

## Operation Status

Read the health of the agent and of the live stream.

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/health</code> &nbsp;Returns the health of the agent.</summary>

Tells you whether the agent runs, whether Lightkey sends DMX, and whether the fixture map matches the open project.
A helper older than 0.5.0 has no `version`.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `ok` | boolean | The value is `true` when the agent runs. |
| `lightkey` | boolean | The value is `true` when the agent gets DMX from Lightkey. |
| `error` | string or null | The last error, or `null`. |
| `dmx_age_ms` | integer or null | The age of the last DMX frame, in milliseconds. It is `null` before the first frame. |
| `reads` | integer | The number of cue reads. It is present only when the `cues` setting is on. |
| `version` | string | The version of the agent. |
| `fixture_map` | object or null | The fixture map. It is `null` until a map exists. |
| `fixture_map.project` | string | The file name of the project. |
| `fixture_map.count` | integer | The number of fixtures. |
| `fixture_map.read_at` | integer | When the project was last read, in milliseconds since the Unix epoch. |
| `fixture_map.map` | integer | The number of the map. The relay hello sends it as its last value. It is the modification time of `fixtures.json`, in seconds. |
| `watch` | object | The check of the open project. |
| `watch.enabled` | boolean | The value is `true` when the agent checks the open project. |
| `watch.interval_s` | integer | The seconds between checks. It is the `project_check_s` setting. |
| `watch.last_check_at` | integer | The time of the last check, in milliseconds since the Unix epoch. |
| `watch.open_project` | string | The file name of the project that Lightkey has open. |
| `watch.state` | string | The result of the latest check. In every state except `ok` and `changed`, the earlier map stays in use. - `ok`: the map matches the open project. - `changed`: the latest check replaced the map. - `lightkey_closed`: Lightkey is closed. - `no_project`: Lightkey has no saved project open. - `permission_denied`: macOS blocks a folder. The `folder` and `detail` values say what to allow. - `unreadable`: the agent cannot read the file or cannot save the map. Possible values: `ok`, `changed`, `lightkey_closed`, `no_project`, `permission_denied`, `unreadable`. |
| `watch.folder` | string or null | The folder that macOS blocks. It is `null` when macOS blocks none. |
| `watch.detail` | string or null | The text that says what to allow, or `null`. |
| `watch.folders` | map of string to string | The answer of macOS about the folders `~/Documents` and `~/Downloads`. Each value is `allowed`, `denied`, or `unknown`. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/health'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/time</code> &nbsp;Returns the clock of the Lightkey Mac.</summary>

Use this request to measure the clock offset between your computer and the Lightkey Mac.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `t` | integer | The time, in milliseconds since the Unix epoch. |

```json
{
  "t": 1794027080123
}
```

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/time'
```

</details>

<details>
<summary><img src="badges/get.svg" alt="GET" height="22" align="absmiddle"> <code>/relay</code> &nbsp;Returns the status of the live stream.</summary>

Tells you about the UDP stream of changes. `docs/relay.md` describes the stream.

**Responses**

| Code | Description |
|---|---|
| `200` | The request succeeded. |
| `403` | The request came in on an interface that the `allow_interfaces` setting does not allow. `application/json` · Error (see [Errors](#errors)) |

**Response Body** (`200`)

`application/json` · object

| Field Name | Type | Description |
|---|---|---|
| `enabled` | boolean | The value is `true` when the stream is on. |
| `port` | integer | The UDP port of the stream. It is the `relay_port` setting. |
| `stream` | integer | The number of this stream. It changes when the agent starts again. |
| `subscribers` | array of object | The computers that get the stream. |
| `subscribers[].address` | string | The address and port of the receiver. |
| `subscribers[].static` | boolean | The value is `true` when the settings name the receiver. |
| `subscribers[].packets` | integer | The packets sent to this receiver. |
| `subscribers[].idle_s` | number or null | The seconds since the receiver last sent a message. |
| `packets_sent` | integer | The packets sent to all receivers. |
| `dropped` | integer | The packets that the agent dropped. |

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

**Example request**

```bash
curl -X GET 'http://127.0.0.1:8770/relay'
```

</details>

## Errors

A request that fails gets a status code of 400 or higher. The response body has these fields.

| Field Name | Type | Description |
|---|---|---|
| `error` | string | A message for a person. |

```json
{
  "error": "string"
}
```
