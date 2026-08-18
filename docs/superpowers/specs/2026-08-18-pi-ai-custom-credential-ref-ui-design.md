# Design: editable credential reference on the pi-ai provider card

Status: draft

## Problem

`llm-pi-ai` already lets a route's profile name any environment-variable /
credential-reference through `apiKeyEnv` (`packages/llm/llm-pi-ai/src/config.ts:233`,
`z.string().role('credential-ref')`) — `settings.yaml` and `cordis.yml` both
accept an arbitrary name, and pi-ai's own Anthropic wire implementation
(`@earendil-works/pi-ai`'s `anthropic-messages.js`) already sniffs a key's
shape (`sk-ant-oat...`) and switches from `x-api-key` to
`Authorization: Bearer` plus the `anthropic-beta: oauth-2025-04-20` header and
Claude-Code request shimming, with zero action from this repo.

A user who already has a Claude Pro/Max subscription token in
`CLAUDE_CODE_OAUTH_TOKEN` (the name Anthropic's own tooling uses) cannot point
the `anthropic` route at it from the Models settings page: `ProviderEditor.tsx`
deliberately never asks for a reference name — it always derives
`<ROUTE>_API_KEY` and only accepts a secret *value*
(`packages/client/ui-settings-models/src/client/ProviderEditor.tsx:1-22`,
`store.ts#deriveKeyRef`). Reaching this today means hand-editing
`settings.yaml`/`cordis.yml`.

That single-field design was deliberate
(`.agents/notes/implemented/architecture/2026-07-30-web-config-plane.md`,
"A hand-written editor over a schema model layer") — an earlier generic
schema-driven form exposed the reference name as raw text, read as an
unstyled schema dump, and a further simplification dropped the field entirely.
The rationale was card-layout/usability, not security: nothing in
`packages/credentials/*/README.md` treats a custom reference *name* as unsafe,
and the hand-declared "Custom Provider" flow already lets a deployment name
a non-standard reference (`ACME_GATEWAY_API_KEY`) once written to YAML by
hand. This design reverses that one field, scoped to the `pi-ai` family only,
and needs a new Agent Note cross-linking the 2026-07-30 note per this repo's
"keep an implemented note current, don't rewrite its decision" rule — the
2026-07-30 note's own decision (hand-written cards, not a generic renderer)
stays; this only adds one curated field to that hand-written card.

## Goal

Let a user type a custom credential-reference name for a `pi-ai` route (e.g.
`anthropic`) on the Models settings page, so pasting a Claude Code OAuth
token works without hand-editing config files.

## Non-goals

- No change to the `deepseek` family's card (out of scope per the reported
  need; `apiKeyEnv` there is rarely reassigned).
- No format validation of the typed reference name (env-var syntax). A bad
  name already fails loud and specifically at resolution time
  (`llm-pi-ai: no credential for provider route "..."; its profile resolves
  ${ref}, which is not set...`, `packages/llm/llm-pi-ai/src/index.ts:192-197`),
  consistent with how `baseURL`/`displayName` free-text fields behave today.
- No migration/cleanup of a credential stored under a previously derived
  reference when the name changes — the old entry is simply orphaned, the
  same way any other settings edit leaves stale data behind.
- No change to pi-ai's or Anthropic's wire behavior — that auto-detection
  already exists upstream and needs nothing from this repo.

## Design

### UI (`packages/client/ui-settings-models/src/client/ProviderEditor.tsx`)

Add one text field to the existing "Customized" `<details>` section, rendered
only for `family === 'pi-ai'`, alongside the existing base-URL field:

- Label/i18n key: `credentialRef` (new key in `locales.ts`).
- Value: `stringAt(draft, 'apiKeyEnv') ?? ''`.
- Placeholder: the effective current reference, i.e. the existing `keyRef`
  value already computed at the top of the component via `refFor(...)`.
- `onChange`: `setField('apiKeyEnv', event.target.value)` — reuses the
  existing helper, so clearing the field deletes the override and reverts to
  auto-derivation, matching every other optional field on this card.

### Data flow fix in `applyOnce`

`api.credentials.set({ ref: keyRef, value: keyValue })` currently uses
`keyRef`, which is computed from the **stored** profile (`refFor` reads
`namespace.value`). If a user types a new `apiKeyEnv` and pastes a new key
value in the same Apply, the secret would be written under the *old*
reference name instead of the one about to be saved.

Fix: after computing `next` (the draft about to be persisted), derive the
reference the credential write should target from `next` rather than from the
stale `keyRef`:

```ts
const effectiveKeyRef = stringAt(next, 'apiKeyEnv') ?? keyRef
// ...
if (keyValue.length > 0) {
  const stored = await api.credentials.set({ ref: effectiveKeyRef, value: keyValue })
  if (!stored.result.ok) return stored.result.error.message
}
```

The existing auto-derivation branch (`layout === 'pi-ai' && ... apiKeyEnv ===
undefined ... ? setPath(draft, ['apiKeyEnv'], keyRef) : draft`) is unaffected:
it already skips overwriting when the draft names a reference, which now
includes one the user just typed.

`keyRef` itself keeps its current definition and current uses everywhere
else (the mount-time `credentials.describe` probe, `keyLocked`,
`keyPlaceholder`) — those describe the *currently persisted* state, which is
correctly independent of an unsaved draft edit.

### Testing

- `provider-form.client.spec.tsx` / `components.client.spec.tsx`: update or
  remove any existing assertion that no reference-name input is rendered;
  add a test that types a custom `apiKeyEnv`, pastes a key, applies, and
  asserts `credentials.set` was called with the typed reference (covering the
  `applyOnce` fix above) and that `settings.mutate` carried the new
  `apiKeyEnv` path op.
- Add a test for the clear-to-revert path: clearing the field after it was
  previously saved un-sets `apiKeyEnv` and reverts the placeholder to the
  derived default.
- Re-record or hand-update the `models-settings` web e2e/snapshot golden if
  the rendered card's DOM changes in a way the golden pins.

### Agent Note

A new implemented-kind Agent Note is required (non-trivial,
product-user-visible change), cross-linking
`2026-07-30-web-config-plane.md`. It should state: the hand-written-card
decision stands; this adds one curated field the card was missing for a
route whose credential needs a non-default reference name (Claude Code OAuth
token as the motivating case), and the 2026-07-30 note's rationale (avoiding
a schema-dump feel) is preserved by keeping this a named, curated field
rather than reintroducing the generic reference-name renderer.

## Open questions

None outstanding — family scope (pi-ai only) was confirmed with the user.
