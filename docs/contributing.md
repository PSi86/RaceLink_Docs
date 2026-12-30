# Contributing to RaceLink

Conventions and PR rules that apply across the four RaceLink
repositories. Component-specific deep-dives live in the per-component
docs (see the *See also* links at the end).

## Repositories and where to push code

| Component | Repository |
|---|---|
| Host runtime, WebUI, services | `RaceLink_Host` |
| Gateway firmware | `RaceLink_Gateway` |
| WLED usermod + build profiles | `RaceLink_WLED` |
| RotorHazard adapter | `RaceLink_RH-plugin` |

Open pull requests against `main`.

If a change touches the wire format, it touches all three of host,
gateway and WLED — see [`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md)
§"Adding a new wire opcode".

## Smoke tests before opening a PR

```bash
# All host PRs:
py scripts/run_tests.py                                   # full suite, every file in a process of its own
py -m pytest tests/test_no_german_in_ui.py                # no DE strings in operator UI
py -m pytest tests/test_exception_hygiene.py              # every `except Exception` is logged or annotated

# Touched a header that several repositories share?
py -m pytest tests/test_proto_header_drift.py             # same content everywhere

# Touched the page? In frontend/:
npm test
npm run build                                             # commit racelink/static/dist/ with it
```

GitHub runs the full suite of the host with Python 3.10 and 3.13 and the tests
of the page on every pull request. Do not run the full suite with a plain
`pytest`: some files replace Flask with a stub, which breaks others in the same
process.

For features the test suite cannot fully cover (frontend behaviour,
RF interactions), include a manual smoke checklist in your PR
description.

## Coding conventions

### Boolean send contract

Every `send_*` method on `control_service` returns `bool`:

* `True` — the transport accepted the frame for queueing.
* `False` — transport not ready / no target / nothing went out.

```python
def send_my_new_opc(self, ...) -> bool:
    transport = self._require_transport("sendMyNewOpc")
    if transport is None:
        return False
    transport.send_my_new_opc(...)
    return True
```

A historical class of silent-success bugs traced back to methods
that returned `None` instead. New send-style methods follow the
contract above to prevent recurrence.

### Exception hygiene

`tests/test_exception_hygiene.py` requires every `except Exception`
block to either log, re-raise, or carry a `# swallow-ok: <reason>`
comment. The reason should be substantive — "best-effort fallback;
caller proceeds with safe default" is the bare minimum, but a
one-line *why* is better.

If you are tempted to swallow at an RF / persistence boundary,
prefer `logger.warning(..., exc_info=True)` over a silent pass.

### Locking rule

Anything that mutates shared state uses an existing lock
(`state_repository.lock`, `_pending_config_lock`,
`_pending_expect_lock`, `_tx_lock`). If you add a shared field, add a
matching lock and pin it with a regression test in
`tests/test_state_concurrency.py`.

**Never hold `state_repository.lock` across RF I/O.** This deadlocks
the gateway reader thread. Reference pattern:
`_apply_device_meta_updates` in `racelink/web/api.py`. See
[`RaceLink_Host/architecture.md`](RaceLink_Host/architecture.md) §"Locking Rule".

### Thread naming

Always pass `name="rl-<purpose>"` when creating a thread. This is
a project convention. New threads without a name make
`threading.enumerate()` and py-spy traces illegible.

### No German in operator-facing UI

`tests/test_no_german_in_ui.py` is a CI gate. Use English everywhere
in operator-visible text. Internal comments can be any language.

### Effect vs. preset terminology

Use **preset** for "WLED preset slot" (a numeric ID on a node).
Use **effect** for "WLED segment effect parameters" (mode + speed +
intensity + sliders + palette + colours). The terminology cleanup
plan renamed several legacy "effect_*" symbols that actually
referred to presets; check
[`glossary.md`](glossary.md) before introducing new symbols.

### Broadcast / target-picker terminology

The unified target-picker vocabulary (across both the host
WebUI and the RH-plugin) is **Broadcast** / **Groups** /
**Device**. Operator-facing strings should match — use
**"All Devices (Broadcast)"** for the broadcast option label,
not the older "All WLED Nodes" or "All groups" wordings.

The internal JSON discriminator on persisted scenes is
`target.kind ∈ {broadcast, groups, device}`. The legacy values
`scope` (offset_group children) and singular `group` are
migrated on read; they should never appear in new code or new
tests. The word **scope** stays in use for SSE channel scopes
(`DEVICES`, `GROUPS`, `PRESETS`, …) — that is its only
remaining meaning. See
[`reference/broadcast-ruleset.md`](reference/broadcast-ruleset.md)
for the wire-level rules.

## PR description template

A good PR description includes:

* **What changed and why.** Two sentences are usually enough.
* **Wire-format impact.** "No wire change" / "Adds opcode X" / "Reshapes
  struct Y, older firmware cannot follow". The last two decide about the
  [next version](versioning.md#when-to-bump-what).
* **Test impact.** New tests added; tests modified; manual smoke
  steps if needed.
* **Audit-trail note.** If the change is significant, the maintainer
  may append a note to the internal engineering ledger so the
  rationale is captured for future reference.

## Cross-repo coordination

A wire-format change is a *coordinated* PR across host + gateway +
WLED. Sequence:

1. Open a host PR with the new `racelink_proto.h` (and the matching
   transport / service additions). The host repository
   [owns this header](RaceLink_Host/developer-guide.md#shared-headers).
2. Open the matching gateway PR with a copy of the same
   `racelink_proto.h`.
3. Open the matching WLED PR ditto.
4. Land them in the same release window. The proto-drift test will
   start failing as soon as the headers diverge.

## See also

* [`RaceLink_Host/developer-guide.md`](RaceLink_Host/developer-guide.md) — the
  authoritative checklist set for "I want to add X" tasks (action,
  opcode, service, task workflow, WLED metadata).
* [`RaceLink_Host/architecture.md`](RaceLink_Host/architecture.md) — package layout,
  threading model, locks.
* [`RaceLink_Host/ui-conventions.md`](RaceLink_Host/ui-conventions.md) —
  button vocabulary, toast / confirm-dialog conventions.
* [`versioning.md`](versioning.md) — version-bumping rules.
