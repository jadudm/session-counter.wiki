## Capture (Main) Loop

1. Observe wifi devices for 45 seconds of every minute.
1. Store MAC addresses in a memory-only DB.
1. Every 10 minutes, consolidate.

## Consolidation
1. For each MAC address, count how many times it appears
1. If it appears in 9/10:
    * Report to DB: library id, local timestamp, first three bytes of MAC, OUI, count