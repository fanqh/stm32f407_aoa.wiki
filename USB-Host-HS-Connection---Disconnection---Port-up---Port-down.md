Not sure if HOST/FS has the same problem.

There are 2 problems:

1. connect debouncing;
2. port down disconnect/connect debouncing;

The original code (cube fm version v1.3) disables DISCINT in CONNECT handler and re-enable it in PORT DOWN handler. This will block disconnect event until port down.


