# PurePixel Privacy Policy

**Last updated: December 2026**

PurePixel is an on-device photo and video utility for iPhone. Photos, videos and any files you
import (audio, documents, archives, SVG/text) are processed locally and are never uploaded to a
server.

## What the app processes
- **Photo library:** access is requested when you add photos or videos. Selected photos are read to
  clean metadata, upscale or compress them; selected videos are read by the Video Upscaler. Results
  are written back only when you tap “Save to Gallery”. The Video Upscaler removes an original gallery
  video only when you explicitly choose “Remove Original” and confirm in the system Photos prompt.
- **AI upscaling:** photo and video inference runs on device with Core ML. Photos, videos and
  prompts never leave the device.
- **Metadata:** EXIF/GPS/camera data is read so you can review it and is removed when you ask.
- **Video Upscaler:** selected videos are decoded, upscaled and re-encoded entirely on-device with
  Core Image and/or Core ML; the original audio is copied into the output. Nothing is uploaded.
  Original files are deleted only after a successful export or save and only when you choose
  “Remove Original”.
- **Imported files:** when you use “Import files” or pick photos/videos from the photo-library
  picker, the selected files are processed on-device and exported to Files or saved to Photos. The
  originals are left untouched unless you explicitly choose “Remove Originals”, which deletes the
  whole selection in one batch (Photos asks once for the batch; imported files are deleted only
  after the export or save succeeds). No file content is uploaded or stored by PurePixel.

## Data collected by PurePixel
PurePixel itself has no account system, no analytics and does not upload photos, videos, metadata,
contacts or location. Settings, credit balance and locally stored history thumbnails stay in the
app's sandbox on your device. The optional rewarded ads use Google AdMob, described below.

## Purchases
Subscriptions and the lifetime purchase are processed by Apple. The app receives only entitlement
status. Manage or cancel in **Settings → Apple ID → Subscriptions**.

## Usage statistics
Pro users can see lifetime counters (photos processed, data saved, operations) on the Pro tab.
These counters are stored only in the app's sandbox on your device and can be reset at any time from
that screen. They are never uploaded.

## Advertising credits (Google AdMob)
The free plan offers optional rewarded ads served by **Google AdMob**. When you tap "Watch ad", the
Google Mobile Ads SDK may collect and process:

- a device identifier (IDFA with your permission, otherwise limited IDs),
- advertising data (which ad was shown, clicks, reward completion),
- approximate location derived from the IP address,
- diagnostics such as crash and performance data.

This data is used for third-party advertising and ad measurement, and may be used to track you across
apps and websites when you grant permission through Apple's App Tracking Transparency prompt. You can
decline tracking and still use the app and the rest of the free tier. Google's privacy policy:
<https://policies.google.com/privacy>. A reward credit is granted only after AdMob reports that the
ad was completed.

## Your choices
Remove photos or videos in the app, clear history in Settings, and revoke photo access anytime in
**iOS Settings → Privacy & Security → Photos**.

## Contact
Open an issue at https://github.com/akagunduzu/purepixel-public/issues or email **umutakagunduz5@gmail.com**.
