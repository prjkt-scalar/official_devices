# Official devices

<!-- devices -->
| Device | Codename | Maintainer | Last build |
|---|---|---|---|
| itel RS4 | S666LN | [putraaxzy](https://github.com/putraaxzy) | [2026-12-28](changelogs/S666LN.md) |
| Infinix Hot 50 4G | X6882 | [jvaswb](https://github.com/jvaswb) | [2026-12-30](changelogs/X6882.md) |
<!-- /devices -->

## Minimum requirements

> [!IMPORTANT]
> **We cannot provide a build server.** Rent a server or bring your own PC. Being accepted does
> not change that, so please don't ask.

You:
- own the phone and test every build on it before you release it. No blind builds.
- have your own way to build Scalar, and have released an unofficial build of it for your phone.
- know git, can read a logcat and can fix most bugs of your phone yourself.
- answer on Telegram and release updates regularly. A phone that is no longer maintained can lose its
  official status.

Your phone:
- Calls, including emergency calls, and mobile data work.
- Wi-Fi works.
- Audio works in calls, on the speaker and in media.
- The front camera and the main rear camera work for photos and video.
- SELinux is enforcing.
- Anything else that works on the stock ROM, such as Bluetooth, GPS, NFC, the fingerprint sensor and
  the other sensors, works too or is listed as a known bug.

Your sources:
- The device tree, the vendor tree and the kernel source are public.
- Every commit keeps its original author.
- Builds are signed with your own private keys, never with the public test keys.

## No weird tweaks

Your device tree makes the phone work. It is not a place for a "gaming mode" you found on Telegram.

Do not ship:
- overclocked or undervolted CPUs, GPUs, displays or chargers.
- thermal limits that are removed or raised past what the stock ROM allows.
- placebo: `build.prop` "boosters", RAM cleaners, init scripts full of magic numbers.
- a rooted kernel. No KernelSU, APatch, Magisk or anything like them in an official build.
- your own fingerprint or model spoofing. Leave that to the ROM.

Tuning is fine when it fixes a real problem of your phone. Say what it fixes in the commit, measure it
before and after, and put it in the changelog. "Feels smoother" is not a measurement.

Not sure if it is weird? Ask first.

## AI is fine, full clanker is not

It is the AI era. Use it or don't, we don't care. A good commit is a good commit. What we don't want
is a maintainer who is just a USB cable between a chatbot and `git push`.

| Cool | Full clanker |
|---|---|
| Asking AI what a denial in the logcat means | Pasting 400 lines of sepolicy you never read |
| Letting it draft a patch, then testing it on your phone | "It compiles, ship it" |
| Using it to find the commit you need, then cherry-picking it | Letting it rewrite that commit under your name |
| Translating your reply to a user | Letting a bot argue with your users |
| "I don't know yet, I'll check" | "Great question! Here are 7 possible causes" |

House rules:
- **You push it, you own it.** The clanker does not get the bug reports, you do.
- **Explain it or drop it.** We can ask about any commit. "The AI said so" is not an answer.
- **No logcat, no fix.** A confident guess is still a guess.
- **Boot it before you ship it.** Users' phones are not your CI.
- **Don't let a clanker write your application or answer your users.** We want to talk to you.
- **Never feed it your signing keys.** Not even once, not even "just to debug".

## Adding a device

First [apply as a maintainer](https://github.com/prjkt-scalar/official_devices/issues/new?template=maintainer.yml).
Do the rest once you are accepted.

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
