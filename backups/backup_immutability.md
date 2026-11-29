# Immutable Backup Storage

## Purpose
Immutable backups help protect recovery copies from accidental deletion, unauthorized changes, and ransomware.

## Key Concepts
- **Immutability:** Data cannot be modified or deleted during a defined protection period.
- **Retention lock:** A storage control that enforces a retention period.
- **Separate administration:** Backup storage permissions are separated from ordinary production administration.

## Design Principles
1. Enable immutability or object-lock capabilities where supported.
2. Apply retention periods that match business and regulatory requirements.
3. Restrict who can change retention settings.
4. Use separate identities for backup creation and backup administration.
5. Monitor attempts to delete, overwrite, or alter protected backups.
6. Test recovery using the protected copies.

## Operational Controls
Use multi-factor authentication for privileged access, review permissions regularly, and keep audit logs for retention-policy changes.

## Risks and Trade-offs
Immutable storage can increase storage costs and may prevent early deletion. Configure retention carefully and validate the selected mode before applying it to production data.

## Verification
Periodically confirm that protected objects remain available for the intended retention period and that authorized restore operations still work.
