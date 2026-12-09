# Clocka: Google Play Console answers

Everything to fill in before releasing to Production. Work through **Dashboard →
"Set up your app"** in Play Console; each heading below matches a task there.
Graphics are in this folder.

---

## 1. Store listing (Grow users → Store presence → Main store listing)

| Field | Enter |
|---|---|
| App name (30) | `Clocka` |
| Short description (80) | `A gentle day clock for dementia, with family help from their own phones` |

**Full description (4000)**

```
Clocka is a gentle day clock for someone living with dementia, and a companion app for the family who support them.

Dementia can make the simplest questions feel uncertain: is it morning or night? Should I be getting up? Clocka answers one question, gently and at a glance: what should I be doing now?

FOR THE PERSON YOU CARE FOR
• A big, clear clock with the day, the date and whether it's morning, afternoon, evening or night
• One simple message for right now, in your own words: "Time for breakfast", "Time for a cup of tea", "Time to get ready for bed"
• Calm and silent at night: woken at 3am, they see "It's still night-time. Go back to bed."
• Gentle reminder sounds during the day, never at night
• A big button to call you

FOR THE FAMILY
• Plan their day from your own phone and see what their screen says right now
• Out mode: popping to the shops? Their screen says where you've gone and when you'll be back
• Check-ins: Clocka asks "Are you okay?" while you're out, and lets you know if there's no answer
• Settings are protected by a long press and a 4-digit PIN, so the clock stays as you set it
• Works between Android and iPhone

CLOCKA PREMIUM
Start free with up to 8 daily times, one family member, Out mode and check-ins. Premium adds:
• Unlimited daily times, different on each day of the week
• Unlimited family members
• Your own Out messages, and one-off messages to their screen
• Extra call buttons
Premium is £2.99 a month or £24.99 a year, with a 1-month free trial. One subscription covers the whole family.

PRIVACY
No adverts, no tracking and no selling of data. Clocka keeps only what it needs, and you can delete everything from inside the app.

Clocka is a daily routine and reminder app. It is not a medical device and does not diagnose, treat or monitor any condition. In an emergency, call 999.

Help and support: https://clocka.co.uk/support/
Privacy policy: https://clocka.co.uk/privacy/
```

> If Android launches **before** Premium is available on Android, delete the
> "CLOCKA PREMIUM" section for now and add it back in the update that brings it.

**Graphics**

| Asset | File |
|---|---|
| App icon (512 × 512) | `clocka-play-icon-512.png` |
| Feature graphic (1024 × 500) | `clocka-play-feature-graphic-1024x500.png` |
| Phone screenshots (2–8) | `clocka-play-screenshot-1.png` … `-5.png`, in that order |

Leave tablet screenshots and the video empty.

**Store settings (Store presence → Store settings)**

| Field | Enter |
|---|---|
| App or game | App |
| Category | Lifestyle |
| Tags | Choose up to 5 close matches, e.g. Family, Reminders, Clock, Caregiving, Seniors (only those offered) |
| Email | info@clocka.co.uk |
| Website | https://clocka.co.uk |
| Phone | Optional; leave empty if you prefer |

---

## 2. App content (Policy and programmes → App content)

### Privacy policy
`https://clocka.co.uk/privacy/`. The website must be live.

### App access
Choose **"All or some functionality is restricted"** and add instructions:

- Name: `No login needed`
- Username / password: `No login needed` (there are no accounts)
- Any other information:

```
Clocka has no accounts or logins. Open Clocka, choose "A family member or carer", then "Set up for the first time", enter any names and tap Continue to see the family features. To see the clock used by the person being cared for, reinstall (or use a second device), choose "The person being cared for", enter any name, leave the link code empty and tap Start. Settings PIN: 1234 (hold the time on the clock for 3 seconds).
```

> If you've created the demo family in Supabase (SQL in `store/app-store-listing.md`),
> you can add: "To see a family with Premium already on, choose 'I have a code' and
> enter the demo link code 24681357."

### Ads
**No**, my app does not contain ads.

### Content rating (IARC questionnaire)
- Email: info@clocka.co.uk
- Category: **All Other App Types** (or "Utility, Productivity, Communication or Other")
- Violence, sexuality, language, controlled substances, gambling, crude humour, horror: **No** to all
- **Does the app allow users to interact or exchange content with each other?** **Yes**. Linked family members send messages to the clock screen. (Only within a family that has linked their phones; there's no public sharing or chat with strangers.)
- Does the app share the user's current physical location with other users? **No**
- Does the app allow users to purchase digital goods? **Yes** (the Premium subscription)
- Is it a web browser or search engine? **No**

The expected rating is "Everyone" or "PEGI 3", possibly with "Users Interact" and "In-App Purchases" notices.

### Target audience and content
- Target age groups: **18 and over** only
- Could the app appeal to children? **No**
- Store listing doesn't target children

### News app
**No**

### Health apps (if asked)
Clocka is a daily routine and reminder app, **not a medical app**. If the form lets you, choose that the app has **no health features**. If you must pick a category, send me the list of options and I'll choose the closest honest one.

### Financial features, Government app, COVID-19 tracing
**No** to each.

### Data safety

**Overview**

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **Yes** |
| Is all of the user data collected by your app encrypted in transit? | **Yes** |
| Do you provide a way for users to request that their data is deleted? | **Yes** (in the app, and by emailing info@clocka.co.uk) |
| Does your app allow users to create an account? | **No**. There are no accounts or logins: phones are linked with a short code. |
| Data deletion URL (if asked) | `https://clocka.co.uk/privacy/` |

**Data types: tick only these**

| Category → type | Collected | Shared* | Optional? | Purpose |
|---|---|---|---|---|
| Personal info → **Name** | Yes | No | Required | App functionality |
| Personal info → **Phone number** | Yes | No | Optional | App functionality |
| Messages → **Other in-app messages** | Yes | No | Optional | App functionality |
| App activity → **Other user-generated content** (the daily schedule) | Yes | No | Required | App functionality |
| Financial info → **Purchase history** | Yes | No | Optional | App functionality |
| Device or other IDs → **Device or other IDs** (notification token) | Yes | No | Required | App functionality |

For each one: **processed ephemerally? No**, **used for tracking? No**.

\* "Shared" means passed to another company for its own use. Supabase (hosting),
Expo and Google (notifications) and RevenueCat (subscriptions) act on Clocka's
behalf, which Google counts as **not** sharing.

Do **not** tick: Location, Health and fitness, Contacts, Photos, Audio, Files, Calendar,
Web browsing, App info and performance, Email address, User IDs.

### Government ID / Advertising ID
- Advertising ID: **No**, Clocka doesn't use it. The AD_ID permission is blocked
  in builds from 30 November 2026 onwards; upload one of those.

---

## 3. Before releasing to Production

1. Store listing, Store settings and every App content task show ✓.
2. Website live: clocka.co.uk, /privacy/ and /support/ load in a private window.
3. Optional: demo family created (link code 24681357).
4. **Test and release → Production → Create new release.** Use the latest .aab
   (or "Add from library"), add release notes (see below), choose **countries**
   (start with United Kingdom, or all), then **Review release → Start rollout**.
5. Google reviews new apps in a few days, sometimes up to a week.

**Release notes (500)**

```
<en-GB>
Welcome to Clocka!

• A big, clear clock showing the day and whether it's morning, afternoon, evening or night
• One simple message for what to do now, set by the family
• Calm and silent at night
• Out mode and "Are you okay?" check-ins
• A big Call button

Questions or ideas? info@clocka.co.uk
</en-GB>
```

After approval: delete the demo family (SQL in `store/app-store-listing.md`).
