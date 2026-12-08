# FakePlant Synthetic Persona Boundary

**December 7, 2026 snapshot review.** FakePlant 900 has guarded fixture import and collision handling in source. It is not evidence that Neon, SSO or a common runtime is deployed.

## Fixture and account distinction
The documented read-only preflight validates the adjacent Konnaxion_Worlds fixture (900 personas, 2 736 memberships, six Worlds), digests, active Worlds/releases, existing accounts and collisions. Konnaxion synthetic accounts use `is_klone=True`, `is_active=True`, unusable passwords and `can_interactive_login=False`; this differs from the Orgo disabled-account model.

## Collision guards
The V3 correction distinguishes technical WorldPersonaBridge release accounts from canonical synthetic personas. A permitted collision must map uniquely to the correct World/release, source key-derived deterministic bridge name and no interactive login. Recheck inside the transaction. Never merge/delete/rename technical bridge accounts to force success.

## Operational gates
The preflight must succeed against the actual owner database and an up-to-date backup must be confirmed before a separately authorized write. This wiki deliberately does not reproduce machine-specific live diagnostic counts or credentials. The snapshot shows source and instructions, not a successful import. No common SSO, Orgo mutation or workflow authorization follows.

## Repository evidence

- `LIRE_MOI_FAKEPLANT_BRIDGE_V3.md`
- `LIRE_MOI_FAKEPLANT_KONNAXION_900_V2.md`
- `backend/konnaxion/ethikos/management/commands/fakeplant_people.py`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
