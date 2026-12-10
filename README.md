<div align="center">

<img src="https://itsdilpesh.github.io/logix/icons/icon512.png" alt="Logix Keka Time Tracker logo" width="96" height="96">

# Logix: Keka Time Tracker & Work Hours Calculator

**A free Chrome extension that calculates your Keka work hours in one click.**
See your total hours, a live counter and the exact time your full or half day ends, with no spreadsheets and no mental math.

[![Chrome Web Store version](https://img.shields.io/chrome-web-store/v/nlgdhbooadoofkcnfilbhffncnifibhm?label=Chrome%20Web%20Store&color=7c5cff)](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm)
[![Users](https://img.shields.io/chrome-web-store/users/nlgdhbooadoofkcnfilbhffncnifibhm?color=7c5cff)](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm)
[![Rating](https://img.shields.io/chrome-web-store/rating/nlgdhbooadoofkcnfilbhffncnifibhm?color=f5b301)](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm/reviews)
[![Price: Free](https://img.shields.io/badge/price-free-10b981)](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm)

[**➕ Add to Chrome, free**](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm) · [**🌐 Website**](https://itsdilpesh.github.io/logix/) · [**🍵 Buy us a tea**](https://buymeatea.online/dilpesh)

<img src="https://itsdilpesh.github.io/logix/og-image.png" alt="Logix extension panel showing a live Keka hours counter and the time the full day wraps up" width="800">

</div>

---

## Contents

- [What is Logix?](#what-is-logix)
- [Features](#features)
- [Keka effective hours vs gross hours](#keka-effective-hours-vs-gross-hours)
- [How to calculate your Keka hours](#how-to-calculate-your-keka-hours)
- [Who it's for](#who-its-for)
- [Privacy](#privacy)
- [FAQ](#faq)
- [What's new](#whats-new)
- [Logix website](#logix-website)
- [Support the project](#support-the-project)
- [Credits](#credits)

## What is Logix?

Logix is a **Keka time tracker** and **work hours calculator** for employees whose company uses Keka HR for attendance.

Keka lists your punches, but working out *"How long have I worked today?"* and *"When can I log off?"* still means adding up times by hand. That gets harder with several punches, more than one office, a remote clock-in still awaiting approval, or a lunch break to subtract.

Logix does that math for you. Open your Keka attendance page, click the Logix icon, and you see:

- **Total time** and **effective time** worked today
- A **live hours / minutes / seconds counter**
- The **exact time your full, half or partial day wraps up**
- **Break time used** and any **pending remote time**

*Also searched as: Keka hours calculator, Keka logout time calculator, Keka effective hours calculator, Keka attendance calculator.*

## Features

| Feature | What it does |
|---|---|
| ⚡ **One-click calculation** | Reads the punches already on your Keka attendance log. Nothing to type in. |
| ⏱️ **Live counter & day-end time** | Real-time hours, minutes and seconds, plus the exact time your full day or half day ends. |
| 📅 **Full, half & partial days** | Each day type has its own target (defaults: 8h, 4h, 2h), all configurable. |
| 🏠 **Remote clock-in support** | Choose whether pending remote punches count. See how much time awaits approval and who needs to approve it. |
| 🏢 **Multi-location tracking** | Merges punches from several Keka biometric machines and offices into one total, with no duplicates. |
| 🍱 **Break deduction** | Set your default break once and Logix subtracts it automatically. |
| 🎨 **Matches your Keka theme** | Follows your portal's theme colour (Purple, Blue, Pink, Green, Orange) and light or dark mode. |
| 🔒 **Private by design** | Runs entirely in your browser. No login, no account, no data collected. |

## Keka effective hours vs gross hours

Keka's attendance log shows **gross hours** and **effective hours**, but not when you can actually log off. Here is what each number means, and how Logix uses them.

| Term | Meaning | In Logix |
|---|---|---|
| **Effective hours** | Time actually clocked in: the sum of every in-to-out punch pair. | The big live counter, shown as *Effective time* |
| **Gross hours** | From first punch in to last punch out (or to now), breaks included. | *Total time* |
| **Break time** | Gaps between an out punch and the next in punch, such as lunch. | *Break used* |

### How your Keka logout time is calculated

Your day ends when your **effective hours reach your target** (by default 8h for a full day, 4h for a half day and 2h for a partial day). Every break pushes the end time later:

```
logout time = first punch in + target hours + breaks taken
```

**Example:** first punch 10:15 AM + 8h target + 49m of breaks = **full day wrapping up at 7:04 PM**.

## How to calculate your Keka hours

1. **Install Logix** from the [Chrome Web Store](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm). It also works in Microsoft Edge, Brave and other Chromium browsers.
2. **Open your Keka attendance page** (`yourcompany.keka.com/#/me/attendance/logs`).
3. **Click the Logix icon** in your toolbar to see your hours and the time your day ends.

To change your day targets, break time or remote-punch setting, click the ⚙️ icon in the Logix panel.

## Who it's for

- Employees whose company uses **Keka HR** for attendance
- **Remote and hybrid** workers who use Keka's remote clock-in
- **Multi-office** teams with several biometric attendance machines
- Anyone on a **flexible schedule** who wants to know exactly when their day ends

## Privacy

- Logix reads attendance data **only from your own Keka page, inside your browser**.
- Your settings are stored **locally** with Chrome storage.
- **No data is collected, sent or sold.** No login, no analytics, no tracking.
- Permissions used: `activeTab` and `storage`.

Read the full [privacy policy](http://bit.ly/3GLGUMh).

## FAQ

<details>
<summary><b>How do I calculate my work hours in Keka?</b></summary>

Install Logix, open your Keka attendance page and click the Logix icon. It reads your punches and shows total hours worked and the time your day ends, with no manual adding up.
</details>

<details>
<summary><b>What is effective hours in Keka?</b></summary>

Effective hours is the time you were actually clocked in on Keka: the total of every in-to-out punch pair, with breaks left out. Logix shows it as a live counter and measures your day target against it.
</details>

<details>
<summary><b>What is the difference between gross hours and effective hours in Keka?</b></summary>

Gross hours runs from your first punch in to your last punch out (or to now), breaks included. Effective hours counts only the time between in and out punches. The difference is your break time. Logix shows all three: Total time (gross), Effective time and Break used.
</details>

<details>
<summary><b>How do I find my Keka log-off time?</b></summary>

Your logout time is your first punch in, plus your target hours, plus all the breaks you have taken. Logix calculates it for you and shows it directly, for example *"Full day wrapping up at 7:04 PM!"*. Switch between Full Day, Half Day and Partial Day to see each target.
</details>

<details>
<summary><b>Does Logix handle multiple office locations and biometric machines?</b></summary>

Yes. Logix combines punches from several Keka biometric machines into one total without counting duplicates.
</details>

<details>
<summary><b>Does Logix count remote clock-ins that are pending approval?</b></summary>

Yes, if you want it to. In Settings, choose whether pending remote clock-ins count toward your total hours and wrap-up time. Logix also shows how much time is pending and who needs to approve it.
</details>

<details>
<summary><b>Is Logix free? Is my data safe?</b></summary>

Logix is completely free. It runs only in your browser on your own Keka page, stores settings locally, and never collects or sends your data anywhere.
</details>

<details>
<summary><b>Does it work in Edge or Brave?</b></summary>

Yes. Logix works in any Chromium-based browser that can install extensions from the Chrome Web Store, including Microsoft Edge and Brave.
</details>

<details>
<summary><b>Is Logix an official Keka product?</b></summary>

No. Logix is an independent tool and is not affiliated with or endorsed by Keka Technologies.
</details>

## What's new

### v1.3.2

- **Pending remote clock-ins:** time awaiting approval in Keka can now count toward total hours and wrap-up time (toggle in Settings).
- **Automatic theme matching:** Logix follows your Keka portal's theme colour and light or dark mode.

## Logix website

Full feature tour, a live demo of the Logix panel and the complete FAQ: **[itsdilpesh.github.io/logix](https://itsdilpesh.github.io/logix/)**

## Support the project

Logix is free, with no ads and no tracking, and we build it in our spare time. If it saves you a few minutes of punch math every day:

- ⭐ [**Rate Logix on the Chrome Web Store**](https://chromewebstore.google.com/detail/logix-keka-time-tracker/nlgdhbooadoofkcnfilbhffncnifibhm/reviews). It really helps other Keka users find it.
- 🍵 [**Buy us a tea**](https://buymeatea.online/dilpesh)
- 🔗 Share it with your team

## Credits

Made with ❣️ by:

- [Dilpesh Badarshahi](https://itsdilpesh.github.io/) ([LinkedIn](https://www.linkedin.com/in/dilpesh-badarshahi))
- [Piyush Patel](https://www.linkedin.com/in/piyush-patel-268967166/)
- [Pratik Soni](https://www.linkedin.com/in/pratiksonidesign/)

---

<sub>Logix is an independent tool and is not affiliated with, endorsed by or sponsored by Keka Technologies. Keka is a trademark of its respective owner.</sub>
