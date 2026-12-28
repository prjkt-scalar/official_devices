# Official devices

<!-- devices -->
| Device | Codename | Maintainer | Last build |
|---|---|---|---|
| itel RS4 | S666LN | [putraaxzy](https://github.com/putraaxzy) | [2026-12-28](changelogs/S666LN.md) |
| Infinix Hot 50 4G | X6882 | [jvaswb](https://github.com/jvaswb) | - |
<!-- /devices -->

## Adding a device

Calls, data, Wi-Fi, audio and camera must work with SELinux enforcing, and the kernel source must be
public.

Add `devices/<codename>.json`, where `telegram` is optional:
```json
{
  "name": "Device name",
  "maintainer": "Your name",
  "github": "https://github.com/you",
  "telegram": "https://t.me/you"
}
```
and `builds/<codename>.json` with `[]`. Run `./release.py` and open a pull request.

## Releasing a build

Set this in `scalar_<codename>.mk` and put your signing keys in `vendor/scalar-priv/keys`, otherwise
the build is unofficial:
```
SCALAR_BUILD_TYPE := OFFICIAL
```
Try the zip on your device, then release it:
```
./release.py Scalar-*.zip -c changes.txt
```
Push the result to send the update to users. GitHub refuses zips of 2 GiB or more.
