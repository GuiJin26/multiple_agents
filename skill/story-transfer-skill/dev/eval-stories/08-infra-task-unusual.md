# Scheduled Signing Key Rotation

As a platform operator, I want the service signing keys to rotate on a fixed schedule so that a leaked key has a limited useful lifetime.

The signing service should generate a new active key at the configured rotation interval, keep the previous key available for verification during a configurable overlap window, and retire keys that have been inactive longer than that window. Rotation should be recorded in the audit log with the key identifier and activation time, and a failed rotation should alert the on-call operator without taking signing offline.

## Acceptance Criteria

- Given the configured rotation interval has elapsed, when rotation runs, then a new active key is generated, the previous key remains available for verification for the configured overlap window, and the audit log records the new key identifier and activation time.
- Given a rotation attempt fails, when the failure occurs, then the on-call operator is alerted and the existing active key continues to sign and verify without interruption.

