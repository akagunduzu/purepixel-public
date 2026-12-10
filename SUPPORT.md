# PurePixel Support

PurePixel is an on-device photo app for iPhone. If something does not work as expected, please
include your iPhone model, iOS version and the steps you took.

## Contact

- Email: **umutakagunduz5@gmail.com**
- GitHub issues: https://github.com/akagunduzu/purepixel-public/issues

## Frequently asked questions

**Do my photos leave the device?**
No. Metadata removal, AI upscaling and compression all run locally with Apple frameworks and Core ML.
The only network activity is the optional rewarded ad request and Apple's in-app purchase flow.

**Why do I see “Ad unavailable”?**
Rewarded ads are served by Google AdMob. A new ad unit can take up to an hour before it starts
serving, and Google must approve the AdMob account. No credit is granted unless an ad completes.

**How do credits work?**
The free plan gives 5 credits every day at 00:00 UTC (unused daily credits expire); each processed
photo costs 1 credit. Ad-earned credits carry over and never expire. Pro plans remove the limit.

**How do I restore my Pro purchase?**
Open Settings → Restore Purchases, or use “Restore Purchases” on the paywall.

**How do I cancel a subscription?**
Subscriptions are managed by Apple: Settings → Apple ID → Subscriptions.

**How do I delete my data?**
PurePixel stores settings, credit balance and history in the app's sandbox. Delete the app (and its
data) from Settings → General → iPhone Storage, or use Settings → Clear History in the app.
