# KB-004: Outlook not syncing

**Symptoms:** New email does not arrive, sent items stay in the Outbox, and the status bar says "Disconnected".

**Probable causes:** No internet, Work Offline turned on, a stuck Outbox item, a corrupted profile, or a full mailbox.

## Diagnostic steps

1. Confirm internet works.
2. Open Outlook on the web. If it works there, the problem is local.
3. Check the Send/Receive tab for Work Offline and the Outbox for stuck items.

## Fixes

1. Turn off Work Offline.
2. Delete or move the stuck Outbox item, then restart Outlook.
3. Start in safe mode (`outlook.exe /safe`) to rule out add-ins.
4. Create a new Outlook profile and re-add the account.

## Verification

The status bar shows "Connected" and a test email sends and arrives.

## Troubleshooting flow

Check internet access → Turn off Work Offline → Clear Outbox and restart → Safe mode, new profile → Status shows Connected
