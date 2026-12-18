# StreetGo updates

This public repository distributes signed, cumulative application patches for StreetGo 1.0.1 (build 10001) on Apple Silicon and Windows x64. It contains no standalone installer.

The desktop client checks manifest.json at startup and every five minutes. It verifies the Ed25519 signature against a pinned public key, then verifies the size and SHA-256 digest of the compressed patch and each reconstructed file. A newer build is activated after the current interaction ends. If first startup fails, the previous version is selected at the next launch.

## Build 10002

Displays the active build in the window title and includes available daemon traceback locations in the robot status for Errno 22 on Windows.

## Build 10003

Adds a Check for updates button to the StreetGo header with build number, availability and restart status.
