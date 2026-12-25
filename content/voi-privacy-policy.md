# Voi Privacy Policy

**Effective date:** December 25, 2026

## Who we are

Voi is a podcast player for iPhone, Mac and Apple TV that skips ads for you. It is published by Apollo Apps Inc ("Apollo Apps", "we", "us"). This policy explains what information the Voi apps and their supporting servers handle, why, and the choices you have.

The short answer: Voi has no accounts and no sign-in, shows no ads of its own, and keeps your listening on your device and in your own iCloud. There is one exception to "we collect nothing", on iPhone only: advertising measurement. We advertise Voi on Facebook and Instagram, and Voi for iPhone tells Meta when it is installed and used, so we can see which of our ads work. You control whether that is linked to your device's advertising identifier (see "Advertising measurement with Meta (iPhone)"). Voi for Mac and Voi for Apple TV send nothing to Meta and contain no third-party software that reports on you. You can buy a subscription in the app; Apple handles that purchase, and we never receive your payment details. We do not sell your information.

## Information we handle

Voi does not ask for your name, email address, phone number, location, contacts, photos, or microphone. What it does handle falls into the groups below.

| What | Where it lives | Leaves your device? | Why |
| --- | --- | --- | --- |
| Listening history: the shows and episodes you played recently, your position in each, finished or not | iPhone and Apple TV: on the device, and in your private iCloud if you are signed in. Mac: on your Mac | iPhone and Apple TV: only to your own iCloud account. Mac: no | Resume where you left off |
| Playback speed, whether you saw the welcome screens, and on the Mac and Apple TV the section you last looked at (on the Mac also the window's size) | On your device | No | Remember your settings |
| How many of your free ad skips you have used, and the listening time they saved you | On your device (on iPhone and Apple TV, in the device's keychain, so the record stays after a reinstall) | No | Count the free skips before a subscription is needed |
| Your subscription and free trial | Apple | Handled by Apple | Sell the subscription and tell the app whether it is active |
| Copies of the show list, show artwork, ad-skip data and audio for episodes you open | On your device (cache) | No | Load quickly; find and skip ads |
| Requests for the show list, the app's settings and an episode's ad-skip data | Our servers receive them | Yes, to our servers | Deliver the show list, the settings and the skip data |
| Audio and artwork requests | The podcast's own host receives them | Yes, to the podcast's host | Play the episode and show its artwork |
| Problem reports you choose to send | Our support email | Only if you send the email | Fix the problem you report |
| iPhone only: app install, app opens, the in-app events listed under "Advertising measurement with Meta (iPhone)", and in-app purchase events | Meta receives them | iPhone: yes, to Meta. Mac and Apple TV: no | Measure our ads on Facebook and Instagram |

A small diagnostic log stays on your device: the current file and the one before it, about 2 MB each, with the older one replaced as the log grows. It does not leave your device.

Voi for Mac and Voi for Apple TV contain no advertising or analytics software and no third-party software that reports on you. Voi for iPhone contains one such piece of software, Meta's SDK, for advertising measurement only (see below). No Voi app shows ads of its own; the podcasts you play can contain their own ads, which Voi finds and skips.

## How ad skipping works

Ad detection happens on your device. Our servers analyze each episode ahead of time and publish where its ads are, plus an audio fingerprint of the episode. When you open or play an episode, the app downloads that data and compares it with the audio as it plays, all on your device.

- **No microphone.** Voi never listens to your surroundings. It only analyzes the episode audio it is already playing.
- **Nothing uploaded.** No audio, fingerprint, or listening data goes from your device to us or to Shazam. Apple's ShazamKit is used only on your device, to match against the fingerprints the app downloaded. On iPhone, Meta receives only the events listed under "Advertising measurement with Meta (iPhone)", with no show or episode names.
- **What our servers can see.** Requesting an episode's ad-skip data tells our servers which episode was requested, from what IP address, and when. To make playback start fast, the app also requests data for a show's three newest episodes when you open the show. The app also reads its settings from our servers, such as the number of free ad skips. These requests carry no account, user, or device identifier.
- **Podcast hosts.** Episode audio and artwork come straight from the podcast's own host or its hosting provider, as in any podcast app. Those hosts see your IP address, a user agent naming the app, its version and your device's system version (for example `Voi/1.1.0 (Macintosh; macOS 26.1)` or `Voi/1.0.0 (Apple TV; tvOS 26.2)`), and which episode you requested. To make playback start fast, opening a show also starts downloading the audio of its newest unfinished episode from its host, before you press Play, so the host sees that request too. Some hosts insert their own ads into the audio; their privacy policies apply to that.

## iCloud sync (iPhone and Apple TV)

If you are signed in to iCloud on your iPhone or Apple TV, Voi keeps your listening history and playback positions in your private iCloud database, so they follow you to your other iPhones and Apple TVs with the same Apple Account. Apple stores this data under your Apple Account. We cannot read it, and it is covered by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). If you are not signed in, or you turn off iCloud for Voi in Settings, the data stays on the device only (on Apple TV, in storage the system may clear when it needs space). Voi for Mac does not use iCloud: its listening history stays on your Mac.

## Subscription and free skips

Voi gives you a number of free ad skips on each device. After them, starting a new episode needs a Voi subscription. The subscription is an auto-renewable subscription sold through the App Store, yearly with a free trial for new subscribers, or monthly. One subscription works in Voi on iPhone, Mac and Apple TV with the same Apple Account.

- **Apple handles the purchase.** Apple processes payment and billing under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). We never see your payment details, your name, or your Apple Account.
- **Checked on your device.** The app asks the App Store on your device whether your subscription is active. We do not run a receipt server, we do not receive your purchases, and no subscription service is involved.
- **Meta (iPhone).** On iPhone, Meta's SDK may report the start of a free trial, a subscription purchase and a renewal to Meta, to measure our ads; see "Advertising measurement with Meta (iPhone)". Voi for Mac and Voi for Apple TV report no purchase to anyone.
- **Our view.** Apple gives us the sales reports it gives every developer, such as how many subscriptions were sold in which country. Those reports do not tell us who you are.
- **The free-skip record** (the number of free skips used and the time they saved) stays on your device and is not sent to us. On iPhone, Meta receives an event when you use a free skip, with only its number (for example "the 2nd free skip"), and one when you have used them all.

