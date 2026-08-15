# Agent Note: Image admission policy for text-only models (gateway switch vs. plugin deferral)

Status: implemented

## Problem

The gateway refused any prompt carrying images when the selected model's
declared `inputModalities` excluded `image` (`MODEL_DOES_NOT_SUPPORT_IMAGES`),
and refused model switches onto such a model while the session still contained
images. The meow fork previously deleted the prompt gate so a plugin
(`meow-eyes`) could translate images to text in `agent/pre-step` — a local
divergence that broke on every upstream merge and left no configuration path
for deployments that want plugin-side image handling.

## Decision

A gateway config knob replaces the deleted gate:

- `imageAdmission: 'deny-unsupported'` (default) — the previous upstream
  behavior: prompt and switch-time gates both refuse images for models whose
  declared modalities exclude them.
- `imageAdmission: 'defer-to-agent'` — both gates are lifted: images reach the
  agent layer, where a plugin (for example an `agent/pre-step` translator)
  decides translate-vs-forward per model. The model's declared modalities no
  longer gate prompts or switches.

Both modes consult the selected model's resolved `inputModalities` from the
llm catalog; only the decision (reject vs. hand off) changes. The knob lives
on `ApiProxyDefaults` and the plugin `Config` (schemastery union of `z.const`
literals — schemastery has no `z.enum`/`z.literal`), default
`'deny-unsupported'`.

## Alternatives considered

- **Delete the gate entirely (previous fork state).** Loses the upstream
  behavior for every deployment that wants it and re-broke on merges; no
  config surface for opt-in.
- **Declare deepseek models image-capable in catalog config.** Impossible: the
  deepseek-official adapter hardcodes `inputModalities: ['text']` and its
  catalog schema has no modality field.
- **Relay provider that lies about capability.** A plugin-registered provider
  declaring image support satisfies the gate, but fakes capability for every
  other llm consumer and adds a forwarding adapter; the honest knob costs
  less.

## Consequences

- The meow fork's 3081 instance sets `imageAdmission: defer-to-agent` through
  its profile patch layer (`api-gateway` row); upstream and other deployments
  keep the previous gateway behavior, so the change merges without disturbing
  them.
- `selectModel` no longer refuses text-only selections on image-bearing
  sessions under `defer-to-agent`; images are translated before the model
  request by the plugin, so the selection is safe by construction.
- The 3080 npm-cache hand patch remains in place until that instance upgrades
  to a build carrying the knob; the patch re-application procedure is
  unchanged.
