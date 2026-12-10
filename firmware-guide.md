# Firmware guide – setting up a device with the Olli SDK

Web version: [English](https://olli-ai.github.io/olli-device-firmware-guide/) · [Tiếng Việt](https://olli-ai.github.io/olli-device-firmware-guide/vi.html) · [简体中文](https://olli-ai.github.io/olli-device-firmware-guide/zh-CN.html)

What the device firmware must do so that a mobile app using the Olli Device Setup SDK can set it up: two methods, 4 steps each, with every message, format, timing and error code the app expects.

SDK v1.2.0 [BuddyOS · Device onboarding](https://www.staging.platform.buddyos.ai/docs/device-onboarding)

## Overview

The app (with the Olli Device Setup SDK) and the device follow the same 4 steps with both methods:

1. **Find the device** by its name `<PREFIX>-<serial_number>`.
2. **Connect** to it.
3. **Get the Wifi networks** the device can see, so the user picks one (over BLE, the device first checks that the app is allowed: authentication).
4. **Send the setup data** (Wifi + BuddyOS server values): the device joins the Wifi, registers with the BuddyOS server and reports the result.

**Method 1, Bluetooth Low Energy (BLE), is the preferred one.** Method 2, the device Wifi access point (AP mode), is the alternative for devices or phones without BLE. A device can support both; the app chooses.

> How the device registers with the BuddyOS server (step 4) is described in the BuddyOS documentation: [Device onboarding](https://www.staging.platform.buddyos.ai/docs/device-onboarding). This guide covers the exchange between the app and the device.

## Values you receive

The firmware needs these values. They are the same for all devices of an organization:

| Value | Example | Used for | Given by |
|---|---|---|---|
| PREFIX (organization code) | `ACME` | Device name, BLE and AP | BuddyOS (your organization) |
| authPass | `<auth pass>` | BLE authentication (step 3a) | BuddyOS |
| serviceUuid | `xxxxxxxx-xxxx-…-…e0` | BLE GATT service | BuddyOS |
| authUuid | `…e2` | BLE characteristic AUTH | BuddyOS |
| scanWifiUuid | `…e1` | BLE characteristic SCAN_WIFI | BuddyOS |
| connectWifiUuid | `…e3` | BLE characteristic CONNECT_WIFI | BuddyOS |
| AES_KEY | 32 ASCII characters | BLE authentication (AES-256 key) | BuddyOS (`aes_key`) |
| AES_IV | 16 bytes, written as 32 hex digits | BLE authentication (AES IV) | BuddyOS (`aes_iv`) |
| AP password | `password` | Wifi AP (method 2), default | Fixed default |

> **Important:** The app gets PREFIX, authPass, the 4 UUIDs, AES_KEY and AES_IV from BuddyOS for the organization (`GET /api/organizations/{code}/device-setup`: `aes_key`, `aes_iv`) and passes them to the SDK (`OlliBleConfig`, `aesKey` / `aesIv` since SDK 1.2.0). They must be exactly the same in the firmware. In the firmware, AES_IV is the 16 bytes (decode the 32 hex digits once), AES_KEY the 32 ASCII characters as bytes. Never publish authPass, AES_KEY or AES_IV (not in a public repository, not in logs).

## Device name

With both methods the device is found by its name: `<PREFIX>-<serial_number>`, for example `ACME-esp32s3-a1b2c3d4e5f6`.

- `PREFIX` = the organization code, exactly (same case), then one `-`. The app lists only devices whose name starts with `PREFIX-`.
- `serial_number` = the unique serial of the device (letters, digits, `-`, `_`). The full name is also the `serial_number` the app sends back in step 4.
- Keep it short: the BLE name must fit in the advertising data (see step 1), the AP SSID is at most 32 bytes.

## Method 1 · Bluetooth (BLE)

**Sequence (method 1)**

```
App (SDK)                                   Device (firmware)
  | 1. scan: name = "<PREFIX>-<serial>"           | advertising
  | 2. connect GATT, request MTU 517 ------------>|
  | 3a. enable notify on AUTH (CCCD) ------------>|
  |     write AES("<rand>-<authPass>") ---------->| decrypt, check authPass
  |<------------------------- notify AUTH (any) --| value AUTH = AES("<rand+1>-<authPass>")
  |     read AUTH ------------------------------->|
  |<--------------- AES("<rand+1>-<authPass>") ---|
  | 3b. enable notify on SCAN_WIFI -------------->|
  |     write {"params":{"scan_wifi":1}} -------->| scan Wifi
  |<------- notify {"status":"ok","results":[..]} | (several notifications)
  | 4.  enable notify on CONNECT_WIFI ----------->|
  |     write {"params":{ ...setup... }} -------->| join Wifi
  |<------------------ notify {"status":"connected"}
  |                                               | register with BuddyOS
  |<------------- notify {"id":123,"device_id":".."}
  | disconnect                                    | stop advertising
```

### Step 1 · Advertise

- Advertise as a **connectable** BLE peripheral while the device is in setup mode (first boot, or after a reset by the user).
- Put the full name `<PREFIX>-<serial_number>` as **Complete Local Name** (AD type 0x09) in the advertising data or in the scan response. The app reads the name from the advertising data (it does not connect to read it). If the name does not fit in the 31-byte advertising packet, put it in the scan response.
- Recommended: also advertise the service UUID (`serviceUuid`) in the scan response, and use an advertising interval of 100 ms or less so the device is found in the 5 s scan of the app.

### Step 2 · Connect (GATT)

Expose one GATT **service** `serviceUuid` with 3 characteristics:

| Characteristic | UUID | Properties | Use |
|---|---|---|---|
| AUTH | `authUuid` | Read, Write, Notify (+ CCCD 0x2902) | Step 3a: authentication |
| SCAN_WIFI | `scanWifiUuid` | Write, Notify (+ CCCD 0x2902) | Step 3b: Wifi list |
| CONNECT_WIFI | `connectWifiUuid` | Write, Notify (+ CCCD 0x2902) | Step 4: setup |

- **Write**: the app uses Write Request (with response) when the characteristic has the Write property, otherwise Write Without Response. Support Write Request.
- **Notify**: before each step the app enables notifications by writing the CCCD (0x2902). Notifications are used, not indications.
- **MTU**: right after connecting, the app requests an MTU of 517. Accept the largest MTU you can. A notification carries at most `MTU − 3` bytes: split longer answers (see step 3b).
- **Packets from the app**: the app splits what it writes into packets of at most `packageLength` bytes (200 by default), with no header. Concatenate them (see the JSON re-assembly below).
- Accept one connection at a time. On every new connection reset the authentication state and all receive buffers.
- The app connects by name, with a 10 s timeout. If the link drops, the app has to start again from step 2.

```
// Re-assembles one JSON object written in several packets (SCAN_WIFI, CONNECT_WIFI).
// Counts braces outside strings, like the app does for the device answers.
typedef struct { char buf[4096]; size_t len; int depth; bool in_str, esc, started; } json_rx;

/* returns true when buf holds one complete object */
bool json_rx_feed(json_rx *r, const uint8_t *data, size_t len) {
    for (size_t i = 0; i < len; i++) {
        char c = (char)data[i];
        if (!r->started) { if (c != '{') continue; r->started = true; }
        if (c == 0) continue;                                  // ignore NUL padding
        if (r->len + 1 >= sizeof r->buf) { memset(r, 0, sizeof *r); return false; }
        r->buf[r->len++] = c;
        if (r->in_str) { if (r->esc) r->esc = false; else if (c == '\\') r->esc = true; else if (c == '"') r->in_str = false; continue; }
        if (c == '"') r->in_str = true;
        else if (c == '{') r->depth++;
        else if (c == '}' && --r->depth == 0) { r->buf[r->len] = 0; return true; }
    }
    return false;
}
```

### Step 3a · Authenticate

Before giving the Wifi list, the device checks that the app knows the shared secrets (`authPass`, `AES_KEY`, `AES_IV`).

**Cryptography**: AES-256-CBC with PKCS#7 padding. Key = the 32 ASCII characters of `AES_KEY` (as bytes), IV = the 16 bytes of `AES_IV`, the same for every message. Data is raw binary (no Base64, no hex).

1. The app enables notifications on **AUTH**.
2. The app picks a random number `random` between 1000 and 9999 and **writes** to AUTH: `AES("<random>-<authPass>")` (UTF-8 text, for example `4821-my-auth-pass`). With the default `packageLength` it is one packet; accept it in several packets too (concatenate until you have a multiple of 16 bytes that decrypts).
3. The device decrypts it, takes the number before the first `-` and the text after it (the authPass can contain `-`), and checks that the text is exactly its `authPass`.
4. If it is right: the device sets the **value** of AUTH to `AES("<random+1>-<authPass>")` (for example `4822-my-auth-pass`), marks this connection as authenticated, **then** sends a **notification** on AUTH. The content of the notification is ignored (for example `ok`): it only means "the answer is ready".
5. The app then **reads** AUTH and checks the answer. If the value is empty it reads again (3 reads, 1 s apart).
6. If the authPass is wrong: set the AUTH value to empty (or do not change it) and notify anyway. The app reports `AUTH_FAILED`. Do not authenticate the connection.

> **Important:** Set the AUTH value **before** notifying: the app reads right after the notification. Answer with `random + 1` and the same authPass, encrypted with the same key / IV. If the device does not notify, the app waits until its timeout (10 s) and fails.

Refuse step 3b and step 4 on a connection that is not authenticated (answer `{}` to the Wifi scan, and `{"status":"failed","code":10007}` to the setup).

**Test vector** (test key and IV only, not the real ones):

```
Test key  (ASCII, 32 bytes): 0123456789abcdef0123456789abcdef
Test IV   (hex, 16 bytes)  : 000102030405060708090a0b0c0d0e0f
authPass                   : my-auth-pass

App  -> AUTH (write)  plain : 4821-my-auth-pass
                      cipher: 501accd0dd47e635f8c60cf4198dcba9c9255d0ae318e10a60546831ca34a6ae
Device AUTH (read)    plain : 4822-my-auth-pass
                      cipher: 6fec13866c19d6dca9a06e9d4bfa7c2f8a93eba559d67df2fb252de776ea0dcf

Check: printf '4821-my-auth-pass' | openssl enc -aes-256-cbc \
        -K 3031323334353637383961626364656630313233343536373839616263646566 \
        -iv 000102030405060708090a0b0c0d0e0f | xxd -p
```

```
// Pseudo-code (C). aes_cbc_decrypt / aes_cbc_encrypt: AES-256-CBC, PKCS#7 padding,
// key = 32 bytes, iv = 16 bytes (AES_KEY / AES_IV of your organization, from BuddyOS).
static uint8_t auth_buf[64]; static size_t auth_len = 0;
static bool authenticated = false;            // reset on every new BLE connection

void on_auth_write(const uint8_t *data, size_t len) {          // write to AUTH
    if (auth_len + len > sizeof auth_buf) auth_len = 0;        // garbage: start again
    memcpy(auth_buf + auth_len, data, len); auth_len += len;
    if (auth_len % 16 != 0) return;                            // wait for the rest

    char plain[64]; int n = aes_cbc_decrypt(AES_KEY, AES_IV, auth_buf, auth_len, plain);
    if (n < 0) return;                                         // not complete yet / not our key
    auth_len = 0;
    plain[n] = 0;                                              // "<random>-<authPass>"
    char *dash = strchr(plain, '-');
    int  rnd   = dash ? atoi(plain) : -1;
    bool ok    = dash && rnd >= 1000 && rnd <= 9999 && strcmp(dash + 1, AUTH_PASS) == 0;

    if (ok) {
        char answer[64]; snprintf(answer, sizeof answer, "%d-%s", rnd + 1, AUTH_PASS);
        uint8_t cipher[64]; int c = aes_cbc_encrypt(AES_KEY, AES_IV, answer, strlen(answer), cipher);
        gatt_set_value(AUTH_UUID, cipher, c);                  // 1. value the app will READ
        authenticated = true;
    } else {
        gatt_set_value(AUTH_UUID, NULL, 0);                    // empty: the app reports AUTH_FAILED
        authenticated = false;
    }
    gatt_notify(AUTH_UUID, (const uint8_t *)"ok", 2);          // 2. then NOTIFY (content ignored)
}
```

### Step 3b · Wifi list

1. The app enables notifications on **SCAN_WIFI** and writes the command (may come in several packets: re-assemble the JSON object):

```
{"params":{"scan_wifi":1}}
```

2. The device scans the Wifi networks around it (keep the scan under about 5 s) and notifies the result on **SCAN_WIFI**:

```
{"status":"ok","results":[
  {"ssid":"HomeWifi","signal":-42,"public":false},
  {"ssid":"Cafe Free","signal":-71,"public":true}
]}
```

- `status`: any text, for example `"ok"`. **Start the JSON with `{"status":`**: the app starts collecting the answer at the first notification that contains `"status"`.
- `results`: one object per network. `ssid` (text, not empty; hidden networks are skipped), `signal` (number: RSSI in dBm, for example `-42`, or a percentage 0–100), `public` (`true` = open network without password, `false` = password needed).
- Send only networks the device can join (for example 2.4 GHz only), one entry per SSID (keep the strongest), at most about 30, to keep the answer small.
- **Several notifications**: send the JSON text in pieces of at most `MTU − 3` bytes, in order. The app joins them until the braces are balanced. Padding a piece with NUL bytes (0x00) is allowed. Do not cut a multi-byte UTF-8 character between two notifications.
- The device may first echo the command (`{"params":{"scan_wifi":1}}`): the app ignores it.
- Scan failed: notify `{}`. The app reports `WIFI_LIST_FAILED` and may ask again (2 s later).

### Step 4 · Setup

1. The app enables notifications on **CONNECT_WIFI** and writes the setup data, wrapped in `params`, in packets of `packageLength` bytes (200 by default): about 2 KB, so **about 10 packets**. Re-assemble the JSON object (braces outside strings, see the code above), then parse it.

```
{"params": {
  "ssid": "HomeWifi",
  "password": "s3cret-pass",
  "serial_number": "ACME-esp32s3-a1b2c3d4e5f6",
  "environment": "staging",
  "mqtt_url": "mqtts://mqtt-sg.buddyos.ai:1883",
  "mqtt_token": "eyJhbGciOiJIUzI1NiIs...",
  "application_id": "0b7e...",
  "access_token": "eyJhbGci...",
  "refresh_token": "eyJhbGci...",
  "expires_at": "2026-12-09T13:00:00Z",
  "voice_url": "wss://.../v1/device/voice/stream",
  "language": "en-us",
  "timezone": "Asia/Ho_Chi_Minh",
  "date_time": "2026.12.09-10:22:23"
}}
```

All fields are described in [Setup fields](#fields).

2. The device checks the fields (missing or empty required field: error, see [error codes](#errors)) and joins the Wifi network `ssid` / `password`.
3. Joined, with internet: notify on CONNECT_WIFI

```
{"status":"connected"}
```

4. The device registers with the BuddyOS server with the received values (see [BuddyOS device onboarding](https://www.staging.platform.buddyos.ai/docs/device-onboarding)). Registered: notify

```
{"id":123,"device_id":"ACME-esp32s3-a1b2c3d4e5f6"}
```

- `id`: an integer (`int`, a JSON number, not a string) greater than 0, the id of the device on the server. `device_id`: the serial number. The app shows them to the user as the result of the setup.
- Any error: notify `{"status":"failed","code":<device error code>}` (see [error codes](#errors)), for example `{"status":"failed","code":10002}` for a wrong Wifi password.

> **Important:** Only these 3 messages are understood: `{"status":"connected"}`, `{"id":..,"device_id":..}` and `{"status":"failed","code":..}`. Any other `status` (for example `"connecting"`) is taken as an error. Each message is one complete JSON object (split it in several notifications of `MTU − 3` bytes if needed). The whole step (join + register) must finish within 60 s.

- After the `id` notification the app disconnects. Save the Wifi and server values, stop BLE advertising and leave setup mode.
- After an error the app keeps the connection: the user can fix the password and send step 4 again on the same connection. Stay connectable and accept a new setup command.
- The device may echo the beginning of the data it received: the app ignores it.
- **Change Wifi** (device already registered): the app sends the same command; join the new network and notify `{"status":"connected"}`. The app stops waiting after `connected`; the device keeps its registration.

## Method 2 · Wifi access point

**Sequence (method 2)**

```
App (SDK)                                   Device (firmware), AP "<PREFIX>-<serial>"
  | 2. join AP (WPA2, "password"), DHCP --------->| gateway e.g. 192.168.4.1, port 8080
  | 3. GET  /wifi-manager ----------------------->| scan Wifi
  |<-------- 200 {"status":"ok","results":[..]} --|
  | 4. POST /wifi-manager {setup fields} -------->| join Wifi (AP stays on)
  |<------------------ 200 {"status":"connected"} |
  |    POST /wifi-manager (same body, every 0.5 s)| register with BuddyOS
  |<------------ 200 {"status":"connected"} ...   |
  |<------------- 200 {"id":123,"device_id":".."} |
  |    POST /wifi-manager/turn-off -------------->| answer, then turn the AP off
  |    {"action":"turn_off"}                      |
```

### Step 1 · Access point

- In setup mode, start a Wifi access point (2.4 GHz) with SSID `<PREFIX>-<serial_number>` (same name rules as BLE, at most 32 bytes).
- Security WPA2-PSK, password `password` by default (an app can pass another one, so keep it configurable per product).
- Run a DHCP server. The device is the gateway (DHCP option 3, router), for example `192.168.4.1`. The app sends every request to `http://<gateway>:8080`.
- No internet is needed on the AP (Android may show "no internet": the SDK handles it).

### Step 2 · Connect

- The phone joins the AP (on Android 10+ the user approves a system dialog), gets an address by DHCP and reads the gateway address.
- Run an HTTP/1.1 server on port **8080** of the gateway address, cleartext (no TLS). Requests and answers are JSON, `Content-Type: application/json; charset=utf-8`, with `Content-Length`.
- There is no AES authentication in this method: the AP password protects it.

### Step 3 · Wifi list

`GET /wifi-manager` → `200` with the same JSON as over BLE (step 3b), in one HTTP body:

```
{"status":"ok","results":[
  {"ssid":"HomeWifi","signal":-42,"public":false},
  {"ssid":"Cafe Free","signal":-71,"public":true}
]}
```

- Scan while the AP stays on (AP + station mode). Answer within 10 s.
- Error: an HTTP code other than 2xx, or a body that is not a Wifi list: the app reports `WIFI_LIST_FAILED` and may ask again.

### Step 4 · Setup

`POST /wifi-manager` with the setup fields **flat** (no `params` wrapper): same fields as over BLE ([Setup fields](#fields)).

```
{
  "ssid": "HomeWifi",
  "password": "s3cret-pass",
  "serial_number": "ACME-esp32s3-a1b2c3d4e5f6",
  "environment": "staging",
  "mqtt_url": "mqtts://mqtt-sg.buddyos.ai:1883",
  "mqtt_token": "eyJhbGciOiJIUzI1NiIs...",
  "application_id": "0b7e...",
  "access_token": "eyJhbGci...",
  "refresh_token": "eyJhbGci...",
  "expires_at": "2026-12-09T13:00:00Z",
  "voice_url": "wss://.../v1/device/voice/stream",
  "language": "en-us",
  "timezone": "Asia/Ho_Chi_Minh",
  "date_time": "2026.12.09-10:22:23"
}
```

1. **Keep the AP on** while joining the home Wifi (AP + station at the same time): the app keeps talking to the device through the AP until the end.
2. Answer the first POST when the Wifi join result is known: `200 {"status":"connected"}`, or an error.
3. Then register with BuddyOS. Meanwhile the app sends the **same POST again every 0.5 s**. Repeated identical POSTs must not restart the Wifi join: answer the current state, `{"status":"connected"}` while registering, then `200 {"id":123,"device_id":"ACME-esp32s3-a1b2c3d4e5f6"}`.
4. Error: `200 {"status":"failed","code":10002}` (or an HTTP error code with the body `{"code":10002}`).
5. Then the app sends `POST /wifi-manager/turn-off` with `{"action":"turn_off"}`. Answer `200 {}`, then turn the AP off (the app waits 2 s and leaves the AP network).

The same 3 answers as BLE are understood, the whole step must finish within 60 s, and the change-Wifi flow is the same (the app stops after `connected`).

## Setup fields

The app sends all these fields in step 4 (BLE: inside `params`; AP: flat). They are all needed by the device to join the Wifi and connect to BuddyOS: treat them as required. The values come from the BuddyOS device onboarding (tokens, MQTT, voice) and from the user (Wifi).

| Field | Type / format | Example | Meaning |
|---|---|---|---|
| `ssid` | string | `HomeWifi` | Wifi network chosen by the user. Missing: error 10001. |
| `password` | string | `s3cret-pass` | Password of `ssid`, `""` for an open network. |
| `serial_number` | string | `ACME-esp32s3-a1b2c3d4e5f6` | Serial number of the device (its name), as known by BuddyOS. |
| `environment` | string | `staging` | BuddyOS environment (`staging`, `production`…). |
| `mqtt_url` | string, URL | `mqtts://mqtt-sg.buddyos.ai:1883` | MQTT server of BuddyOS. |
| `mqtt_token` | string | `eyJhbGciOiJIUzI1NiIs…` | Token for the MQTT connection. |
| `application_id` | string | `0b7e…` | BuddyOS application id. |
| `access_token` | string | `eyJhbGci…` | Device access token for the BuddyOS API. Missing: error 10003. |
| `refresh_token` | string | `eyJhbGci…` | Gets a new access token before `expires_at` (see BuddyOS docs). |
| `expires_at` | string, ISO-8601 UTC | `2026-12-09T13:00:00Z` | Expiry time of `access_token`. |
| `voice_url` | string, URL | `wss://…/v1/device/voice/stream` | Voice stream server. |
| `language` | string, language tag | `en-us` | Language of the device, case-insensitive (`en-us`, `vi-VN`…). |
| `timezone` | string, IANA time zone | `Asia/Ho_Chi_Minh` | Time zone of the device. |
| `date_time` | string `yyyy.MM.dd-HH:mm:ss` | `2026.12.09-10:22:23` | Current local time of `timezone`, to set the clock before TLS. |

- **Ignore unknown fields**: newer apps may send more fields.
- Strings are UTF-8 JSON strings: decode escapes (`\"`, `\\`, `\uXXXX`). An SSID can contain spaces, quotes or non-Latin characters.
- Never write the password or the tokens to a log or a debug UART in production.

## Device error codes

Report failures of step 4 with `{"status":"failed","code":<code>}`. The app shows the code to the user and in its logs (`OlliDeviceErrorCode` in the app).

| Code | Name in the app | Send it when | App result |
|---|---|---|---|
| `10001` | WIFI_MISSED_SSID | `ssid` missing or empty | DEVICE_WIFI_CONNECT_FAILED |
| `10002` | WIFI_WRONG_PASSWORD | Wifi authentication failed (wrong password) | DEVICE_WIFI_CONNECT_FAILED |
| `10003` | SERVER_MISSED_ACCESS_TOKEN | `access_token` missing or empty | DEVICE_SERVER_REGISTER_FAILED |
| `10004` | WIFI_NOT_FOUND | `ssid` not found by the device | DEVICE_WIFI_CONNECT_FAILED |
| `10005` | SERVER_REGISTER_DEVICE_FAILED | The BuddyOS server refused the registration (for example invalid or expired token) | DEVICE_SERVER_REGISTER_FAILED |
| `10006` | WIFI_CONNECT_INTERNET_FAILED | Joined the Wifi but no internet (no IP / DNS / route) | DEVICE_WIFI_CONNECT_FAILED |
| `10007` | ERROR_DEFAULT | Any other error (another required field missing, bad format, not authenticated…) | SETUP_FAILED |
| `10008` | SERVER_UNREACHABLE | Internet OK but the BuddyOS server (MQTT / API) cannot be reached | DEVICE_SERVER_REGISTER_FAILED |
| `10009` | SERVER_REGISTER_DEVICE_TIMEOUT | The registration did not finish in time | DEVICE_SERVER_REGISTER_FAILED |

Send the most precise code. After an error stay in setup mode and accept a new step 4 (the user may correct the Wifi password).

## Timeouts

| Step | Bluetooth | Wifi AP | What the device must do in time |
|---|---|---|---|
| 1. Scan | 5 s | 15 s | Be advertising / broadcasting the AP |
| 2. Connect | 10 s | 10 s (Android 11+), 50 s (older) | Accept the connection / DHCP |
| 3. Wifi list | 10 s | 10 s | BLE: authentication + scan + answer. AP: answer the GET |
| 4. Setup | 60 s | 60 s | Join Wifi + register, send the final answer |

Default values of the SDK for each attempt; an app can change them and retry. Answer well before these limits.

## Testing & logs

- Test with the Olli sample app (ask Olli for it): it runs the 4 steps with both methods and shows a detailed log (**Share** sends it as a text file).
- Bluetooth authentication: the log shows `Auth 1/4` (enable notifications) … `Auth 4/4` (read and check). A failure says why: no notification before the timeout (the device did not decrypt the request: other AES key / IV or authPass), `cannot be decrypted` (other key / IV), `authPass does not match`, `answered number X, expected Y`.
- Step 4: the log shows `Setup data sent: …` (tokens replaced by their length) and every answer of the device, for example `Device answer: {"status":"connected"}`.
- Check your AES code with the test vector above before testing with the real key.

## Checklist

1. Name `<PREFIX>-<serial_number>` (BLE Complete Local Name / AP SSID).
2. GATT service + AUTH (read/write/notify), SCAN_WIFI and CONNECT_WIFI (write/notify), with CCCD.
3. MTU accepted; notifications of at most MTU − 3 bytes; incoming packets concatenated.
4. AUTH: AES-256-CBC PKCS#7, check authPass, set the value `random + 1`, then notify.
5. Scan and setup refused before authentication (BLE).
6. Wifi list JSON starting with `{"status":`, `ssid` / `signal` / `public`; `{}` on error.
7. Setup: all fields read, unknown fields ignored, only `connected` / `id` / `failed + code` answers.
8. AP: port 8080, `GET` / `POST /wifi-manager`, repeated POSTs idempotent, AP kept on until `/turn-off`.
9. Error codes 10001–10009 as in the table; a new step 4 accepted after an error.
10. No secret (authPass, AES key / IV, Wifi password, tokens) in logs.

Olli Device Setup SDK · Firmware guide · Closed source, proprietary.
