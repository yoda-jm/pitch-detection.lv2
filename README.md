# pitch-detection.lv2

An [LV2](https://lv2plug.in/) audio plugin that finds the pitch of a voice or an instrument, using
the pitch detector of [Performous](https://github.com/performous/performous). It also shifts the
sound to the nearest semitone.

A small experiment from 2014, not maintained.

## Ports

| Port | Kind | What it carries |
|---|---|---|
| In | audio input | the sound to analyse |
| Out | audio output | the sound shifted to the nearest semitone, or unchanged when no pitch is found |
| Detected | control output | 1 when a pitch is found, else 0 |
| Difference | control output | distance to the nearest note, from -0.5 to 0.5 semitone |
| Frequency | control output | the pitch, in Hz |
| Detected note | control output | the note, from C to B |

## Build

You need g++, `pkg-config` and the LV2 development files (`lv2-dev` on Debian and Ubuntu).

```bash
make
```

Then copy `manifest.ttl`, `pitch-detection.ttl` and `pitch-detection.so` into a folder such as
`~/.lv2/pitch-detection.lv2/`, where LV2 hosts look for plugins.

## License

See [LICENSE](LICENSE).
