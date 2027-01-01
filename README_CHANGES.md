# Changes in node-red-contrib-vscp-tcp

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- vscp-tcp-out: events are sent one at a time, and not before the node has
  logged in. Events that came in during a restart or close together could get
  lost or be sent late, and one that the server refused could stop Node-RED
  (#4). The node now also tries again if the first connect fails.

## v1.2.20 - 2026-12-29

- Leave the local --inspect/ Node-RED folder, a 2020 crash report and an old package file out of the npm package (all versions from 1.2.0 to 1.2.19 included them); --inspect/ is no longer tracked in git
- Docs: link to the documentation at the top of the README
- package-lock.json: node-vscp-class 1.0.25 and node-vscp-type 1.0.24 (CLASS1.ENERGY_STATUS definitions)

## v1.2.19 - 2026-12-01

- vscp-tcp-in: new **Output** setting. By default `msg.payload` is now the
  event as an object in the VSCP JSON event schema (`head`, `obid`,
  `timestamp_ns`, `class`, `type`, `guid`, `data`), with `timestamp_ns` as a
  hex string; select *JSON string* to get the same event as a string. It used
  to be a JSON string with `vscpclass`/`vscptype` keys.
- vscp-tcp-in: events the server sends in the new string format (with
  `timestamp_ns`) get the right time (node-vscp-tcp ^1.1.7); legacy events
  with datetime + timestamp are converted to `timestamp_ns`.
- vscp-tcp-out: the payload can be an event object (current or legacy key
  names), a JSON string or a VSCP event string; it is sent with
  `timestamp_ns`. The channel id from the context key now also applies when
  the event has an `obid`, and `msg.payload` is no longer changed.
- Help texts show the VSCP JSON event schema.
- node-vscp ^1.3.3, node-vscp-tcp ^1.1.7.

## v1.2.18 - 2026-12-01

- VSCP dependencies updated to node-red-contrib-vscp ^1.3.3, node-vscp ^1.3.1,
  node-vscp-tcp ^1.1.6, node-vscp-class ^1.0.24 and node-vscp-type ^1.0.23.
- Excluded local .codacy config from the npm package and git.
- Updated dependencies and package version.

## v1.2.17 - 2026-08-26
- Shutdown status fixed (45e8169)
- Updated copyright year (6ac0eae)
- Bump socket.io-parser from 4.2.6 to 4.2.7 in /.node-red (b9fab7f)
- Bump ws, engine.io and socket.io-adapter in /.node-red (a93760d)
- Bump ws, engine.io and socket.io-adapter in /.node-red (16ad848)
- Bump socket.io-parser from 4.2.4 to 4.2.6 in /.node-red (9978389)
- Updatd deps. (6351488)
