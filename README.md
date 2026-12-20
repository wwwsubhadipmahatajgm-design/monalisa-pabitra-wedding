# বিয়ের নিমন্ত্রণ পত্র — মোনালিসা ও পবিত্র

A traditional **pure Bengali** digital wedding invitation website crafted for **Monalisa Mahata** (`মোনালিসা মাহাত`) and **Pabitra Mahata** (`পবিত্র মাহাত`), styled with warm ivory/parchment surfaces, sindoor crimson, antique gold, *Tiro Bangla* typography, automatic dark mode, and custom inline SVG animations.

## Event Details

| Event | Date | Bengali Date | Time | Venue |
| :--- | :--- | :--- | :--- | :--- |
| **শুভ বিবাহ (Wedding)** | Monday, 22 February 2027 | ৯ ফাল্গুন ১৪৩৩ | ১১:৫১ PM (রাত্রি ১১:৫১ মিনিট) | মেঘদূত লজ, ঝাড়গ্রাম, পশ্চিমবঙ্গ ৭২১৫০৭ |
| **বৌভাত / প্রীতিভোজ (Reception)** | Tuesday, 23 February 2027 | ১০ ফাল্গুন ১৪৩৩ | ৭:০০ PM (সন্ধ্যা ৭:০০ টা থেকে) | মানিকপাড়া অডিটোরিয়াম, মানিকপাড়া, ঝাড়গ্রাম, পশ্চিমবঙ্গ ৭২১৫১৩ |

- **Reception Directions**: https://maps.app.goo.gl/9AJxJsPZNxhtKpj68

## Families

- **কনেপক্ষ (Bride's Family)**
  - বাবা ও মা: শ্রী বরেন চন্দ্র মাহাত ও শ্রীমতী পূর্ণিমা মাহাত
  - দাদা: শুভদীপ মাহাত
- **বরপক্ষ (Groom's Family)**
  - বাবা ও মা: শ্রী মানিক চন্দ্র মাহাত ও শ্রীমতী কল্পনা মাহাত
  - দাদা ও বৌদি: জয়দীপ মাহাত ও শ্রীমতী রিনা মাহাত

## Features

- **100% Bengali Edition (`lang="bn"`)**: Every visible label, date, button, ritual, calendar event, and live countdown digit (`০–৯`) is in Bengali.
- **Opening Curtain Gate**: Maroon gold-dotted double doors featuring `॥ শ্রী শ্রী প্রজাপতয়ে নমঃ ॥`, the traditional *Bibah Mantra* (*যদিদং হৃদয়ং তব...*), and a glowing circular gold seal with **`মোনালিসা / ও / পবিত্র`**.
- **Hero Section**: Woven crimson-and-gold *paar* borders, swaying mango-leaf & marigold *toran*, swinging marigold *ladi* garlands, floating golden sparkles, rotating *alpana mandala* with **`মোনালিসা / ও / পবিত্র`** locked to the exact mathematical center, and flickering *mangal pradip* clay diyas.
- **Couple Introduction & *Palki***: Seamlessly blended watercolor cartoon portraits (`bride.jpg` and `groom.jpg`) above the couple's names and parents, plus an animated traditional Bengali ***Palki* (পালকি)** gliding across the bottom of the section.
- **Arch Event & Venue Cards**: Two Bengali arch-topped cards with working **পথনির্দেশ** (Google Maps) and **ক্যালেন্ডারে যোগ করুন** (Google Calendar) buttons.
- **Animated Rituals & 3D Diorama Stage**:
  - 5 custom animated SVG ritual medallions (`বরণ`, `শুভদৃষ্টি`, `মালাবদল`, `সম্প্রদান ও সাতপাক`, `সিঁদুর দান`).
  - A **3D dynamic Kalighat-pat / Bengali folk-art ritual storyteller** inside a scalloped white *alpana* arch with swaying yellow marigold garland and green *kolagach* (banana tree), full-body side-profile bride and groom acting out all 5 rituals dynamically, live pointer/touch tilt parallax, lighting sheen, 3D elliptical *Saat Paak* orbit, and a minimalist 5-dot arrow track (no explicit step text).
- **Live Bengali Countdown**: Real-time countdown to `22 February 2027, 11:51 PM IST` rendered in Bengali numerals (`০–৯`).
- **Tagore Wedding Song**: Features Rabindranath Tagore's *‘দুইটি হৃদয়ে একটি আসন’*.
- **Interactive Effects**:
  - Background music (`20261220_161638.m4a`) starts automatically on opening, with a floating play/mute toggle and a built-in Web Audio shehnai fallback.
  - **Click/tap anywhere** to bloom a Bengali flower with a soft radial petal burst.
  - **`আশীর্বাদ বর্ষণ করুন`** button triggers 40 falling marigold/rose petals and pulses all *pradip* lamps with a golden glow.
  - Scroll-linked floral vines along both viewport edges.
- **Responsive & Accessible**: Clean on mobile and desktop, supports system dark mode and `prefers-reduced-motion`, and includes Open Graph / Twitter preview metadata.

## Project Files

| File | Required | Description |
| :--- | :---: | :--- |
| `index.html` | Yes | Complete self-contained HTML, CSS, inline SVG artwork, and JavaScript. |
| `bride.jpg` | Yes | Watercolor cartoon portrait for the bride (`560×560`). |
| `groom.jpg` | Yes | Watercolor cartoon portrait for the groom (`560×560`). |
| `20261220_161638.m4a` | Yes | Background wedding audio track (AAC/MP4, loops automatically). |
| `preview.jpg` | Yes | Open Graph / WhatsApp link preview card image (`1200×630`). |
| `couple.jpg` | Optional | Unused couple portrait kept in the folder (previously shown on the hero). |

## Host on GitHub Pages

1. Create a new **Public** repository on [github.com](https://github.com/) (e.g., `monalisa-pabitra-wedding`).
2. Click **uploading an existing file** and upload all 5 required files (`index.html`, `bride.jpg`, `groom.jpg`, `20261220_161638.m4a`, `preview.jpg`) into the root folder, then click **Commit changes**.
3. Open **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. After 1–2 minutes, your live URL will appear at:
   ```text
   https://<your-github-username>.github.io/<repo-name>/
   ```

> **Tip for WhatsApp & Social Previews:** WhatsApp, Facebook, and X require a full `https://` URL for `og:image` and `twitter:image`. Once your site is live, update `content="preview.jpg"` in `index.html` to `content="https://<your-github-username>.github.io/<repo-name>/preview.jpg"`.

## Local Preview

Double-click `index.html` to open it directly in any modern browser.
