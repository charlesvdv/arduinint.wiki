## Pre-launch

Before running arduinint, you should first check if every dependencies are correctly installed. The dependencies are:
- [jansson](https://github.com/akheron/jansson)
- [meson](https://github.com/mesonbuild/meson)
- [ninja](https://github.com/ninja-build/ninja)
- [cmocka](https://cmocka.org/) for testing only.

## Fast launch

Launching the interpreter is really easy. It's just a single command.
```bash
./arduinint interpret --config /path/to/your/config.json /path/to/your/inofile.ino
```

## Test
To test arduinint it's also very easy:
```bash
./arduinint test
```