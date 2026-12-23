# XT5 scanner

A single-page OBD-II reader for a 2021 Cadillac XT5. It runs in Chrome or Edge and talks to an ELM327-compatible adapter over Bluetooth LE (Web Bluetooth), or classic Bluetooth or USB (Web Serial). Classic Bluetooth on Android needs Chrome 138 or later.

It reads stored, pending and permanent codes, freeze frame, self-tests, sensors, odometer and some GM readings. It has no write commands except clearing codes, which needs two confirmations and the engine off. Data stays on the device.

## Status

Tested against recorded responses from real GM vehicles, a built-in demo car and an independent ELM327 simulator. Not yet tested on a real 2021 XT5. GM readings (service 22) are confirmed only on other model years.

## Credits and licences

- Connection approach adapted from [paulpessoa/elm327-scanner](https://github.com/paulpessoa/elm327-scanner), MIT, copyright (c) 2026 Paul Pessoa.
- Code descriptions written for this project.
- GM reading definitions from [OBDb/Cadillac-XT5](https://github.com/OBDb/Cadillac-XT5), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), selected and reformatted. That portion stays under CC BY-SA 4.0. OBDb asks anyone shipping a product with its data to email obdb@clutch.engineering first.

Not affiliated with General Motors or Cadillac.
