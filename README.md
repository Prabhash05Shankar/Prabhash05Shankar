<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3DDC84,100:7F52FF&height=200&section=header&text=Prabhash%20Shankar&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Android%20%E2%80%A2%20Full%20Stack%20%E2%80%A2%20GenAI%20%26amp%3B%20Agentic%20Apps&descAlignY=56&descSize=18" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=3DDC84&center=true&vCenter=true&width=650&lines=Android+Developer+%40+Ubuy+%F0%9F%93%B1;Kotlin+%7C+Flutter+%7C+Node.js+%7C+FastAPI;Building+GenAI+%26+agentic+apps+%F0%9F%A4%96;I+ship+complete+products%2C+end+to+end+%F0%9F%9A%80" alt="Typing SVG" /></a>

<p>
  <a href="https://prabhash.site/"><img src="https://img.shields.io/badge/Portfolio-prabhash.site-3DDC84?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/shankar-prabhash/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Jaipur,_India-FF6F00?style=for-the-badge&logo=googlemaps&logoColor=white"/>
  <img src="https://komarev.com/ghpvc/?username=Prabhash05Shankar&style=for-the-badge&color=7F52FF&label=Profile+Views"/>
</p>

</div>

---

## 🧑‍💻 About Me

```kotlin
data class Developer(
    val name: String = "Prabhash Shankar",
    val role: String = "Android Developer @ Ubuy Inc.",
    val alsoBuilds: List<String> = listOf("Full Stack Web", "GenAI & Agentic Apps"),
    val location: String = "Jaipur, India 🇮🇳",
    val education: List<String> = listOf("MCA, Amity University", "BCA, St. Hopkins College"),
    val ships: List<String> = listOf(
        "Mobile apps in Kotlin & Flutter",
        "Backends in Node.js & Python FastAPI",
        "Serverless web apps"
    ),
    val darkMode: Boolean = true // always.
)
```

I ship **complete products**, from the mobile app to the backend to deployment. I work on Android for an app with **10L+ downloads**, built a **Flutter CRM** and led its **PostgreSQL migration** with CI/CD, and I use **multi-agent AI workflows** to deliver faster and better.

---

## 💼 Experience

### 📱 Android Developer, **Ubuy Inc.** · *Jan 2024 – Present*
- Build and maintain features on a global e-commerce Android app with **10L+ downloads** and a **4.2★ rating**, using Kotlin, MVVM, Clean Architecture and Dagger Hilt.
- Reduced the crash rate from **0.85% to 0.45%** through Crashlytics analysis and root-cause fixes.
- Migrated legacy Java modules to Kotlin (**~4–5 MB smaller app**), contributed to the **Compose migration**, and improved push click-through rate by **10–20%** with Firebase FCM.

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=kotlin,java,dart,js,python,postgres&theme=dark" />

**Mobile**

<img src="https://skillicons.dev/icons?i=androidstudio,flutter,react,firebase&theme=dark" />

**Backend & Web**

<img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,mongodb,redis,jest&theme=dark" />

**DevOps & Tools**

<img src="https://skillicons.dev/icons?i=git,github,githubactions,cloudflare,vercel,gradle&theme=dark" />

<br/>

