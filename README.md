<h1>Hey, I'm Iman 👋</h1>

<a href="https://hhhelpstudio.com">
  <img src="assets/tagline.svg" alt="Websites that feel like places. Web, design and AI systems in Bali. From mockup to live site, no handoff." />
</a>

I run [HHHELP Studio](https://hhhelpstudio.com), a one-person studio in Bali. I build websites for boutique hotels, villas, tour operators and wellness brands, plus the AI and automation systems that run behind them.

I design it, then build it myself, so nothing gets lost between the mockup and the live site. Opi, my handsome black cat, supervises from the keyboard.

> **Losing bookings to a slow site, or buried in admin?** I build the fix: fast direct-booking sites, and systems that take the busywork off your desk. [Let's talk](mailto:hello@hhhelpstudio.com).

| **30+** | **98+** | **< 2.5s** |
|:---:|:---:|:---:|
| projects shipped | web score | PageSpeed load |

### What I work with

![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=flat&logo=canva&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat&logo=wordpress&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=claude&logoColor=white)

<details>
<summary>Plus the rest of the toolbox</summary>
<br>

WordPress block themes (theme.json, Site Editor), ACF, custom WordPress plugins, Elementor, Bricks, Wix/Velo, GoHighLevel, Stripe, Gumroad, three.js, Google Maps Platform, the Gemini API, the Telegram Bot API and MCP servers.

</details>

### Things I've built

<sub>Tap any project to expand.</sub>

<details open>
<summary><b>Command Center</b>: my studio's back office, run by AI agents</summary>
<br>

One dashboard for every client. It reads the inboxes, indexes Drive, keeps tasks and a searchable library, drafts emails for my approval, and nudges me through Sora, an assistant on Telegram. Claude works inside it through its own MCP server, so every session starts with the right context instead of a blank page.

- Approval first: agents read and draft, nothing sends, posts or spends without my OK
- MCP server on Supabase Edge Functions, with OAuth and a tool allowlist per client
- Library search by words and by meaning, in English and Indonesian
- Agent jobs on the Claude API with a budget cap per job, cheap model by default

**Stack:** Supabase (Postgres, Edge Functions, cron), Cloudflare Workers, Vercel, Claude API, Gmail API, Telegram Bot API · Private repo, happy to demo it on a call.

</details>

<details>
<summary><b>Client work</b>: 7 live sites, designed and built by me</summary>
<br>

- **[Travel Point Indonesia](https://travelpoint-indonesia.com/)**: tour operator, 39 tour pages on a custom block theme. Web inquiries up 10% since launch.
- **[Warisan Agency Bali](https://warisan-agency-bali.com/)**: boutique real estate. Built in 8 weeks.
- **[Chalet Edelweiss](https://chaletedelweiss.fr/)**: alpine rental with booking. Built in 4 weeks.
- **[Nebula Entrepreneur Space](https://nebula.training/)**: co-working space. Built in 3 weeks.
- **[Adon Capital](https://adoncapital.com/)**: private equity firm. Built in 3 weeks.
- **[Techxcellent](https://techxcellent.co.uk/)**: London IT services, web and SEO. Built in 3 weeks.
- **[Peoties Wholesome Wave](https://peoties.com/)**: wellness community platform. Ongoing.

Full case studies at [hhhelpstudio.com](https://hhhelpstudio.com).

</details>

<details>
<summary><b>Doorbook</b>: a web app that fixes house rules for short-term rental hosts</summary>
<br>

My own product. A free scanner checks a host's house rules, and the paid app rewrites them and adds a ready-to-use host handbook: quick replies, a guest house manual and a fact sheet. One-time payment, three plans.

- Free scanner as the front door, with a lazy-loaded three.js door in the hero
- Gumroad sales flow into Supabase, access by plan, and a "Move up" button that charges only the difference

**Stack:** Cloudflare Pages, Supabase, Gumroad, three.js · [Visit →](https://kit.hhhelpstudio.com)

</details>

<details>
<summary><b>Booking widget</b>: direct bookings on a Wix site, no commission</summary>
<br>

Built for a holiday rental owner who was tired of paying platform fees, now turning into a general product. Guests pick dates, see the real price and book; the owner gets it by email.

- Seasonal pricing, minimum stay and cleaning fee
- Date blocking, including dates already booked on Airbnb
- Velo backend with HTTP functions and owner emails

**Stack:** Wix Velo, JavaScript

</details>

<details>
<summary><b>hhhelpstudio.com</b>: my studio site, moved off Elementor onto a custom block theme</summary>
<br>

Rebuilt as an exact copy of the Elementor version first, then improved on top, so visitors never saw a broken page. Page text lives in fields, so content stays easy to edit while the layout stays fixed.

- theme.json and the Site Editor, no page builder
- Case studies as a custom post type with ACF fields, plus the Journal
- Interactive 3D window on the homepage (three.js, about 185 KB)
- Split header whose logo and menu change colour along the page, readable on any background

**Stack:** WordPress, PHP, theme.json, ACF, three.js · [Visit →](https://hhhelpstudio.com)

</details>

<details>
<summary><b>Website Score Tool</b>: a free AI website audit that emails you a full report</summary>
<br>

Pick your industry and answer a few questions, including ones the AI writes for your type of business, then get a score, tailored recommendations and a full report in your inbox. A fallback model keeps it running when the primary one doesn't, and every submission is logged.

**Stack:** PHP, JavaScript, Gemini API · [Try it →](https://hhhelpstudio.com/website-score/)

</details>

<details>
<summary><b>ppplaces</b>: a playful trip planner that turns saved places into a walkable day</summary>
<br>

Collect places by mood, drop them onto a day, hit "optimize," and get a realistic route, then hand it off to Google or Apple Maps. Specced and built solo, PRD first.

- Server-side Google Places proxy with field masking and caching, so the secret key never reaches the browser
- Per-IP rate limiting on Cloudflare KV to cap API costs
- Supabase Postgres with Row Level Security and guest sessions
- Keyless demo mode: swappable map and storage adapters, so anyone can try it without an account
- Arrival stamps, a hand-drawn mascot (Walkie), and a desktop two-pane layout

**Stack:** vanilla JS (typed with JSDoc + tsc), Cloudflare Pages Functions, Supabase, Google Maps / Leaflet · [Live demo →](https://ppplaces.pages.dev) · [View repo →](https://github.com/hhhelpstudio/ppplaces)

</details>

<details>
<summary><b>Kelana</b>: a travel passport that lives in your wallet <i>(Web3)</i></summary>
<br>

A concept loyalty program for slow travel in Bali. Connect any wallet, check in at a stay by signing a message, and collect rubber-stamp visas toward free nights. No gas, no tokens.

- EIP-712 typed-data check-ins, verified before stamping (local signer recovery first, ERC-1271 / ERC-6492 fallback for smart wallets)
- EIP-6963 wallet discovery with a custom picker on the native Popover API, no modal library
- Hydration-safe wallet state, per-address stamp storage synced across tabs

**Stack:** Next.js 16, TypeScript, Tailwind v4, wagmi, viem · [Live demo →](https://kelana-orcin.vercel.app/) · [View repo →](https://github.com/hhhelpstudio/kelana)

</details>

<details>
<summary><b>Crypto signal bot</b>: a Python bot that grades its own trades <i>(private)</i></summary>
<br>

Reads live Bybit market data, routes it through a regime detector into multiple strategies, logs every signal, and scores its win rate and expectancy against a verified baseline. Sends a weekly briefing on my Telegram.

**Stack:** Python, Bybit API, Telegram Bot API · Happy to demo it on a call.

</details>

<details>
<summary><b>Membership funnels</b>: pricing architecture and checkout flows that convert</summary>
<br>

Tiered membership structures, conversion-led landing pages with pricing toggles, and multi-tier Stripe checkout flows, built in GoHighLevel with custom code where the platform falls short. I've built the same in other CMSs and client-owned platforms too.

</details>

### Currently

- Writing the [Journal](https://hhhelpstudio.com/journal/): direct bookings, site speed and systems for small hospitality brands
- Launching Doorbook's first ad test at the end of December
- Building AI and automation systems for retainer clients

<details>
<summary>Off the clock</summary>
<br>

Charting markets I probably shouldn't be charting, playing games, reading books and mangas, and arranging my desk for good feng shui. Bali-based, Opi-supervised.

</details>

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/imanrafief)
[![Instagram](https://img.shields.io/badge/@hhhelpstudio-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/hhhelpstudio)
[![Website](https://img.shields.io/badge/hhhelpstudio.com-000000?style=flat&logo=googlechrome&logoColor=white)](https://hhhelpstudio.com)
[![Email](https://img.shields.io/badge/hello@hhhelpstudio.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:hello@hhhelpstudio.com)
