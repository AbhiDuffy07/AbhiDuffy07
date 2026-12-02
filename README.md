<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:6366F1,100:A855F7&height=200&section=header&text=Abhay%20Sharma&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI%20Product%20Engineer%20%C2%B7%20Full-Stack%20%26%20Mobile%20Developer&descSize=18&descAlignY=58" alt="Abhay Sharma" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/AbhiDuffy07">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=650&lines=I+build+AI+products+people+can+trust+%F0%9F%A4%96;React+Native+%2B+FastAPI+%2B+Supabase+%F0%9F%93%B1;AI+picks+from+real+data.+Rules+check+it.+%E2%9C%85;Final-year+CSE+%C2%B7+Bengaluru+%C2%B7+2027+%F0%9F%8E%93" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abhay-sharma-127034301/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:abhaysharma.1067@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/AbhiDuffy07/LeetCode"><img src="https://img.shields.io/badge/LeetCode-150%2B_solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <img src="https://komarev.com/ghpvc/?username=AbhiDuffy07&style=for-the-badge&color=6366F1&label=Profile+views" alt="Profile views" />
</p>

---

## 👋 About me

```yaml
name:      Abhay Sharma
studying:  B.E. Computer Science · Atria Institute of Technology · graduating 2027
based_in:  Bengaluru, India
building:  VoyageHub, an AI travel planner for students on a budget
believes:  "The AI should never show users something that isn't true."
looking_for: 2027 internships (with PPO) and graduate roles in Bengaluru
```

---

## 🔨 Now building: VoyageHub v2

Pick a city, days, budget and interests, and get a day-by-day plan you can actually follow.

```text
 open data ──► catalogue pipeline ──► verified places & day blocks (static JSON)
                                              │
 user request ──► FastAPI ──► AI picks block IDs only ──► schema check ──► rule check
                                   │                                          │
                         Groq → Gemini → OpenRouter                  fails? one repair,
                         (timeouts, one time budget)                 then rules-only plan
```

| | |
|---|---|
| 🧭 **No invented facts** | The AI chooses from a catalogue built from Wikivoyage, Wikidata and OpenStreetMap, and only writes short notes. |
| ✅ **Every answer checked** | Schema + rules (days, IDs, time caps, no prices or clock times in AI text). One repair, then a rules-only planner. |
| 🛡️ **Fails safely** | Provider fallback chain, timeouts, cache keys with every input, idempotent saves, row-level security on every table. |
| 🧪 **Tested** | 800+ tests across the React Native app and the FastAPI backend, run in CI. |

---

## 📌 Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>✈️ <a href="https://github.com/AbhiDuffy07/VoyageHub-v2">VoyageHub v2</a></h3>
      Rebuild of my AI travel planner, Android first.<br/><br/>
      <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
      <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <h3>🗺️ <a href="https://github.com/AbhiDuffy07/voyagehub-catalogue">voyagehub-catalogue</a></h3>
      Turns open data into verified places, photos and day blocks. Every row keeps its source and licence. 1,400+ tests.<br/><br/>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/Wikidata-006699?style=flat-square&logo=wikidata&logoColor=white" />
      <img src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌍 <a href="https://github.com/AbhiDuffy07/AICTE-Batch7-VoyageHub">VoyageHub v1</a></h3>
      Gemini writes the itinerary from a list of real attractions. Live maps and booking links. Deployed on Vercel + Render.<br/><br/>
      <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" />
      <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
      <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" />
      <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <h3>🛒 <a href="https://github.com/AbhiDuffy07/SwiftCart">SwiftCart</a></h3>
      E-commerce app with auth, order tracking, Stripe payments, wishlist and an offline cart.<br/><br/>
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
      <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 <a href="https://github.com/AbhiDuffy07/Viva_eLib">Viva eLib</a></h3>
      Library system with role-based APIs, borrowing queue, late fees and an admin dashboard.<br/><br/>
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
      <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <h3>🧩 <a href="https://github.com/AbhiDuffy07/LeetCode">LeetCode</a></h3>
      150+ problems solved: my DSA practice, kept in one place.<br/><br/>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
      <img src="https://img.shields.io/badge/DSA-6366F1?style=flat-square" />
    </td>
  </tr>
</table>

---

## 🤖 How I build with AI

I use **Claude Code** every day, with written rules it has to follow: plan first, tests first, never guess data, ask before adding a dependency or touching the database. AI writes a lot of the code; **I read it, run it, test it and own it.** What went wrong in v1 shaped how v2 is built.

---

## 💼 Experience

- **Android App Developer Intern**, ISKCON Bangalore IT Dept · Aug–Nov 2025<br/>
  React Native e-commerce app (Redux Toolkit, JWT, filters, persistent cart), 7+ screens on Android and iOS.
- **AI/ML Intern**, Edunet Foundation × IBM SkillsBuild (AICTE) · Jan–Feb 2026<br/>
  VoyageHub v1 features: destination pages, gallery, favourites, an Android scroll fix.

📄 **Research:** co-author of *Quantum Network Intrusion Detection System: A Controlled Evaluation with Ablated Controls* (accepted).

---

## 🛠️ Tech I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,py,java,cpp,react,redux,nodejs,express,fastapi,flask,django&perline=12" alt="Languages and frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,mysql,mongodb,firebase,git,githubactions,vercel,androidstudio,postman&perline=12" alt="Data and tools" />
</p>

<p align="center"><b>Learning now:</b> image and video model APIs · async job queues · Docker · system design</p>

---

## 📊 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=AbhiDuffy07&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=AbhiDuffy07&theme=tokyo-night&hide_border=true&area=true&radius=10" alt="Contribution graph" width="100%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AbhiDuffy07/AbhiDuffy07/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AbhiDuffy07/AbhiDuffy07/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/AbhiDuffy07/AbhiDuffy07/output/github-snake.svg" alt="Snake eating my contributions" />
  </picture>
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:A855F7,50:6366F1,100:0EA5E9&height=120&section=footer" alt="" width="100%" />
</p>
