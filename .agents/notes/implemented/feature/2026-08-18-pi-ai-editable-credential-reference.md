# Agent Note: editable credential reference on the pi-ai provider card

Status: implemented

English | [中文](2026-08-18-pi-ai-editable-credential-reference.zh.md)

## Problem

A pi-ai route profile already names its credential through `apiKeyEnv` — any
environment-variable or credential-reference name, not only the derived
`<ROUTE>_API_KEY` (`packages/llm/llm-pi-ai/src/config.ts`,
`z.string().role('credential-ref')`). Anthropic's own wire implementation
already recognizes a Claude Code OAuth token by shape (`sk-ant-oat...`) and
switches to `Authorization: Bearer` plus the required beta header with no
action from this repo. But the Models settings page's `ProviderEditor` never
asked for a reference name — it always derived `<ROUTE>_API_KEY` and accepted
only a secret value
(`.agents/notes/implemented/architecture/2026-07-30-web-config-plane.md`, "A
hand-written editor over a schema model layer") — so pointing the `anthropic`
route at a Claude Code OAuth token stored under its conventional
`CLAUDE_CODE_OAUTH_TOKEN` name required hand-editing
`settings.yaml`/`cordis.yml`; the page offered no path to it.

## Decision

The `pi-ai` family's card carries one more curated field, "Credential
reference," in the existing collapsed customized section, editable only for
`pi-ai` routes (not `deepseek`, whose single fixed adapter rarely needs a
non-default reference). The field reads and writes `apiKeyEnv` on the draft
through the same `setField` helper every other optional field on the card
uses: typing a name overrides the derived default, clearing it reverts to
auto-derivation. The prior simplification in `2026-07-30-web-config-plane.md`
— a hand-written card instead of a generic schema-driven renderer, because
the generic form read as an unstyled field dump — stands; this adds one
named, curated field rather than reintroducing that renderer.

Saving a typed reference alongside a pasted key in the same Apply required a
fix: `applyOnce`'s credential write previously targeted `keyRef`, computed
from the *stored* profile, so a reference typed in the same edit would have
stored the pasted key under the old name. The write now targets
`stringAt(next, 'apiKeyEnv') ?? keyRef`, reading the reference from `next` —
the draft about to be persisted, which already carries either the typed
override or the existing auto-derivation logic's result — so the key lands
under the reference this Apply actually saves.

## Alternatives considered

- **Documentation only, no UI change.** `apiKeyEnv` already accepts any name
  once written by hand; a README recipe would have worked with zero code.
  Rejected because reaching it still meant leaving the settings page to
  hand-edit a config file, which is what a settings page exists to avoid.
- **Extending the field to the `deepseek` family too.** `llm-deepseek` carries
  the same `apiKeyEnv` config field, so the change would be symmetric.
  Deferred: DeepSeek is a single fixed adapter, reassigning its reference is
  a rare need, and the existing card has no per-route identity for this
  decision to hang alongside — a later request extends it there without
  revisiting this shipped scope.
- **Recognizing `CLAUDE_CODE_OAUTH_TOKEN` as a built-in fallback for the
  `anthropic` route.** Would have worked with no UI change at all, but
  hardcodes one provider's env-var convention into the adapter — the
  deployment-varying choice belongs in a validated `Config` field a user
  sets, not a `DEFAULT_*` constant the adapter special-cases for one route
  id.
- **Validating the typed reference name's format.** Every other free-text
  field on this card (`baseURL`, `displayName`) accepts anything and fails at
  the point that actually needs the value; an invalid reference already
  fails loud and specifically at credential resolution (`llm-pi-ai: no
  credential for provider route "..."`). A second, UI-side validator would
  duplicate that failure surface without adding information.

## Consequences

A user who already exports (or stores) a Claude Code OAuth token under
`CLAUDE_CODE_OAUTH_TOKEN` — or under any other name for any other `pi-ai`
route — can point the route at it entirely from the Models settings page.
Clearing the field after a prior save unsets `apiKeyEnv` and reverts the
route to provider-native/auto-derived authentication; the credential
previously stored under the old reference is not deleted (orphaned, matching
how every other settings edit here leaves stale data), and reassigning a
route's reference back to the derived default's name silently starts
governing whatever credential already sits under that name — the same latent
behavior the derivation already had. Deletion of a *configured* credential
when removing a row remains scoped to the exact derived `<ROUTE>_API_KEY`
target (`packages/client/ui-settings-models/README.md`, "Credential cleanup
is intentionally narrow"), so a row using a custom reference is unaffected by
that path either way.

## Testing

`components.client.spec.tsx` adds coverage for typing a custom reference
alongside a pasted key on a dormant `pi-ai` route (asserting both the
`settings.mutate` op and the `credentials.set` call use the typed name, which
is what the `applyOnce` fix makes correct) and for clearing a
previously-stored reference back to the derived default.
`provider-form.client.spec.tsx`'s field-scoping assertions for the `openai`
and hand-declared `acme-gateway` cards are updated to include the new field
in their expected order.
