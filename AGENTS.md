# Instructions for coding agents

Read [`README.md`](README.md) first: its Development section explains how to build and test.

- Run the emulator tests with `nix develop --command just connected-simlock`. It leases an Android device from Simlock, runs the tests on that device only and gives it back.
- Never call `adb`, `avdmanager` or `emulator` yourself. Other agents on the machine can be using the devices they reach.
- Real Bluetooth and AR checks still need a physical phone.
