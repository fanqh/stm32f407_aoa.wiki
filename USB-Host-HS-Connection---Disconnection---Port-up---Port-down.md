Not sure if HOST FS has the same problem.

The original code (cube fm version v1.3) disables DISCINT in CONNECT handler and re-enable it in PORT DOWN handler. This will block disconnect event until port down. DISCINT mask could be deferred to PORT UP handler, but this is not a thorough solution, there are other problems:

1. connect debouncing

When connect, there may be spurious CONNECT/DISCONNECT interrupts. The lost of first CONNECT interrupt has never been observed (that is a DISCINT arrives before CONNECT), but lost of sequential DISINT may happen.

2. port down, disconnect, connect debouncing


3. resetting








