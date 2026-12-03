# Credits

## Keyboard sounds

Switches does not record its own sounds. The themes in `Switches/Resources/Themes/` (and the
landing page samples in `docs/audio/`) are converted from the raw packs in `Sounds/` by
`scripts/convert_sounds.swift`: resampled to 48 kHz mono, lightly trimmed and
peak-normalized. Where a pack has no key-up sounds, they are derived from the key-down ones.

### Cherry MX packs (from Mechvibes)

| Theme | Original pack name | Mechvibes pack ID |
| --- | --- | --- |
| Cherry MX Black ABS | CherryMX Black - ABS keycaps | `sound-pack-1200000000001` |
| Cherry MX Black PBT | CherryMX Black - PBT keycaps | `sound-pack-1200000000002` |
| Cherry MX Blue ABS | CherryMX Blue - ABS keycaps | `sound-pack-1200000000003` |
| Cherry MX Blue PBT | CherryMX Blue - PBT keycaps | `sound-pack-1200000000004` |
| Cherry MX Brown ABS | CherryMX Brown - ABS keycaps | `sound-pack-1200000000005` |
| Cherry MX Brown PBT | CherryMX Brown - PBT keycaps | `sound-pack-1200000000006` |
| Cherry MX Red ABS | CherryMX Red - ABS keycaps | `sound-pack-1200000000007` |
| Cherry MX Red PBT | CherryMX Red - PBT keycaps | `sound-pack-1200000000008` |

These are the packs that come pre-installed with
[Mechvibes](https://github.com/hainguyents13/mechvibes) by Hải Nguyễn, which is released
under the MIT License:

```
MIT License

Copyright (c) 2026 Hải Nguyễn

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Cardboard and Milky Yellow

These recordings come from [Klack](https://tryklack.com), a macOS app that plays
per-key mechanical keyboard sounds. They use its per-key layout
(`{keyID}-down.wav` / `{keyID}-up.wav`, numbered by libuiohook key codes).

| Theme | Switch | Source |
| --- | --- | --- |
| Cardboard | Flurples Cardboard | [Klack](https://tryklack.com) |
| Milky Yellow | Gateron Milky Yellow | [Klack](https://tryklack.com) |

All rights to these recordings belong to their owners. They are not covered by this
project's license.
