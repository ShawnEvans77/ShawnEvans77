<h1 align="center">Shawn Evans</h1>

<p align="center">
  <a href="https://shawnevans.vercel.app/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=520&lines=CS+Tutor+at+Brooklyn+College;Currently+building+Socks;Open+to+software+engineering+roles" alt="CS tutor at Brooklyn College, currently building Socks, open to software engineering roles" />
  </a>
</p>

<p align="center">
  <a href="https://shawnevans.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/shawn85"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://shawnevans.vercel.app/Shawn_Evans_Resume.pdf"><img src="https://img.shields.io/badge/Resume-EA4335?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume" /></a>
</p>

---

### About me

I graduated from Brooklyn College in May 2025 with a B.S. in computer science, and I now tutor computer science students there. Before that, I was a teaching assistant for two Java courses and a software engineering intern at Barclays. I'm looking for a software engineering role.

Most of my projects started as a problem for people I know, such as my students, the other tutors and a Discord server I'm in.

---

### What I'm working on

These days I mostly work on [Socks](https://github.com/ShawnEvans77/Socks), a Windows app that fills in the timesheet PDF that Brooklyn College part-time workers hand in every two weeks. You save your weekly schedule once, and after that you only enter the days that were different. Socks then works out the hours, due date and payday.

Socks fills in the college's own form with pypdf and ReportLab. The form has no room for two shifts in one day, so Socks draws both times diagonally in the same cell. Before it makes a PDF, it checks the schedule saved in SQLite again and rejects shifts that overlap or end before they start.

For each new version, GitHub Actions runs the 169 tests and builds the installer. It then makes a real timesheet with the new build before it publishes the release. The installer doesn't need Python or an administrator password. You can [download Socks here](https://socks-download.vercel.app/).

---

### Other projects

| Project | What it does | Built with |
| :-- | :-- | :-- |
| **[Future-Study](https://github.com/kfranklyn7/Future-Study)** | Won MLH's Best Use of Snowflake prize at Brooklyn Hackday 2026, built with two teammates. It helps Brooklyn College students plan their CS courses. Our Python scrapers turned 19 bulletin PDFs and 91 syllabi into 13 Snowflake tables covering 172 courses. The app works out prerequisite rules that mix "and" with "or", so the degree map shows which courses a student can take next. | Python, Snowflake Cortex AI, Go, React |
| **[Maple](https://cisc-1115.vercel.app/)** | A study site for CISC 1115, Brooklyn College's intro Java course. It has 58 questions from 5 past finals with worked solutions. I rewrote Java's printf and String methods in TypeScript and checked them against Java 25 output. Its algorithm visualizer highlights the line of Java that is running. | React, TypeScript, Vite, Vitest |
| **[Marnie](https://github.com/ShawnEvans77/marnie-bot)** | A Discord bot with 21 commands that a 15-member server uses every day. It runs 24/7 in Docker on Render. It checks every lookup against local CSVs of 1,350 Pokémon, 936 moves, 2,222 items and 373 abilities, and it uses fuzzy matching to fix typos before it calls PokeAPI. | Python, discord.py, pandas, Pillow, Docker |

There's more detail and screenshots on my [portfolio](https://shawnevans.vercel.app/).

---

### Tools I use

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=java,py,ts,js,c,cpp,react,vite,flask,sqlite,mongodb,docker,git,vercel&perline=7" alt="Java, Python, TypeScript, JavaScript, C, C++, React, Vite, Flask, SQLite, MongoDB, Docker, Git, Vercel" />
  </a>
</p>

<p align="center">Brooklyn, NY</p>
