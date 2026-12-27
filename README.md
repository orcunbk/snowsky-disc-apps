# SNOWSKY DISC · English collection

Ten standalone apps and games for the round 360 × 360 SNOWSKY DISC. An optional Sunday-first calendar can be installed alongside the Monday-first version.

![The nine launcher icons](images/disc-nine.png)

**[Download all ten apps](https://github.com/orcunbk/snowsky-disc-apps/releases/download/v1.1.0/DISC-English.zip)** · [Sunday-first calendar](https://github.com/orcunbk/snowsky-disc-apps/releases/download/v1.1.0/Calendar-Sunday-English.zip) · [SHA-256 checksums](https://github.com/orcunbk/snowsky-disc-apps/releases/download/v1.1.0/SHA256SUMS.txt)

## Install

1. Extract the ZIP and choose the app folders you want.
2. Back up existing app folders and copy each complete folder into **apps** at the root of your microSD card. A typical path is **apps/memory/app.json**.
3. Insert the card and start the DISC. Open **File browser**, navigate to each app folder, tap **app.json** and confirm installation.
4. Keep the files on the card. Tap × to leave an app. In the two arcade games swipe right from the far left edge during play.

Use firmware with third-party app support. See the [DISC SDK installation guide](https://github.com/GoldMinerFangFish/snowsky_disc_third_party_application/blob/main/README.en.md). This repository contains compiled MIPS apps and illustrative previews.

## Everyday apps

| App | What you can do |
| --- | --- |
| [Timer](apps/timer) | Use a countdown, stopwatch and four alarm slots with weekday selection, shuffle music, a chime and five-minute snooze. |
| [Pomodoro](apps/pomodoro) | Alternate focus sessions with short and long breaks. Resume a saved session. |
| [Calendar](apps/calendar) | Browse months and return to today. Weeks start on Monday. |
| [AirPlay](apps/dalga) | Stream local music to a compatible Wi-Fi receiver. See [setup and screenshots](#airplay). |
| [Weather](apps/weather) | Find a location and check current conditions and the seven-day forecast over Wi-Fi. |
| [Breathe](apps/nefes) | Follow paced breathing, meditation and body scans with optional ocean, rain, storm or bell audio. |

### AirPlay

![Device picker, music library and playback with sample data](images/airplay.png)

[Download AirPlay only](https://github.com/orcunbk/snowsky-disc-apps/releases/download/v1.1.0/AirPlay-English.zip) · [Source and build notes](https://github.com/orcunbk/snowsky-disc-apps/releases/download/v1.1.0/AirPlay-English-source.zip)

Connect the DISC and speaker to the same Wi-Fi network with local discovery enabled. Select a receiver, then browse albums, artists or songs from the DISC music library. Run the system music scan first if tracks are missing. Use Shuffle All to play the library in random order.

Tap the lower-left AirPlay icon or the receiver name during playback to switch speakers. Switching stops playback. The outer ring shows track progress. The volume bar controls the receiver. The display turns off after 30 seconds of inactivity. Press the power button briefly to wake it.

Discovery does not guarantee playback. Receivers requiring a PIN or password cannot be paired. This independent app uses [Saundo](https://github.com/4202217/saundo) under GPLv3 and is unaffiliated with Apple.

### Set an alarm

Choose Alarm, tap Slot to select one of four alarms and adjust hours and minutes with the + and − controls. Tap Edit to select weekdays or Once and choose Chime or Shuffle music. Tap Done and switch the alarm on. Shuffle picks a local MP3 or FLAC, then falls back to a chime. Keep the DISC powered and Timer running. **Alarms cannot wake a powered-off device or run after the app exits.**

Screen off switches the backlight off while Timer keeps running. Touch the display or press a key to wake it. The alarm also requests the saved brightness. Test this on your firmware before relying on it.

### Choose your calendar

![Calendar layout illustrations for December 2026](images/calendar.png)

The optional [Calendar Sun](optional/calendarsun) has its own launcher entry. When installing directly from the repository, copy **optional/calendarsun** to **apps/calendarsun** on the card.

## Games

![Illustrations of matching cards, a semicircular paddle and a neon snake](images/play.png)

| Game | How to play |
| --- | --- |
| [Memory Match](apps/memory) | Find 4, 6 or 8 pairs. Pick a theme or mix all 96 figures. Green checks mark completed pairs. |
| [Music Quiz](apps/musicquiz) | Identify ten short clips from local music. Place at least three MP3 or FLAC songs on the card outside the apps folder. No songs are included. |
| [Circle Breaker](apps/breaker) | Drag along the lower semicircle. The ball bounces off the upper wall. Clear six brick formations. |
| [Neon Snake](apps/snake) | Swipe to steer and collect five pink dots per level. Avoid the purple obstacles, the boundary and your tail. |

Tap the score to pause either arcade game. Tap again to resume. A rightward swipe starting within 33 pixels of the left edge exits play.

## Compatibility and testing

The apps follow the DISC screen rotation setting. Short-press the power button to turn the display off or back on. When Wi-Fi was enabled before launch, the apps try to restore the connection on exit. Weather and AirPlay also reconnect to saved Wi-Fi at startup. Reconnection can take a few seconds. Set up a saved network in the stock interface first. The firmware can independently affect connectivity and power management.

Local checks covered the package contents, calendar offsets, alarm scheduling and arcade control logic. These English builds have not been installed on hardware. Verify orientation, backlight wake, audio and Wi-Fi on your own firmware. The previews use sample data.

## Credits

Built with the [SNOWSKY DISC SDK](https://github.com/GoldMinerFangFish/snowsky_disc_third_party_application), LVGL and device audio libraries. Weather data comes from [Open-Meteo](https://open-meteo.com/). Memory Match uses [Twemoji](https://github.com/twitter/twemoji) by Twitter, Inc and contributors, resized under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [card credits](apps/memory/art-credits.txt), [audio credits](apps/nefes/Audio-credits.txt) and bundled third-party notices.
