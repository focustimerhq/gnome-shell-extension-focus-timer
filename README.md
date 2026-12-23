# Focus Timer GNOME Shell Extension

[Focus Timer][website] (formerly gnome-pomodoro) is a time-management app built around the [Pomodoro Technique][pomodoro-technique]. It stays out of your way while you work, asks for little interaction, and helps you step away from the computer when it's time for a break. Short focus intervals make it easier to get started, and regular breaks keep your mind fresh throughout the day.

**Extension Features:**

* **Top bar indicator** to quickly start, pause, and control your timer
* **Notifications** showing a live countdown of your session
* **Screen overlay** active during breaks, designed to be easy to dismiss
* **Automatic Do-Not-Disturb mode** to reduce interruptions while you focus
* **Lock screen widget** to check your timer without having to unlock

<br/>

> [!NOTE]
> This extension requires the [Focus Timer app][focus-timer] to be installed on your system.

<br/>

## Screenshots

<p align="center">
  <img alt="Indicator" src="https://focustimerhq.github.io/assets/screenshots/1.1/gnome-shell-indicator.png" width="800" height="450"/>
  <br/>
  <img alt="Notifications" src="https://focustimerhq.github.io/assets/screenshots/1.1/gnome-shell-announcement.png" width="800" height="450"/>
  <br/>
  <img alt="Screen overlay" src="https://focustimerhq.github.io/assets/screenshots/1.1/gnome-shell-screen-overlay.png" width="800" height="450"/>
  <br/>
  <img alt="Lock screen widget" src="https://focustimerhq.github.io/assets/screenshots/1.1/gnome-shell-lock-screen.png" width="800" height="450"/>
  <br/>
  <img alt="Preferences" src="https://focustimerhq.github.io/assets/screenshots/1.1/gnome-shell-extension-preferences.png"/>
  <br/>
</p>

## Installation

This extension is compatible with GNOME Shell 48+.

### From extensions.gnome.org

<p align="center" dir="auto">
  <a href="https://extensions.gnome.org/extension/9769/focus-timer/" rel="nofollow"><picture><img width="228" height="106" alt="get-it-on-ego" src="https://github.com/user-attachments/assets/23928fa3-5a5e-43ac-80fc-486689a00f97" /></picture></a>
</p>

### From .zip bundle

To install the latest extension run:
```bash
curl -L -O https://github.com/focustimerhq/gnome-shell-extension-focus-timer/releases/latest/download/focus-timer@focustimerhq.github.io.zip
gnome-extensions install --force focus-timer@focustimerhq.github.io.zip
```

which downloads `focus-timer@focustimerhq.github.io.zip` attached to the [latest release](https://github.com/focustimerhq/gnome-shell-extension-focus-timer/releases/latest) on GitHub, and properly unpacks it into `~/.local/share/gnome-shell/extensions/`.

Log out for GNOME Shell to detect the extension or to apply updates.

Enable it through Preferences → Integrations panel, using [Extensions app](https://flathub.org/apps/org.gnome.Extensions), or via commandline:
```bash
gnome-extensions enable focus-timer@focustimerhq.github.io
```

The indicator should show up while the Focus Timer app is running. If you don't see it, check [Troubleshooting](CONTRIBUTING.md#troubleshooting) section.

### Building from source

Clone the repository:
```bash
git clone https://github.com/focustimerhq/gnome-shell-extension-focus-timer.git
cd gnome-shell-extension-focus-timer
```

Build and install:
```bash
meson setup build --prefix=~/.local
ninja -C build
ninja -C build install
```

Log out for GNOME Shell to detect the extension or to apply updates.

Enable it through Preferences → Integrations panel, using [Extensions app](https://flathub.org/apps/org.gnome.Extensions), or via commandline:
```bash
gnome-extensions enable focus-timer@focustimerhq.github.io
```

The indicator should show up while the Focus Timer app is running. If you don't see it, check [Troubleshooting](CONTRIBUTING.md#troubleshooting) section.

## Support & Feedback

* **Issues & Bug Reports:** Check the [Troubleshooting](CONTRIBUTING.md#troubleshooting) on how to check logs. Report it on our [issue tracker](https://github.com/focustimerhq/gnome-shell-extension-focus-timer/issues).
* **Feature Requests:** Open a feature request on [GitHub](https://github.com/focustimerhq/gnome-shell-extension-focus-timer/issues).
* **Questions & Discussions:** Join our [Discussions page](https://github.com/focustimerhq/FocusTimer/discussions) for help and general chat.
* **Reviews:** If you enjoy the extension, please consider leaving a review on [GNOME Extensions][extension].

## Contributing

We welcome contributions! Please refer to [CONTRIBUTING.md](CONTRIBUTING.md) for details on setting up your development environment, coding guidelines, and translation instructions.

## Donations ❤️

Thanks for using Focus Timer! If you'd like to support its development, head over to [Ko-Fi](https://ko-fi.com/kamilprusko), [GitHub Sponsors](https://github.com/sponsors/kamilprusko), [Liberapay](https://liberapay.com/kamilprusko), or [PayPal](https://www.paypal.me/kamilprusko).

## License

This software is licensed under the [GPL 3](/COPYING).

*This project is not affiliated with, authorized by, sponsored by, or otherwise approved by GNOME Foundation and/or the Pomodoro Technique®. The GNOME logo and GNOME name are registered trademarks or trademarks of GNOME Foundation in the United States or other countries. The Pomodoro Technique® and Pomodoro™ are registered trademarks of Francesco Cirillo.*

[pomodoro-technique]: https://en.wikipedia.org/wiki/Pomodoro_Technique
[website]: https://focustimerhq.github.io/
[focus-timer]: https://github.com/focustimerhq/FocusTimer
[extension]: https://extensions.gnome.org/extension/9769/focus-timer/
