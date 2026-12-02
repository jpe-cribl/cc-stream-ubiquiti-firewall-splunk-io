# UniFi Gateway Firewall to Splunk

This Cribl Stream pack reduces Splunk licence volume from accepted UniFi
gateway firewall flows while retaining denied, rejected, unknown-action, and
unparsed events in full raw form.

## What it does

The route matches `sourcetype=='ubiquiti:firewall'` and sends matching events
through the `ubiquiti_firewall_splunk` pipeline.

In the default `aggregate` mode:

- Accepted flows (`fw_action: allow`) are aggregated in 60-second windows by
  `fw_in`, `fw_out`, `fw_proto`, `fw_dpt`, `fw_action`, and `fw_rule`. The
  original accepted events are consumed. Splunk receives the packet count as
  `unifi_fw_accept_packets` and the sum of `fw_len` as `unifi_fw_accept_bytes`.
  `fw_len` is the logged packet length, not flow bytes.
- Every parsed event, whatever its action, is counted in 60-second windows by
  VLAN, action, and direction as `unifi_vlan_fw_events_total`. The original
  events continue down the pipeline. Direction is `out` when `fw_out` is set
  and `in` otherwise.
- Events of any other action, and events with no `fw_action`, pass through as
  events.

Events that remain events keep `_raw`, `_time`, `host`, `source`, `sourcetype`,
and `index`. The pipeline leaves `_raw` unchanged and removes every other
field, including the parsed `fw_*` fields, so Splunk can extract them at
search time and the index carries no index-time field bloat. Metric events are
not touched by that step and keep their dimensions.

Metric names use underscores. Cribl recommends the "Treat dots as literals"
setting for dotted metric names in metrics mode, and underscores need no such
setting.

## `splunk_mode` variable

`default/vars.yml` defines `splunk_mode`:

- `aggregate` (default): converts accepted flows into 60-second metrics, counts
  parsed events, and passes other events through.
- `raw`: no aggregation. Every event passes through as an event.

The field hygiene step runs in both modes. In either mode, `_raw` remains
unchanged.

## Input contract

Events must have `sourcetype: "ubiquiti:firewall"`. When parsed by the sibling
`jpe-cribl/cc-stream-ubiquiti-firewall-io` pack, the event fields are
`fw_chain`, `fw_action` (`allow`, `deny`, `reject`, or another value),
`fw_rule`, `fw_in`, `fw_out`, `fw_src`, `fw_dst`, `fw_len` (number),
`fw_proto`, `fw_spt` (number), and `fw_dpt` (number). `_raw` must contain the
original firewall line and is never modified.

Events without `fw_action` are treated as unparsed: they pass through in full
raw form with the field hygiene described above, and they are not counted in
`unifi_vlan_fw_events_total`.

## Installation

Build or obtain the pack's `.crbl` artifact, then install it in Cribl Stream
using the pack manager. Ensure matching firewall events enter the pack's
Stream group and connect its `__group` output to the Splunk destination.

## Usage

Keep `splunk_mode` set to `aggregate` to reduce accepted-flow volume. Set it to
`raw` in the pack variables when every event must remain an event.

The fixtures cover three paths: a denied event (it passes through as an event and
adds one VLAN counter), an unparsed event (it passes through), and an accepted
flow (the event is consumed and only the VLAN counter and the accepted-flow
metrics remain). The harness preview closes each run by flushing the
aggregation windows and lists dropped events, so the fixtures assert the metric
names, types and dimensions. Metric events carry no `host`, `source` or `_time`,
so `tests/fixtures/.skip-required-fields` turns off the harness's required-field
check for this pack. The 60-second windowing itself is verified in Cribl.
