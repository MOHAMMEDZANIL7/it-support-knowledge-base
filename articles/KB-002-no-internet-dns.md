# KB-002: No internet or DNS errors

**Symptoms:** The browser says "This site can't be reached" or "DNS_PROBE_FINISHED_NO_INTERNET".

**Probable causes:** Loose cable or Wi-Fi off, no valid IP address, DNS server failure, or a router outage.

## Diagnostic steps

1. Check the cable, Wi-Fi, and airplane mode.
2. Run `ipconfig`. An address starting with 169.254 means no valid IP.
3. Run `ping 8.8.8.8`, then `ping google.com`. If only the name fails, DNS is the problem.

## Fixes

1. Toggle Wi-Fi or reseat the cable.
2. Run `ipconfig /release`, then `ipconfig /renew`.
3. Run `ipconfig /flushdns`.
4. Set DNS to 8.8.8.8 as a test. If every device is offline, restart the router.

## Verification

`ping google.com` replies and websites load.

## Troubleshooting flow

Check cable and Wi-Fi → Run ipconfig: valid IP? → Ping 8.8.8.8, then a name → Renew IP and flush DNS → Websites load again
