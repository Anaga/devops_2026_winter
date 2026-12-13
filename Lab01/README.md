# Lab 01 - Be the board

Course: DevOps Engineer from Zero to Practice
Date: Wednesday 2026-12-09, 18:00-21:00
Format: whole group, then individual work
You need: your laptop. No GitHub account needed tonight. No board needed.

---

## 1. The story

We are going to build and run **WiFiScan**: small boards in different
rooms scan for WiFi access points and report what they see. A server
collects the reports, stores them, and shows one table in the browser.

```
board x N --MQTT--> broker --MQTT--> ingest --SQL--> database
                                                         |
                          browser <-- web <-- api <------+
```

Real boards are ESP32 microcontrollers. We will not flash any hardware
in this course. Instead, we will run **fake boards**: small programs that
send the same messages as a real board.

The roles in this course:

| Role     | Who                   | Owns                                         |
|----------|-----------------------|----------------------------------------------|
| Dev team | AI developer agents   | Application code                             |
| DevOps   | You                   | Containers, pipelines, configuration, docs   |

You never fix application code yourself. If the code is wrong, you find
it, describe it, and the dev team fixes it. Everything around the code
is yours.

By the end of the course, every one of you has your own repository
where:

- the whole system starts with one command (Docker Compose), and
- three CI systems (GitHub Actions, GitLab CI, Jenkins) build and test
  it on every change.

Tonight we start at the bottom: **you are the board.**

---

## 2. Learning goals

After this lab you can:

- explain what an MQTT broker, a topic, publish and subscribe are
- publish a message by hand and read messages from other people
- explain the difference between a Docker image and a container
- start a service in a container with one command, and explain where it
  went after you stopped it

---

## 3. The message contract

Every board publishes to two topics. `<id>` is the board name, for
example `esp-3fa2`.

| Topic                    | Retained | Payload                            |
|--------------------------|----------|------------------------------------|
| `wifiscan/<id>/status`   | yes      | `online` or `offline`              |
| `wifiscan/<id>/scan`     | no       | JSON, see below                    |

Scan payload:

```json
{
  "id": "esp-3fa2",
  "board": "fake",
  "fw": "0.1.0",
  "uptime_ms": 123456,
  "seq": 42,
  "found": 2,
  "networks": [
    {"ssid": "LabNet-A", "bssid": "02:00:00:00:00:01", "rssi": -48, "channel": 6,  "enc": "WPA2"},
    {"ssid": "",         "bssid": "02:00:00:00:00:02", "rssi": -71, "channel": 11, "enc": "WPA2", "hidden": true}
  ]
}
```

Rules:

- `seq` starts at 0 and goes up by 1 with every scan you send.
- `found` = how many networks the scan found.
- `networks` = sorted by `rssi`, strongest first (-48 is stronger than -71).
- `enc` is one of: `OPEN`, `WEP`, `WPA`, `WPA2`, `WPA2-ENT`, `WPA3`,
  `WPA2/WPA3`, `OTHER`.
- Hidden network: `ssid` is `""` and `"hidden": true`.

This contract is the most important thing in the project. Every part of
the system depends on it.

---

## Part A - Connect to the course broker (~20 min)

1. Install **MQTT Explorer** (https://mqtt-explorer.com). It works on
   Windows, macOS and Linux.
2. Create a new connection with the values from the whiteboard:
   - Host: `<BROKER_IP>`
   - Port: `1883`
   - Username / password: from the whiteboard
3. Connect. Open the topic tree.

**Done when:** you see the `wifiscan` topic in the tree.

Questions for your notes:

- Who opened the connection: you or the broker?
- Do you see messages that were sent before you connected? Which ones,
  and why only those?

---

## Part B - Be the board (~40 min)

1. Pick your board id: `esp-` and 4 characters from `0-9` and `a-f`.
   Write it on the whiteboard. Two boards must never have the same id.
2. Publish your status:
   - topic `wifiscan/<your-id>/status`
   - payload `online`
   - **retained: on**
3. Write your first scan as JSON, following section 3. Invent 3-5
   networks. Publish it to `wifiscan/<your-id>/scan`, retained off.
4. Find the scans of the others in the tree. Read one.
5. Send three more scans. Change something every time: `seq`, one
   `rssi`, add or remove a network.
6. Publish `offline` to your status topic (retained on).

**Done when:** your status and at least 4 scans are visible, and you
found at least one mistake in somebody's scan (or in your own).

Look for mistakes against the contract: wrong `seq`, `found` does not
match, wrong sort order, an `enc` value that is not on the list, broken
JSON. Tell the author.

Then discuss with the group:

- A real board sends a scan every 10 seconds. How long could you keep
  doing this by hand?
- 20 boards, one scan every 10 seconds, 24 hours a day. How many
  messages per day is that?
- What happens to a message if nobody is subscribed when it is sent?

---

## Part C - Your first container (~45 min)

### C1 - Is Docker working?

```
docker version
docker run --rm hello-world
```

**Done when:** you see "Hello from Docker!". If it does not work, say
so now - we fix it in class, not at home.

### C2 - A broker of your own, in one command

```
docker run --rm -it -p 1883:1883 eclipse-mosquitto:2
```

In MQTT Explorer, add a second connection: host `localhost`, port
`1883`, no username. Connect.

It does not work. Read the log in the terminal. Why?

Stop the container with `Ctrl+C`. Try again:

```
docker run --rm -it -p 1883:1883 eclipse-mosquitto:2 mosquitto -c /mosquitto-no-auth.conf
```

Connect again. Publish your status and one scan to **your own** broker.

**Done when:** you see your own messages on `localhost`.

### C3 - Where did it go?

1. Stop the container (`Ctrl+C`) and start it again with the same
   command. Connect. Where are your messages?
2. Run `docker images` and `docker ps -a`. What is the difference
   between the two lists?
3. What does `-p 1883:1883` do? What happens with `-p 1884:1883`? Try it.
4. What does `:2` in `eclipse-mosquitto:2` mean? What would you get
   without it?

### C4 - Stretch: a tool without installing it

You did not install Mosquitto, but you have `mosquitto_pub`:

```
docker run --rm eclipse-mosquitto:2 mosquitto_pub -h <BROKER_IP> -u <user> -P <password> -t wifiscan/<your-id>/status -m online -r
```

Check in MQTT Explorer that it arrived. Why does `-h localhost` not
work here, even though your own broker is running on localhost?

---

## 4. Words of the evening

| Word       | Meaning                                                        |
|------------|----------------------------------------------------------------|
| Broker     | The server that receives messages and passes them on           |
| Topic      | The "address" of a message, like `wifiscan/esp-3fa2/scan`      |
| Publish    | Send a message to a topic                                      |
| Subscribe  | Ask the broker for all messages on a topic (or a pattern: `#`) |
| Retained   | The broker keeps the last message and gives it to new subscribers |
| Image      | A packaged program with everything it needs. Read-only.        |
| Container  | A running copy of an image. Gone after `--rm` and stop.        |
| Tag        | The version label of an image, after `:`                       |

---

## 5. Homework

See [homework/README.md](homework/README.md).
