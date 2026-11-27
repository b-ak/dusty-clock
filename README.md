## dusty-clock

A hand-soldered 7-segment clock that has run open and dusty for over six years.

![The clock](./v1/schematics/preview.jpg)

The board was designed in Eagle, sent for fab in May 2018, and assembled by hand. Two of them have been running in the house ever since: bare boards with no enclosure, collecting dust, and never once failing. An Arduino Nano drives four 1" displays through a single 74HC595 shift register, and a DS3231 RTC with a coin cell keeps the time through power cuts.

The one thing it couldn't do was let anyone set the time without plugging it into a computer and reflashing it. Now it can: a small Bluetooth module on the back of the board, and one tap on a web page sets the clock to the phone's time.

**Sync page:** [https://b-ak.github.io/dusty-clock/](https://b-ak.github.io/dusty-clock/)

## What's here

| Folder | Contents |
|---|---|
| [`v1/`](./v1/) | The original Nano board: Eagle schematic and board, Gerbers, Arduino sketches, build guide and the Bluetooth add-on |
| [`web/`](./web/) | The sync page: one HTML file, published to GitHub Pages |
| [`docs/`](./docs/) | How the Bluetooth time sync works, and its protocol |

A v2 based on the Raspberry Pi Pico W is in design and will go in `v2/`.

## Setting the time

1. Open the [sync page](https://b-ak.github.io/dusty-clock/) in Chrome on Android or desktop, or in Bluefy on iPhone.
2. Tap **Sync clock to this time** and pick the clock from the list.

The page reads the phone's own clock and sends it over Bluetooth; the clock writes it into the RTC and confirms. GitHub only hosts the page; it never talks to the clock. The details, with a sequence diagram, are in [docs/ble-time-sync.md](./docs/ble-time-sync.md).

To add Bluetooth to a v1 board, see [Setting the time over Bluetooth](./v1/README.md#setting-the-time-over-bluetooth).

## Credits

[Credits to korolg for the idea and the original code](http://fritzing.org/projects/7-segment-led-clock-with-multiplexing).
