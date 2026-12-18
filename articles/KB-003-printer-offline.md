# KB-003: Printer shows offline

**Symptoms:** The printer appears as "Offline" and print jobs stay in the queue.

**Probable causes:** Printer off or asleep, network or USB disconnected, changed IP address, or a stuck Print Spooler.

## Diagnostic steps

1. Check the printer is on and shows no error on its display.
2. Check the network cable, Wi-Fi, or USB connection.
3. Ping the printer's IP address.

## Fixes

1. Power cycle the printer.
2. Untick "Use Printer Offline" in the queue's Printer menu.
3. Run `net stop spooler`, delete the files in `C:\Windows\System32\spool\PRINTERS`, then run `net start spooler`.
4. Remove and re-add the printer if its port or IP changed.

## Verification

Status shows "Ready" and a test page prints.

## Troubleshooting flow

Check power and display → Check cable, Wi-Fi, ping IP → Clear queue, reset spooler → Re-add the printer → Test page prints