![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Hilt](https://img.shields.io/badge/Hilt-3DDC84?style=flat-square&logo=android&logoColor=white)
![Coroutines](https://img.shields.io/badge/Coroutines-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983?style=flat-square&logo=square&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-FF6F00?style=flat-square)
![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=flat-square&logo=ktor&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Agentic Workflows](https://img.shields.io/badge/Agentic%20Workflows-8A2BE2?style=flat-square)
![Apify](https://img.shields.io/badge/Apify-97D700?style=flat-square&logo=apify&logoColor=black)
![Firecrawl](https://img.shields.io/badge/Firecrawl-FF4500?style=flat-square)
![Crashlytics](https://img.shields.io/badge/Crashlytics-FFCA28?style=flat-square&logo=firebase&logoColor=black)

</div>

---

## 🚀 Featured Projects

### 🏍️ [RideLink](https://github.com/Prabhash05Shankar/ridelink): DIY Android Auto-style Dashboard for Bikes 🆕
`Kotlin` `Android` `OpenStreetMap` `Bluetooth` `Notification Listener`

- An **Android Auto-style riding screen**: live map with **turn-by-turn navigation** on 2/3, current song and live notifications on 1/3.
- **Glove-friendly and sunlight-readable**, with music control, calls and messages while riding.
- Works on **one phone**, or **two phones** (one mounted, one in the pocket or with the pillion) that find each other and connect automatically.
- Maps, routing and search use **free OpenStreetMap services**: no API keys.

---

### 🔎 Lead Scraper: Automated B2B Lead Generation
[![Live](https://img.shields.io/badge/Live%20Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://lead-scraper-dusky.vercel.app/)
`Python` `FastAPI` `Apify` `Firecrawl` `Upstash Redis` `Vercel` `Claude AI`

**1. Find businesses**
- Searches **Google Maps** by keyword and location and pulls out emails, phone numbers and social links.
- Uses **Apify + Firecrawl** with a free fallback fetcher, behind a **stateless Vercel serverless API**: long jobs return immediately and the browser polls for results.
- Server-side auth, **per-IP rate limits** (Upstash Redis), API keys kept off the client, and **Excel reports**.

**2. Find buyers** 🆕
- Type what you sell (e.g. *"website developer"*) and it finds posts from people **asking for it** on **Reddit, LinkedIn, Facebook, Quora, Instagram and X**.
- Labels each post as **buyer, seller or job ad** and gives each buyer a **score**.
- Writes a **ready-to-send reply** for each buyer.
- Works **free**; **Claude AI** is optional.

---

### 📊 Lead Scorer: Lead Prioritisation & Outreach Channel Recommender
[![Live](https://img.shields.io/badge/Live%20Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://lead-scorer-phi.vercel.app/)
`Python` `FastAPI` `Apify` `openpyxl` `JavaScript` `Vercel`

- Scores uploaded leads (Excel/CSV) **0–100** with a **weighted model** (contactability, reputation, social reach) whose weights you can adjust live.
- A **rule-based engine** recommends the **best outreach channel** for each lead (WhatsApp, call, email, Instagram, LinkedIn) and tells B2B from B2C.
- Checks **Instagram/Facebook followers** via Apify with cost caps. Works hand in hand with Lead Scraper.

---

### 🧾 MasterBrains: CRM & Outreach Platform for Chartered Accountants
`Flutter` `Dart` `Node.js` `Express` `PostgreSQL` `FCM` `Cloudflare Tunnel` `Gmail API`

- Cross-platform **Flutter admin app** with **30+ screens** for searching, managing and contacting a database of CA profiles: filtered search, bulk selection, **role-based access** and team management.
- **Bulk WhatsApp & email campaigns**, a conversation inbox, and **FCM push notifications** for incoming replies.
- **Led the backend migration** from Azure Functions + MongoDB to **Express + PostgreSQL** (no ORM), with a MongoDB-to-SQL query layer and a field-by-field verified data migration.
- Matched the old backend on a **~190-case Jest/Supertest** suite; self-hosted in production behind **Cloudflare Tunnel** with auto-deploy, pre-release tests and **automatic rollback**.

---

### More on GitHub

<table>
<tr>
<td width="50%" valign="top">

#### 🔐 [Password Manager](https://github.com/Prabhash05Shankar/PasswordManager)
A secure, modern **Jetpack Compose** password manager with encrypted storage and biometric unlock.

`Kotlin` `Compose` `Encryption`

</td>
<td width="50%" valign="top">

#### 🍽️ [DineFlow SaaS](https://github.com/Prabhash05Shankar/DineFlowSAAS)
QR-based restaurant ordering SaaS. Customers scan, browse and order straight from the table.

`SaaS` `QR Ordering`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🩺 [droid-doctor](https://github.com/Prabhash05Shankar/droid-doctor)
Crash triage for Android, built for AI coding agents. An **MCP server + CLI** that retraces R8 crashes with `mapping.txt`, groups duplicates and points to the culprit line.

`Kotlin` `MCP` `Android`

</td>
<td width="50%" valign="top">

</td>
</tr>
</table>

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Prabhash05Shankar&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Prabhash05Shankar&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=Prabhash05Shankar&theme=tokyonight&hide_border=true" />

</div>

---

## 🎓 Education

| Degree | Institution | Years |
|---|---|---|
| **Master of Computer Applications (MCA)** | Amity University, Jaipur | 2022 – 2024 |
| **Bachelor of Computer Applications (BCA)** | St. Hopkins College, Bengaluru | 2019 – 2022 |

---

## ⚡ Fun Facts

- ☯️ Clean code, cleaner spiritual path. Happy to talk tech *or* the Bhagavad Gita.
- ☕ Powered by caffeine and Dry Awla 🍇
- 🐟 Keeping a Betta fish alive. Still going strong.
- 🤖 I build apps with AI agents, and apps that *are* AI agents.

---

<div align="center">

### 🤝 Let's Connect

Got a project idea, a code challenge, or just want to talk tech?

<a href="https://prabhash.site/"><img src="https://img.shields.io/badge/Visit%20my%20Portfolio-3DDC84?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/shankar-prabhash/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F52FF,100:3DDC84&height=120&section=footer" width="100%"/>

</div>
