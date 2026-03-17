<p align="center">
  <img src="doc/logo.png" alt="spank logo" width="200">
</p>

# spank (ariacodez edition)

Slap your MacBook, it yells back. But now with **significantly worse** audio choices.

> Fork of [taigrr/spank](https://github.com/taigrr/spank) — the original genius. We just made it unhinged.

This is what happens when you give a software engineer sudo access and a folder full of meme sounds at 2am. Your MacBook now has feelings, and most of them are inappropriate.

## What does it do?

You physically **slap your laptop** and it plays sounds. That's it. That's the app. Your $3000 machine is now a soundboard with anger issues.

Uses the Apple Silicon accelerometer to detect impacts. Single binary, no dependencies, no dignity.

## The Modes

```bash
# Pain mode (default) — your laptop says "ow!" like a normal victim
sudo spank

# Sexy mode — escalating moans based on slap frequency. Yes, really.
# The harder and faster you go, the more... enthusiastic it gets. 60 levels.
sudo spank --sexy

# Sexy Only mode — cycles through moans sequentially.
# Perfect for when you want to traumatize your coworkers one slap at a time.
sudo spank --sexy-only

# Fah mode — cycles through "fah", chewbacca roar, "bruh",
# "daddy chill", and other sounds your therapist will hear about.
sudo spank --fah

# Halo mode — Master Chief didn't die for this
sudo spank --halo

# Custom mode — bring your own bad decisions
sudo spank --custom /path/to/mp3s
```

### Sexy Only Soundboard

| Slap # | Sound |
|--------|-------|
| 1 | Feminine moan |
| 2 | Fear moan |
| 3 | Moan 2 |
| 4 | Moan 3 |
| 5 | Moan |
| 6 | *loops back to 1, obviously* |

### Fah Soundboard

| Slap # | Sound |
|--------|-------|
| 1 | ALLAHU AKBAR |
| 2 | BRUH |
| 3 | Chewbacca |
| 4 | Daddy chill |
| 5 | FAHHHHH |
| 6 | HA HA GAY |
| 7 | *loops back, the cycle of chaos continues* |

Both `--sexy-only` and `--fah` cycle through sounds **sequentially** so you get the full experience every time. No skips. No mercy.

## Requirements

- macOS on Apple Silicon (M2+)
- `sudo` (for accelerometer access)
- Go 1.26+ (if building from source)
- A complete lack of shame

## Install

```bash
git clone https://github.com/AKCodez/spank.git
cd spank
go build -o spank .
sudo ./spank --fah   # and immediately regret your life choices
```

## Extra Flags

```bash
# Fast mode — faster polling, shorter cooldown, more chaos per second
sudo spank --fast
sudo spank --fah --fast   # speedrun your HR meeting

# Adjust sensitivity (lower = more sensitive)
sudo spank --min-amplitude 0.1   # a gentle breeze triggers it
sudo spank --min-amplitude 0.4   # you gotta MEAN it

# Cooldown between sounds in ms (default: 750)
sudo spank --cooldown 200   # machine gun mode

# Playback speed
sudo spank --speed 0.5   # slow and haunting
sudo spank --speed 2.0   # chipmunk mode
sudo spank --fah --speed 0.3   # chewbacca in slow motion is genuinely terrifying

# Volume scaling — harder slaps = louder sounds
sudo spank --volume-scaling
```

## How it works

1. Reads raw accelerometer data via IOKit HID (Apple SPU sensor)
2. Runs vibration detection (STA/LTA, CUSUM, kurtosis, peak/MAD) — yes this is real signal processing for a meme app
3. When a slap is detected, plays the next sound in the cycle (or a random/escalating one depending on mode)
4. 750ms cooldown so your laptop can catch its breath
5. You question your career choices

## WARNING

Do **NOT** run `sudo spank --sexy-only` in:
- Lecture halls
- Libraries
- Job interviews
- Anywhere near your parents
- Open office plans (actually... maybe)

Do **NOT** run `sudo spank --fah` in:
- Airports (seriously)
- Any public space with security
- Family gatherings (unless you want to be disowned)

## Credits

- Original [spank](https://github.com/taigrr/spank) by [@taigrr](https://github.com/taigrr) — absolute legend
- Sensor code from [olvvier/apple-silicon-accelerometer](https://github.com/olvvier/apple-silicon-accelerometer)
- Questionable audio choices by [@ariacodez](https://instagram.com/ariacodez)
- Built with zero regrets and full sudo access

## License

MIT — do whatever you want, we already have.

---

*Follow [@ariacodez](https://instagram.com/ariacodez) on Instagram for more things that should not exist.*