## Advertising measurement with Meta (iPhone)

We advertise Voi on Facebook and Instagram. To learn which ads lead to installs and use, Voi for iPhone includes Meta's software development kit (SDK). Voi for Mac and Voi for Apple TV do not include it and send nothing to Meta.

- **What is sent to Meta:** that the app was installed and opened, and these events, with no show or episode titles, names or ids attached: a show page opened; an episode page opened; playback started; an ad skipped, with the seconds it saved, and your first ad skip; the welcome screens finished; the subscription offer shown, and where it was shown from; your total listening time reaching 3, 5, 10, 15, 20 or 60 minutes, or 5 or 10 hours; a free ad skip used, with its number, and the last free skip used. Meta's SDK also reports in-app purchases automatically, such as the start of a free trial or a subscription purchase or renewal, with the product, price, currency, transaction and trial details. These reports never include your payment card or Apple Account details. Meta's SDK also sends device information such as model, iOS version and app version, and may send crash data about its own code.
- **Your choice.** On first launch, iOS asks whether Voi may track you. If you tap **Allow**, the events include your device's advertising identifier (IDFA), which lets Meta link them to its own records about you. If you tap **Ask App Not to Track**, the IDFA is not sent; the events are still sent without it, and Meta measures our campaigns in aggregate through Apple's SKAdNetwork. Your answer changes nothing else in the app. You can change it any time in Settings > Privacy & Security > Tracking.
- **How Meta uses it.** Meta processes these events to measure and improve our ad campaigns and may use them for its own advertising purposes under [Meta's Privacy Policy](https://www.facebook.com/privacy/policy/).
- Meta does not show ads inside Voi.

## Who receives information

We do not sell your personal information. The only parties that receive anything are in this table.

| Recipient | What they receive | Their policy |
| --- | --- | --- |
| Apple | Your purchase, as the provider of the App Store; on iPhone and Apple TV, your iCloud sync data, as the provider of iCloud | [Apple Privacy Policy](https://www.apple.com/legal/privacy/) |
| Meta Platforms (iPhone only) | Install, app-open, in-app and in-app purchase events; device information; the IDFA only if you allow tracking | [Meta Privacy Policy](https://www.facebook.com/privacy/policy/) |
| Podcast hosts and their providers | Your IP address, user agent and the episode requested when you open a show (its artwork and the start of its newest unfinished episode), or play an episode | The policy of each podcast or host |
| Amazon Web Services | Hosts our servers in the United States and delivers data through its CloudFront network; processes requests on our behalf | [AWS Privacy Notice](https://aws.amazon.com/privacy/) |

You get Voi from Apple's App Store; Apple handles the download under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

We may also disclose information if the law requires it, to protect our rights or users' safety, or as part of a merger or sale of the business, in which case this policy continues to apply.

Under some U.S. state laws, sending app events to Meta for advertising may count as "sharing" personal information for cross-context behavioral advertising. You can opt out by choosing **Ask App Not to Track** or turning off tracking for Voi in Settings, which stops the advertising identifier being sent.

## How long we keep it

- **On your iPhone:** listening history stays until you delete the app. Cached episode audio is limited to the two most recent plays, and ad-skip data to 100 MB, with the oldest removed first. The free-skip record stays in the device's keychain after you delete the app.
- **In your iCloud:** until you delete it (Settings > your name > iCloud > Manage Storage > Voi) or delete the app's iCloud data.
- **On your Apple TV:** the cache, the log and a local copy of your listening history stay in storage that tvOS may clear when it needs space, and go when you delete the app; the free-skip record stays in the device's keychain.
- **On your Mac:** listening history, settings, the free-skip record, the cache and the log stay in Voi's own storage until you remove them. To remove everything, delete the app, and delete Voi's folder in `~/Library/Containers` if macOS left it there.
- **On our servers:** we do not store requests by user and do not keep access logs of IP addresses. Our servers record only slow requests, with the route and timing but no URL, address or identifier. These system logs rotate and are overwritten automatically.
- **Problem reports:** in our support mailbox for as long as needed to handle the report, then deleted.
- **Meta and Apple** keep what they receive under their own policies.

## Security

The apps talk to our servers and to Apple over encrypted HTTPS connections. Our servers run on AWS with encrypted storage. Some podcast hosts still serve audio over plain HTTP; those requests are not encrypted. No system is perfectly secure, but we limit what we hold so there is little to expose.

## Your choices and rights

- **iCloud sync:** turn it off for Voi in Settings > your name > iCloud on your iPhone; on Apple TV, sign out of iCloud in Settings > Profiles and Accounts > your profile.
- **Tracking (iPhone):** allow or refuse in the iOS prompt, and change it any time in Settings > Privacy & Security > Tracking.
- **Subscription:** manage or cancel it in Settings > your name > Subscriptions on your iPhone, in the App Store on your Mac (your name > Account Settings > Subscriptions), or on the Mac from Manage Subscription in Voi, or in Settings > Profiles and Accounts > your profile > Subscriptions on your Apple TV.
- **Delete the app and its data:** delete the app (on the Mac, also its folder in `~/Library/Containers`, as described above). To remove synced data, also delete Voi's data from iCloud storage. On iPhone, one record stays in the device's keychain after the app is deleted: the number of free ad skips you used and the listening time they saved you, and nothing else. It never leaves the device, and a reinstalled Voi reads it so that the free skips are not counted twice; erasing the iPhone removes it.
- **Access, deletion and other rights.** Depending on where you live (for example the EU, UK, or California), you may have the right to access, correct, delete, or port your personal information, to object to or restrict its use, and to complain to a data protection authority. Because we have no accounts and keep no per-user records, we usually hold nothing we can link to you; contact us and we will help, including with requests about data Meta received through Voi for iPhone. We will not treat you differently for using these rights.
- **Legal bases (EU/UK):** we process data to provide the app and the subscription you asked for (contract), for app security and operation (legitimate interests), and for advertising measurement on iPhone with your consent where the law requires it.

## Children

Voi is not directed to children under 13 (or the minimum age in your country), and we do not knowingly collect personal information from anyone, children included. If you believe a child has sent us information, contact us and we will delete it.

## International transfers

Our servers are in the United States. If you use Voi outside the U.S., requests to our servers are processed in the U.S., and the events Voi for iPhone sends to Meta are processed in the U.S. and other countries, under safeguards such as the EU Standard Contractual Clauses where required.

## Problem reports

If you use **Report a Problem** in Voi (in Settings on iPhone, in the About window on the Mac), Voi opens an email to our support address (dreamatmai@gmail.com) in your mail app, already filled in with the app and system versions, your device's model, the version of the show list, the episode that was loaded, and what the app did with its ads. You can read and edit it before sending, and nothing is sent unless you send it. On Apple TV, which has no mail app, About shows the address and a code you scan with your phone; the email it opens there is filled in with the app version, the tvOS version and the Apple TV's model only. We use it only to answer you and to fix the problem, and we receive your email address because you emailed us.

## Changes to this policy

If we change this policy, we will post the new version at this address and update the effective date. If a change significantly expands what we collect or share, we will also tell you in the app before it takes effect.

## Contact

Questions or requests about privacy: **wzy@ihanghai.com**

Apollo Apps Inc
