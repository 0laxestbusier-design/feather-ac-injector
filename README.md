# Feather AC Test Payload

Test payload DLL for Feather Minecraft anticheat detection testing.

**Not a cheat distribution repo** — internal security testing only.

## Release

The injector downloads:

```
https://github.com/KinditMc/feather-ac-injector/releases/download/v1.0.0/payload.dll
```

## Files

- `payload.dll` — x64 test payload for injection detection

## Publishing

1. Create a new public GitHub repo named `feather-ac-injector`
2. Upload this folder (without the DLL in git history if you prefer — use Releases only)
3. Create release **v1.0.0** and attach `payload.dll` as a release asset

Or run `publish_github.bat` from the parent folder.
