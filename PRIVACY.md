# Privacy Policy

**Fruit Slicer VR**
Effective 30 November 2026

Fruit Slicer VR runs entirely in your phone's browser. It has no accounts, no analytics, no advertising and no server of its
own. This page says what the game uses, what it keeps, and which outside services your browser contacts.

## Summary

- The camera picture is processed on your phone. It is never sent, recorded or saved.
- A few results and settings are kept in your browser on your phone, and nowhere else.
- Nothing is shared unless you copy or save it yourself.

## Camera

With a hand blade or "See my room" switched on, and with your permission, the page uses the phone's rear camera. A
hand-tracking library (Google MediaPipe) runs inside your browser to find your fingertips. Each picture is examined
on the phone and then discarded. No picture or video leaves the phone, and none is stored.

## Motion sensors

With your permission, the page reads the phone's orientation to follow your head. The readings are used only to draw
the view and are not saved.

## LiDAR (the optional iPhone app only)

With "LiDAR distance" on, the app reads the phone's LiDAR sensor and rear camera to measure how far away things are
and to find your hand. The picture and the depth readings are processed on the phone and are never sent, recorded or
saved; only the distances shown on screen are passed to the page, and they are not kept.

## What is kept on your phone

After each round a short record is saved in your browser's local storage (`fruitVRRounds`, at most 200 rounds): the
time, blade mode, fruit thrown and sliced, swipes and how many cut, swipe speed, how often the hand was lost, how
many times a second it was found, how far off-centre the blade passed, the frame rate, the screen size and the
camera's name as the phone reports it. The learned aim correction is saved too (`fruitVRBias`, two angles), with
your settings.

These stay in that browser. **Clear** on the setup page deletes the rounds. **Copy results** puts them on your
clipboard only when you press it.

## Services your browser contacts

Loading the page fetches files from these services, which see your IP address as any website does:

| Service | What is fetched |
|---|---|
| GitHub Pages | The game itself and the shared VR engine |
| cdnjs (Cloudflare) | The three.js graphics library |
| jsDelivr | The MediaPipe hand-tracking library |
| Google Cloud Storage | The MediaPipe hand-tracking model |

The game sets no cookies.

## Opened from the VR Portal home screen

When the game is opened from the [VR Portal](https://github.com/tbirdpower3000/VR-Portal) home screen it uses the
camera the home screen has already opened, under the same rule: the picture stays on the phone. The home screen has
its own [privacy policy](https://github.com/tbirdpower3000/VR-Portal/blob/main/PRIVACY.md).

## Children

The game is not directed at children and collects no personal information from anyone. Viewer makers publish their
own age and safety advice; please follow it.

## Changes

Changes to this policy are made in this file, with a new date at the top. The file's history is public in the
repository.

## Contact

Questions or concerns: open an issue at <https://github.com/tbirdpower3000/VR-FruitSlicer/issues>.

See also the [safety notes and disclaimer](DISCLAIMER.md).
