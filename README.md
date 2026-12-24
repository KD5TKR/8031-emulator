# VCF 8031 emulator and demos

A browser emulator for the base board of the VCF Southwest 8031 kit computer
([channelmaniac/VCF_8031](https://github.com/channelmaniac/VCF_8031)), plus BASIC-52 demo programs.

## Run it

1. Download `BASIC-51_1_2a.bin` from the kit's
   [Software folder](https://github.com/channelmaniac/VCF_8031/tree/main/Software). It is not included here.
2. Open `index.html` in a browser and load that file.
3. Click the terminal and press space.

## Demos

| File | What it does |
|---|---|
| life1d.bas | One-dimensional Life |
| sierpinski.bas | Sierpinski triangle (rule 90) |
| mandelbrot.bas | Mandelbrot set (slow) |
| maze.bas | Endless scrolling maze |
| sinewave.bas | Scrolling sine waves |
| lander.bas | Lunar lander |
| primes.bas | Sieve of Eratosthenes in external RAM |
| scanner.bas | Larson scanner on Port 1 |
| reaction.bas | Reaction timer using INT1 |
| machine-code.bas | BASIC and machine code compared |

## Limits

Base board only: no CamelForth expansion or EPROM programming. Timing has not been
compared with real hardware. On a real board, LEDs wired from +5V light when a bit is 0.

## Credits

- Kit design: Raymond Jett, Arcadecomponents.com
- `life1d.bas` is adapted from [1DLIFE.BAS](https://github.com/Nakazoto/CenturionComputer)
  by Dave Lovett (Usagi Electric), using [Jon Millen's rules](https://jonmillen.com/1dlife/index.html)
- Emulator and other demos written with help from Claude

## License

MIT, see `LICENSE`. It does not cover the BASIC-52 ROM (not included) or the
original program that `life1d.bas` is adapted from.
