# NarraID transparency checkpoints

Public mirror of NarraID's audit-log transparency checkpoints (ADR-0038
capability 3). Each `checkpoint-<n>.jws` is a compact JWS, signed with
NarraID's OIDC key, committing to a contiguous range of the substrate's
append-only audit log via an RFC 6962 Merkle root, chained to the previous
checkpoint.

Verify any checkpoint against the live substrate and its JWKS:

- Feed: https://api.narranetwork.com/v1/transparency/checkpoints
- Keys: https://api.narranetwork.com/.well-known/jwks.json
- Inclusion proofs: https://api.narranetwork.com/v1/transparency/proof?leaf_id=...
- Spec: https://github.com/lamgroup-ltd/narraid/blob/main/docs/security/transparency-anchoring.md

Once a checkpoint is published here, silently rewriting any covered audit
row breaks the recomputed root, and dropping a checkpoint breaks the
prev_root chain. That is the point: the operator's hands are bound in
public.
