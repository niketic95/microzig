# Examples for SiLabs port

All examples:

| Example                          | Description                |
| -------------------------------- |--------------------------- |
| [GPIO input](src/gpio_input.zig) | Button press               |

## Flashing

You can flash using [pyOCD](https://pyocd.io/) with a [MCXA CMSIS pack](https://www.keil.arm.com/packs/), e.g.:

```sh
zig build -Dexample=gpio_input -Doptimize=ReleaseSmall
pyocd flash ./zig-out/firmware/gpio_input.elf 
```
