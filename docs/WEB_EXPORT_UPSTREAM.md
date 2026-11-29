# Web Export: Upstream Status, Risks and Rollback

[`WEB_EXPORT.md`](./WEB_EXPORT.md) documents how the experimental C#→WASM export works
*today*. This page is what it waits on upstream, what "stable" means, the risks of staying on the
fork meanwhile, how to review upstream, and how to roll back a bad toolchain bump.

**Last reviewed:** 2026-07-25 · **Next review due:** 2026-10-25 (quarterly — see
[Monitoring](#monitoring))

---

## Where things actually stand

Official Godot **still cannot** export C#/.NET projects to the web. The hosting hack
remains necessary. But the upstream approach changed materially in the last year, and
the change is favourable.

### The root problem (unchanged)

.NET's WASM build expects to **be the main module** and does not support dynamic
linking, so Godot cannot load it as a library. Everything below is a strategy for
getting around that single fact.

### Upstream state as of 2026-07-25

| Item | State | Note |
|---|---|---|
| [#70796](https://github.com/godotengine/godot/issues/70796) — tracking issue | **Open** since Jan 2023 | No milestone. The canonical "is it done yet" link. |
| [#106125](https://github.com/godotengine/godot/pull/106125) — `[.NET] Add web export support` (raulsntos) | **Draft** | The original prototype, and the ancestor of the fork we use. Stalled on .NET 10 compatibility. Effectively superseded. |
| [#110863](https://github.com/godotengine/godot/pull/110863) — `LibGodot: Core` | ✅ **Merged 2025-10-08 — shipped in Godot 4.6** | Builds the engine as a library. The foundation of the new approach. |
| [#118976](https://github.com/godotengine/godot/pull/118976) — `[.NET] web export using static LibGodot` | **Draft**, milestone `4.x` | The .NET-specific consumer of LibGodot. This is the one that ends the hack. |
| [#121502](https://github.com/godotengine/godot/pull/121502) — `Extend LibGodot Core to the web platform` | **Open** (2026-07-17), milestone `4.x` | Brings LibGodot to web. **Core-level, not C#-specific** — its description does not mention .NET. |

### What changed, and why it matters

The strategy pivoted from *"patch the .NET runtime into the engine's WASM"* (#106125 —
fragile, stalled) to *"make Godot a library so .NET **can** be the main module"*
(LibGodot). That reframing dissolves the root problem instead of working around it,
and **its first half is already in a shipped release (4.6)**.

Read the dependency chain as:

```
LibGodot: Core (#110863)  ──✅ merged, in 4.6
        └─> LibGodot on web (#121502)  ──open, milestone 4.x
                └─> .NET web export on static LibGodot (#118976)  ──draft, milestone 4.x
                        └─> official C# web export  ──not scheduled
```

**Honest read on timing:** two open, unscheduled PRs still sit between us and official
support, and milestone `4.x` means "no committed release". Plan for **4.9 at the
earliest**, and do not plan work around it landing. The direction is now good; the
date is not knowable.

---

## Definition of done

We declare the web export **stable** and retire the hack when *all* of these hold:

1. A **stable** (not dev/beta/RC) official Godot release can export a C#/.NET project
   to web using **official export templates** — no patched editor.
2. The official path runs on **Linux CI**, letting us drop the `windows-latest` runner.
3. Our project exports and **boots** on it — verified by the existing
   [`smoke.mjs`](../.github/smoke/smoke.mjs) test, unchanged.
4. The runtime limitations we currently accept are either resolved or still acceptable:
   invariant globalization, no GDExtension, missing crypto BCL APIs.
5. `Godot.NET.Sdk` and the export templates come from the same official release, so
   the version-drift guard collapses to a single upstream version.

Criteria 1–3 are the hard gates. 4–5 are cleanup that follows.

---

## Risk register

| Risk | Current assessment | Mitigation |
|---|---|---|
| **Fork goes stale** | **Lower than previously assumed.** The fork tracked upstream 4.7.1 (released 2026-07-14) with a matching build on **2026-07-16** — two days — and also ships 4.8 dev snapshots. It is actively maintained, not abandoned. | `GODOT_FORK_REPO` is an input, so repointing is a one-line change. **Still do the mirror** ([`mirror-editor.yml`](../.github/workflows/mirror-editor.yml), one manual run) — maintained today ≠ available forever. |
| **Upstream release deleted/republished** | Breaks CI immediately; checksum mismatch would also fail the build. | Checksum pin catches substitution. The mirror removes the availability risk once it has run. |
| **Silent runtime feature divergence** | Real and unaddressed. Culture-sensitive formatting or crypto passes desktop tests and fails only in the browser; the smoke test catches a dead boot, not subtle breakage. | No static guard yet. Test on web explicitly via `/preview` when touching formatting or crypto. |
| **Both upstream PRs stall** | Plausible — #106125 already did. | The single toolchain file, the drift guard, the checksum pin and prompt stable bumps keep the hack maintainable indefinitely. Nothing here has a deadline. |
| **Windows runner cost** | Windows minutes bill at a premium; runs on every merge to `main` and every `/preview`. | Editor download is cached by repo+tag. If minutes get tight, gate production export to release tags. The official path runs on Linux, which removes this entirely. |
| **`/preview` trust boundary** | Owner-only, but checks out PR head with secrets in scope. | Keep it `OWNER`-only. If collaborators are ever added, run the action from the base ref instead. |

---

## Monitoring

Quarterly is the right cadence — this moves on a scale of engine releases, not weeks.
Checking more often is wasted effort; not checking means missing the switch.

**Each review (next due 2026-10-25):**

1. Check the upstream links in [Where things actually stand](#where-things-actually-stand) for state changes. #121502 → #118976 is the
   chain that matters; #70796 closing is the unambiguous signal.
2. Check the [fork's releases](https://github.com/ComplexRobot/godot-dotnet-web-export/releases)
   for a newer **stable** tag; if there is one, bump to it
   ([updating the pinned editor](./WEB_EXPORT.md#updating-the-pinned-editor)). Skip `dev`, `beta` and `rc` builds.
3. Confirm the live demo still boots (the smoke test covers this on every deploy, but
   confirm a deploy has actually run since the last review).
4. Update the upstream table, the "Last reviewed" date, and the next-review date.

Also worth a look at each **new Godot minor release's** release notes — official C#
web support would be headline news there, and 4.6 shipping LibGodot Core is exactly
the kind of change that showed up that way.

---

## Rollback

If a toolchain bump breaks the deploy, revert in this order — each step is independent:

1. **Revert the pin.** Set `GODOT_FORK_TAG` / `GODOT_TEMPLATE_VERSION` in
   [`web-toolchain.env`](../.github/web-toolchain.env) back to the previous values and
   `Godot.NET.Sdk` in the `.csproj` to match. Superseded checksums are kept in
   `editor-checksums.txt` deliberately, so a rollback needs no checksum work.
2. **Re-deploy.** Push to `main`, or promote the last-known-good deployment in the
   Vercel dashboard for an immediate fix without waiting on a Windows export.
3. The drift guard will reject a partial revert — if it fires, one of the three
   version rows was missed.
