# NUT monitoring-only app

Home Assistant app repository containing Network UPS Tools 2.8.5 with the
`OFFDURATION -1` compatibility setting and a monitoring-only `upsmon` policy.

The monitored UPS does not power the Home Assistant host. The generated
configuration uses `powervalue: 0` and `MINSUPPLIES 0`: NUT continues to publish
UPS status and LOWBATT notifications, but does not stop this app or initiate a
host shutdown when the UPS reports a critical battery state.

The app is built from the upstream Home Assistant Community Apps NUT app, with
local changes documented in `nut_offduration/DOCS.md`.
