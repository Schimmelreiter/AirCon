# Changelog (fork Schimmelreiter)

## 0.3.44
- From upstream (deiger#333): after Home Assistant announces itself on MQTT (`homeassistant/status` = online, e.g. after a restart) the units are read again right away instead of up to 10 minutes later; repeated announcements within 10 s count once

## 0.3.43
- Silent limit 300 s instead of 180 s: normal pauses between two requests of a unit were measured up to 164 s

## 0.3.42
- Silent units are detected and re-registered: a unit that answers the keep-alive (HTTP 202) but has not requested anything for 180 s (300 s since 0.3.43) is reported unavailable and registered again (POST, new key exchange), at most every 180 s. Before, such a unit stayed "available" forever, only received PUT keep-alives and every command was lost silently (seen on 2026-12-04 after ~2 minutes).
- Log warnings when a unit falls silent and when it answers again; `stumm_seit` in the diagnose status file

## 0.3.42
- Silent units are detected and re-registered: a unit that answers the keep-alive (HTTP 202) but has not requested anything for 180 s is reported unavailable and registered again (POST, new key exchange), at most every 180 s. Before, such a unit stayed "available" forever, only received PUT keep-alives and every command was lost silently (seen on 2026-12-04 after ~2 minutes).
- Log warnings when a unit falls silent and when it answers again; `stumm_seit` in the diagnose status file

## 0.3.41
- MQTT and app credentials no longer on the command line, where every local user could read them with `ps`: run.sh passes them in the environment (`AIRCON_MQTT_USER`, `AIRCON_APP_PASSWORD`); `--mqtt_user` and the discovery password argument still work as before

## 0.3.40
- Target temperature 65535 ("no value", sent by Fujitsu units in fan-only mode) is ignored: the last valid target temperature is kept instead of showing 6553.5 °C

## 0.3.39
- Problem binary sensor without own name: Home Assistant shows the translated device class name ("Problem") instead of the device name

## 0.3.38
- Economy/Powerful switches: state was always "unknown" in Home Assistant (states are sent as `on`/`off`, discovery expected `ON`/`OFF`) - `state_on`/`state_off` added
- Much smaller log: every request of the air conditioners (HTTP access log) and every decrypted datapoint are only logged at log level DEBUG

## 0.3.37
- Device states are published retained: available immediately after a Home Assistant restart
- Entity names without the device serial (Economy mode, Powerful mode, Vertical airflow, Outdoor temperature)

## 0.3.36
- Indoor temperature as separate sensor
- READMEs: original texts of deiger restored, with fork notice and thanks to deiger and sarbuk

## 0.3.35
- Diagnostic entities via MQTT discovery: Last contact, Last change, Problem, Command backlog,
  Error code and all further data points with real values (most disabled by default)

## 0.3.34
- Fan speed 0 is called `quiet` instead of `diffuse`

## 0.3.33
- Independent keep-alive loop per device, detection of devices that stop fetching commands

## 0.3.32
- Merge of sarbuk 0.3.31 (Fujitsu extensions) and deiger 0.3.18 (MQTT reconnect)
- Connection diagnostics, unknown data points collected instead of logged as errors
- Add-on is built locally from this fork

# Changelog (deiger/AirCon)


## 0.3.18 (2026-09-07)


Full set of changes: [`0.3.17...0.3.18`](https://github.com/deiger/AirCon/compare/0.3.17...0.3.18)

## 0.3.17 (2023-08-07)


Full set of changes: [`0.3.16...0.3.17`](https://github.com/deiger/AirCon/compare/0.3.16...0.3.17)

## 0.3.16 (2023-08-06)


Full set of changes: [`0.3.15...0.3.16`](https://github.com/deiger/AirCon/compare/0.3.15...0.3.16)

## 0.3.15 (2023-08-03)


Full set of changes: [`0.3.14...0.3.15`](https://github.com/deiger/AirCon/compare/0.3.14...0.3.15)

## 0.3.14 (2023-05-07)


Full set of changes: [`0.3.13...0.3.14`](https://github.com/deiger/AirCon/compare/0.3.13...0.3.14)

## 0.3.13 (2023-03-14)


Full set of changes: [`0.3.12...0.3.13`](https://github.com/deiger/AirCon/compare/0.3.12...0.3.13)

## 0.3.12 (2023-03-14)

#### New Features

* Add option to specify local ip address to AC units to connect to

Full set of changes: [`0.3.11...0.3.12`](https://github.com/deiger/AirCon/compare/0.3.11...0.3.12)

## 0.3.11 (2023-03-13)


Full set of changes: [`0.3.10...0.3.11`](https://github.com/deiger/AirCon/compare/0.3.10...0.3.11)

## 0.3.10 (2022-01-31)


Full set of changes: [`0.3.9...0.3.10`](https://github.com/deiger/AirCon/compare/0.3.9...0.3.10)

## 0.3.9 (2021-03-14)


Full set of changes: [`0.3.8...0.3.9`](https://github.com/deiger/AirCon/compare/0.3.8...0.3.9)

## 0.3.8 (2021-02-09)


Full set of changes: [`0.3.7...0.3.8`](https://github.com/deiger/AirCon/compare/0.3.7...0.3.8)

## 0.3.7 (2021-01-30)


Full set of changes: [`0.3.6...0.3.7`](https://github.com/deiger/AirCon/compare/0.3.6...0.3.7)

## 0.3.6 (2021-01-15)


Full set of changes: [`0.3.5...0.3.6`](https://github.com/deiger/AirCon/compare/0.3.5...0.3.6)

## 0.3.5 (2021-01-13)


Full set of changes: [`0.3.4...0.3.5`](https://github.com/deiger/AirCon/compare/0.3.4...0.3.5)

## 0.3.4 (2021-01-12)


Full set of changes: [`0.3.3...0.3.4`](https://github.com/deiger/AirCon/compare/0.3.3...0.3.4)

## 0.3.3 (2021-01-11)


Full set of changes: [`0.3.2...0.3.3`](https://github.com/deiger/AirCon/compare/0.3.2...0.3.3)

## 0.3.2 (2021-01-10)


Full set of changes: [`0.3.1...0.3.2`](https://github.com/deiger/AirCon/compare/0.3.1...0.3.2)

## 0.3.1 (2021-01-10)


Full set of changes: [`0.3.0...0.3.1`](https://github.com/deiger/AirCon/compare/0.3.0...0.3.1)

## 0.3.0 (2021-01-09)


Full set of changes: [`0.2.14...0.3.0`](https://github.com/deiger/AirCon/compare/0.2.14...0.3.0)

## 0.2.14 (2021-01-08)


Full set of changes: [`0.2.13...0.2.14`](https://github.com/deiger/AirCon/compare/0.2.13...0.2.14)

## 0.2.13 (2021-01-08)


Full set of changes: [`0.2.11...0.2.13`](https://github.com/deiger/AirCon/compare/0.2.11...0.2.13)

## 0.2.11 (2021-01-06)


Full set of changes: [`0.2.12...0.2.11`](https://github.com/deiger/AirCon/compare/0.2.12...0.2.11)

## 0.2.12 (2021-01-06)


Full set of changes: [`0.2.10...0.2.12`](https://github.com/deiger/AirCon/compare/0.2.10...0.2.12)

## 0.2.10 (2021-01-05)


Full set of changes: [`0.2.9...0.2.10`](https://github.com/deiger/AirCon/compare/0.2.9...0.2.10)

## 0.2.9 (2020-12-29)


Full set of changes: [`0.2.8...0.2.9`](https://github.com/deiger/AirCon/compare/0.2.8...0.2.9)

## 0.2.8 (2020-12-28)


Full set of changes: [`0.2.7...0.2.8`](https://github.com/deiger/AirCon/compare/0.2.7...0.2.8)

## 0.2.7 (2020-12-28)


Full set of changes: [`0.2.6...0.2.7`](https://github.com/deiger/AirCon/compare/0.2.6...0.2.7)

## 0.2.6 (2020-12-28)


Full set of changes: [`0.2.5...0.2.6`](https://github.com/deiger/AirCon/compare/0.2.5...0.2.6)

## 0.2.5 (2020-12-27)


Full set of changes: [`0.2.4...0.2.5`](https://github.com/deiger/AirCon/compare/0.2.4...0.2.5)

## 0.2.4 (2020-10-13)


Full set of changes: [`0.2.3...0.2.4`](https://github.com/deiger/AirCon/compare/0.2.3...0.2.4)

## 0.2.3 (2020-09-28)


Full set of changes: [`0.1.21...0.2.3`](https://github.com/deiger/AirCon/compare/0.1.21...0.2.3)

## 0.1.21 (2020-07-17)


Full set of changes: [`0.2.2...0.1.21`](https://github.com/deiger/AirCon/compare/0.2.2...0.1.21)

## 0.2.2 (2020-07-13)


Full set of changes: [`0.2.1...0.2.2`](https://github.com/deiger/AirCon/compare/0.2.1...0.2.2)

## 0.2.1 (2020-07-10)


Full set of changes: [`0.2.0...0.2.1`](https://github.com/deiger/AirCon/compare/0.2.0...0.2.1)

## 0.2.0 (2020-07-06)


Full set of changes: [`0.1.20...0.2.0`](https://github.com/deiger/AirCon/compare/0.1.20...0.2.0)

## 0.1.20 (2020-06-14)


Full set of changes: [`0.1.19...0.1.20`](https://github.com/deiger/AirCon/compare/0.1.19...0.1.20)

## 0.1.19 (2020-06-04)


Full set of changes: [`0.1.18...0.1.19`](https://github.com/deiger/AirCon/compare/0.1.18...0.1.19)

## 0.1.18 (2020-06-01)


Full set of changes: [`0.1.17...0.1.18`](https://github.com/deiger/AirCon/compare/0.1.17...0.1.18)

## 0.1.17 (2020-05-31)


Full set of changes: [`0.1.16...0.1.17`](https://github.com/deiger/AirCon/compare/0.1.16...0.1.17)

## 0.1.16 (2020-05-12)


Full set of changes: [`0.1.15...0.1.16`](https://github.com/deiger/AirCon/compare/0.1.15...0.1.16)

## 0.1.15 (2020-05-05)


Full set of changes: [`0.1.14...0.1.15`](https://github.com/deiger/AirCon/compare/0.1.14...0.1.15)

## 0.1.14 (2020-04-27)


Full set of changes: [`0.1.13...0.1.14`](https://github.com/deiger/AirCon/compare/0.1.13...0.1.14)

## 0.1.13 (2020-04-22)


Full set of changes: [`0.1.12...0.1.13`](https://github.com/deiger/AirCon/compare/0.1.12...0.1.13)

## 0.1.12 (2020-03-17)


Full set of changes: [`0.1.11...0.1.12`](https://github.com/deiger/AirCon/compare/0.1.11...0.1.12)

## 0.1.11 (2020-01-28)


Full set of changes: [`0.1.10...0.1.11`](https://github.com/deiger/AirCon/compare/0.1.10...0.1.11)

## 0.1.10 (2020-01-12)


Full set of changes: [`0.1.9...0.1.10`](https://github.com/deiger/AirCon/compare/0.1.9...0.1.10)

## 0.1.9 (2019-12-16)


Full set of changes: [`0.1.8...0.1.9`](https://github.com/deiger/AirCon/compare/0.1.8...0.1.9)

## 0.1.8 (2019-10-15)


Full set of changes: [`0.1.7...0.1.8`](https://github.com/deiger/AirCon/compare/0.1.7...0.1.8)

## 0.1.7 (2019-10-12)


Full set of changes: [`0.1.6...0.1.7`](https://github.com/deiger/AirCon/compare/0.1.6...0.1.7)

## 0.1.6 (2019-09-13)


Full set of changes: [`0.1.5...0.1.6`](https://github.com/deiger/AirCon/compare/0.1.5...0.1.6)

## 0.1.5 (2019-09-09)


Full set of changes: [`0.1.4...0.1.5`](https://github.com/deiger/AirCon/compare/0.1.4...0.1.5)

## 0.1.4 (2019-09-08)


Full set of changes: [`0.1.3...0.1.4`](https://github.com/deiger/AirCon/compare/0.1.3...0.1.4)

## 0.1.3 (2019-09-07)


Full set of changes: [`0.1.2...0.1.3`](https://github.com/deiger/AirCon/compare/0.1.2...0.1.3)

## 0.1.2 (2019-09-05)


Full set of changes: [`0.1.1...0.1.2`](https://github.com/deiger/AirCon/compare/0.1.1...0.1.2)

## 0.1.1 (2019-09-04)


Full set of changes: [`0.1.0...0.1.1`](https://github.com/deiger/AirCon/compare/0.1.0...0.1.1)

## 0.1.0 (2019-08-11)

