# HA Desktop compatibility catalog

This public repository is the delivery shell for signed compatibility metadata
and separately released, reviewed artifacts. It is **not operational yet**:
the consumer endpoints do not contain signed trust metadata or a signed
catalog. The desktop must continue using its verified bundled fallback.

## Consumer endpoints

- Trust metadata: <https://lxeest.github.io/ha-desktop-compatibility-catalog/trust/v1/metadata.json>
- macOS ARM64 catalog: <https://lxeest.github.io/ha-desktop-compatibility-catalog/catalog/v1/darwin-aarch64.json>
- Immutable payloads: GitHub Release assets named and addressed by the exact
  HTTPS URL, byte size, and SHA-256 in a signed catalog entry.

## Repository policy

Only public keys, schemas, source provenance, license reviews, reproducible
build records, and non-secret validation tooling belong in Git. Never add
private keys, passphrases, user data, Home Assistant Core wheels, or unreviewed
binary artifacts. CI has no signing credentials and validates proposed public
inputs only. Catalog and trust envelopes are published only after offline
signing by the approved owner-controlled procedure.

Native libraries require architecture/ABI validation, complete provenance,
redistribution approval, and the artifact-specific Apple signature and Team ID
policy enforced by HA Desktop. Catalog signatures do not replace those checks.
Managed executables use the separate signed-catalog, hash, provenance, license,
code-signature, and executable-integrity policy.

The proposed root trust quorum is 2-of-3 Ed25519 keys held encrypted and
offline, with passphrases held separately. Private keys never enter this
repository, GitHub Actions, Releases, chat, or the application. Root
fingerprints and the bootstrap trust file must be approved and provisioned
through an independent trusted channel before the endpoint is activated.

## Current state

Repository/site deployment is a hosting shell only. No production root key,
catalog signer, signed metadata, or artifact publication is configured. Do not
interpret the Pages site being reachable as authenticated catalog readiness.
