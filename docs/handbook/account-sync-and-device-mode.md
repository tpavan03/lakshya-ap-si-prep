# Separate account sync from device-only progress

The app can hold progress locally, and configured deployments also support a signed-in cloud account. The current account owner matters: a local cache from one candidate must not be uploaded into another candidate's history just because both use the same browser.

During sign-in, the sync layer hydrates the account state before allowing ordinary uploads. Writes are serialized and guarded against stale account generations. If a network request finishes after an account switch, its old ownership must not be treated as current.

Read the visible sync status before relying on another device to contain the latest attempt. Keep a JSON export before recovery work or browser cleanup. Device-only use is useful for exploration, but it is not evidence of a completed cloud backup. Never place a Supabase service-role credential in browser configuration to work around an account error.

## Implementation references

- [src/hooks/useCloudSync.ts](../../src/hooks/useCloudSync.ts)
- [src/hooks/cloudSyncPolicy.ts](../../src/hooks/cloudSyncPolicy.ts)
- [README.md](../../README.md)
