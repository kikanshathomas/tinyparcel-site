# Tiny Parcel: Google Play listing (v1)

Marketing, 2026-11-16. Package: `com.tinyparcel.app`. Language: English (en-US).

The listing is based on the [spec](../docs/game-tiny-parcel-spec.md) (Pitch, Core loop, Progression, Fleet, Monetization, MVP) and the [name check](../../name-check-tiny-series.md#4-tiny-parcel-idle-sorting-or-better). It's modelled on the [Tiny Terminal package](../../idle-airport/store/). It describes only what the first release contains: the MVP's two sorting hubs and three trucks.

Lines marked **to confirm** depend on this game's own ads and billing PRs, or on Thomas's answers to the spec's open questions.

## 1. Listing text

### App name (29 of 30 characters)

```
Tiny Parcel: Idle Sorting Hub
```

- The spec's default was "Tiny Parcel: Idle Sorting", left for Marketing to confirm. The name check (#308) recommends "Idle Sorting Hub" instead. "Sorting" alone reads like the hyper-casual colour-sort puzzles, while "Hub" says it's a place you run.
- "Parcel" stays in the title. The game isn't titled as a "delivery" game, because several "Tiny Delivery" titles already exist.
- The name has no "free", "best", "#1", emoji or prices in it.

### Short description (76 of 80 characters)

```
Run a tiny sorting hub. Scan, sort and load every parcel on the right truck.
```

### Full description (see the count under the box)

```
Turn a small sorting shed into a busy parcel hub, one package at a time.

Tiny Parcel is a calm, top-down idle game. Vans pull up at the intake dock and unload parcels onto the belt. The scanner reads each label, the belt carries every package past the chutes, and each one drops into the truck for its destination. When a truck is full, it leaves and the next one backs into the bay. Every full truck earns coins, with a bonus for leaving on time.

KEEP THE BELT MOVING
• Upgrade the intake dock, scanner, belt, chute bank, jam desk and dispatch
• Add lanes and staff where parcels pile up
• A wrong chute jams the belt for a few seconds: a better scanner means fewer jams
• Faster belts move more parcels, but jam more often, so choose where your coins go
• At most three upgrade cards at a time, so the next step is always clear

FILL YOUR TRUCKS
• Watch parcels of every size and label drop into the right truck
• Collect and level up three trucks: the quick Van, the Box truck and the big Lorry
• Trucks are earned with coins, never sold for money

GROW YOUR HUBS
• Fill trucks to open new wings with their own bays
• Open a route to a second hub, Railhead Hub, with two belts, a rail siding and express parcels that must leave on time
• Your first hub keeps paying a share of its income through the route

PLAY AT YOUR OWN PACE
• Your hub keeps earning while you are away, up to a time limit
• Short sessions are fine: check in a few times a day
• No timers to wait on and no energy system

ADS AND PURCHASES
• Free with ads: full-screen ads at natural breaks in play, never in your first minutes
• Watch an optional rewarded video for a short coin boost, up to 12 a day
• One optional purchase, Remove Ads ($2.99 in the US, a one-time payment): turns off the full-screen ads, and gives you the same 12 boosts a day without watching any videos
• No loot boxes, no paid skips and nothing else to buy

ABOUT THIS VERSION
This first release has two sorting hubs, Cobbles Sorting Shed and Railhead Hub, with three wings each, and three trucks. Other vehicles appear in the fleet list, locked. They are not playable in this version.

Your progress is saved on your phone. There are no accounts, no sign-in and no analytics.

Privacy policy: https://tinyparcel.app/privacy
```

Length: **2,272 of 4,000 characters**, counted by script on the text inside the box.

**Check before submitting:**
- **Names:** the hub names (Cobbles Sorting Shed, Railhead Hub) and the truck names (Van, Box truck, Lorry) are Product placeholders (spec, open question 1). If Thomas changes them, change the description and the screenshot captions to match. **To confirm.**
- **Boost:** the listing says only "a short coin boost", so Engineering can tune the boost without the listing changing. **To confirm** with this game's ads PR.
- **Price:** "$2.99 in the US" stays true in other countries, because Play shows local prices. **To confirm** that the Play Billing product is priced at $2.99 US.
- **Wings:** "Three wings each" matches the spec's MVP (both sorting hubs, 6 wings).
- **Offline earnings:** the spec caps them at 2 hours and doesn't say the cap can be raised in this game. So, unlike Tiny Terminal's listing, this one says only "up to a time limit". It doesn't say "a time limit you can raise".
- **Locked vehicles:** "ABOUT THIS VERSION" is there because the spec shows the later vehicles locked in the first release (cargo plane, rail wagon, night van and drone). It keeps the listing honest about what can be played.
- **Brands:** no real courier, carrier or postal company names appear anywhere.

## 2. Category and tags

- **App or game:** Game.
- **Category:** **Simulation** (recommended, as for Tiny Terminal). Idle management games sit there.
- **Tags** (choose up to 5 in Play Console from Google's list): **Idle**, **Management**, **Tycoon**, **Casual**, **Offline**. Use the closest names Play Console offers.
- **Contact details:** email `support@ubersoft.pro`, website `https://tinyparcel.app`. Leave the phone number blank.

## 3. Ads declaration and target audience (Play Console, App content)

- **Contains ads:** Yes (rewarded ads and interstitial ads, AdMob).
- **Advertising ID:** Yes, used for advertising (AdMob). The `AD_ID` permission must be in the manifest. **To confirm** in this game's ads PR.
- **Target age groups:** **13–15, 16–17 and 18+** (recommended, as for Tiny Terminal). Thomas decides.
  - Picking an under-13 group puts the app under Google's Families policy, which needs Families-certified ad settings and child-directed ad requests.
  - If Play asks whether the app appeals to children, our answer is no. It's a management game aimed at teens and adults, with no child-focused characters or themes.
  - Engineering sets AdMob's requests to match this choice. **To confirm** in the ads PR.
- **Government app, news app, financial features, health:** No.

Every Play Console task, with its answer, is in [play-console-checklist.md](play-console-checklist.md). Data safety and content rating are in [data-safety.md](data-safety.md) and [content-rating.md](content-rating.md). The privacy policy is in [privacy-policy.md](privacy-policy.md).

## 4. Screenshot plan (phone, portrait, 1080 × 1920)

There are no store screenshots yet. Engineering captures real v1 screens, and Design adds the caption band in the series brand style (Inter 800 caption, Inter 500 sub-line, cream ground; red `#c7563f` is Tiny Parcel's accent).

**Rules:**
- Show only what v1 can do: the two hubs, and the Van, Box truck and Lorry.
- No "CONCEPT" labels.
- No real courier, carrier or postal names, liveries or logos.
- No prices on screenshots.

Use 6 shots:

| # | Screen to capture | Caption | Sub-line |
|---|---|---|---|
| 1 | Cobbles Sorting Shed mid-game: parcels on the belt, a scan flash, a Van loading at a bay | Run a tiny sorting hub | Every parcel on the right truck |
| 2 | The upgrades sheet with 3 cards, one affordable | Upgrade what slows you down | Instant upgrades, no waiting |
| 3 | The same station (the scanner or the belt) at Lv 1, Lv 5 and Lv 10 | Watch every station grow | Faster belts, sharper scanners |
| 4 | Fleet screen with the Van, Box truck and Lorry, each with its load map | Collect and level up trucks | Each one has its own load and perk |
| 5 | Railhead Hub with its two belts and express parcels on the priority belt | Open a route to a new hub | Two belts and express parcels |
| 6 | The "While you were away" card over the hub floor | Earns while you're away | Keep earning between sessions |

- **Optional 7th:** a jam being cleared at the jam desk, captioned "Wrong chute? Clear the jam". Use it only if the jam reads clearly in a still image.

**Also needed** (in [`brand/`](../brand/)):
- **Icon:** `icon-512.png` (512 × 512).
- **Feature graphic:** `feature.png` (1024 × 500). Before upload, check it has no CONCEPT label or claims.

## 5. What needs Thomas or another department

1. **Thomas:**
   - the target age groups (13+ recommended);
   - the hub and truck names (spec question 1);
   - an OK on the "About this version" paragraph.
2. **Engineering (this game's ads and billing PRs):**
   - AdMob's data types for this app;
   - the consent message and Settings → Privacy options;
   - the `AD_ID` permission;
   - the boost wording;
   - the $2.99 product and restoring it.
3. **The tinyparcel.app site session:** the privacy page and `app-ads.txt` (see [play-console-checklist.md](play-console-checklist.md)).
4. **QA & Security:** owns the v1 changelog and the Play release notes. This listing doesn't include them.
