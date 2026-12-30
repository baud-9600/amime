<img src="screenshots/icon-512.png" width="96" alt="">

# Mesh

Messages over a [MeshCore](https://meshcore.co.nz/) or [Meshtastic](https://meshtastic.org/) radio, with no towers, carrier or internet. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![Choosing a radio](screenshots/1-radios.png) | ![People](screenshots/2-people.png) | ![A conversation](screenshots/3-conversation.png) | ![A repeater](screenshots/4-repeater.png) |

## Features

- **Both kinds of radio:** MeshCore and Meshtastic, over Bluetooth.
- **Messages:** channel and direct threads.
- **Delivery:** see how far each message got, and whether it was acknowledged.
- **People:** the nodes your radio knows, with distance and direction when known.
- **Channels:** add, edit and share Meshtastic channels, also by QR code.
- **Radio settings:** set the region and other Meshtastic settings from the phone.
- **Dark mode:** a switch in Settings.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- You need a MeshCore or Meshtastic radio.
- Do not rely on it alone in an emergency.
- Nothing arrives while the app is closed. Messages wait on the radio, its queue can fill, and they are lost if it restarts.

## Install

Download [amime.apk](https://github.com/wanderwildwood/amime/releases/latest/download/amime.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

The app has no internet permission. There is no account and no server. Over the air, who can read a message depends on where it was sent, and who it is between is not encrypted. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Written from scratch on Mudita's [MMD](https://github.com/mudita/MMD). [MeshCore](https://meshcore.co.nz/) is MIT; only its protocol is implemented here. The Meshtastic protocol definitions are © Meshtastic LLC, GPL-3.0. Square's Wire runtime, Okio and ZXing are Apache-2.0.

GPL-3.0-only, see [LICENSE](LICENSE). Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
