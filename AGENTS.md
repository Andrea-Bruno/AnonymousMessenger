# AnonymousMessenger — notes for coding agents

> Read this file first. The active branch is **`maui-migration`** (default on GitHub) and it holds
> the .NET MAUI Cryptogram. **`master`** is the old Xamarin.Forms version, kept for reference only —
> do not add work there.

## What this is

Encrypted messenger with a crypto wallet. The active product is **Cryptogram**, in
`Cryptogram/`; **AnonymousWhiteLabel** is discontinued. The app is being migrated from Xamarin.Forms
to .NET MAUI (.NET 10).

## Read before you edit

| If you touch… | Read first |
|---|---|
| the migration | [MIGRATION_PLAN.md](MIGRATION_PLAN.md) |
| Cryptogram status, features, plugins | [CRYPTOGRAM_PLAN.md](CRYPTOGRAM_PLAN.md) |
| the app or the shared libraries | [README.md](README.md) |
| security | [SECURITY.md](SECURITY.md) |

## Rules

- Work on `maui-migration`, not `master`.
- The active product is Cryptogram (`Cryptogram/`); do not add new features to `AnonymousWhiteLabel`.
- Verify with `dotnet build` on the MAUI project; do not guess plugin replacements — check the
  plans and the official vendor documentation.
