
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:8b1e3f&height=200&section=header&text=Hi%20There!%20I'm%20Binusha%20👋&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=35" />

<a href="https://github.com/Binusha25Liyanage">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=8B1E3F&center=true&vCenter=true&width=600&lines=Full-Stack+Developer;Software+Engineering+Undergraduate+%40+NIBM;Building+Production-Grade+Systems;Turning+Coffee+into+Code+%E2%98%95" alt="Typing SVG" />
</a>

</div>

---

### 🚀 About Me

- 🎓 BSc (Hons) Software Engineering undergraduate, NIBM, Kurunegala, Sri Lanka
- 💼 Software development intern at **Lakmee Holdings PLC** — data analytics & internal systems
- 🌱 Focused on full-stack development, AI integration, and desktop automation tools
- 🛠️ I build things that solve real problems, not just tutorials

---

### 🧰 Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=js,python,java,dart,php,html,css,react,nodejs,express,postgres,mysql,redis,flutter,git,github&theme=dark" />
</p>

---

### 📌 Featured Projects

<table>
<tr>
<td width="50%">

**🌸 [CATTLEYA](https://github.com/Binusha25Liyanage/cattleya)**
Full-stack batik e-commerce platform with AI-generated custom designs, real-time admin chat, and order management. Next.js + Node.js + PostgreSQL.

</td>
<td width="50%">

**🏷️ [Palladion Asset Tracking](https://github.com/Binusha25Liyanage/Palladion-AssetTracking-System)**
Internal asset registering & management system built for Lakmee Exports Lanka during my internship.

</td>
</tr>
<tr>
<td width="50%">

**⚙️ [C-H-I-M-E-R-A](https://github.com/Binusha25Liyanage/C-H-I-M-E-R-A)**
Desktop automation platform for FMCG sales ops — itinerary tracking, route reporting, and browser automation for a legacy SFA system with no API.

</td>
<td width="50%">

**✈️ [Project Ravana](https://github.com/Binusha25Liyanage/Project-Ravana)**
Desktop app fusing live flight status with airport weather, pushing native OS notifications for delays, gate changes, and cancellations.

</td>
</tr>
<tr>
<td width="50%">

**💻 [SyntaxLab+](https://github.com/Binusha25Liyanage/SyntaxLab)**
MERN coding-academy platform — Monaco live editor, GPT-4o-mini AI tutor, XP/badges/leaderboards, admin panel.

</td>
<td width="50%">

**🌐 [Portfolio](https://github.com/Binusha25Liyanage/Portfolio)**
My personal developer portfolio — clean UI, smooth UX, showcasing projects and skills.

</td>
</tr>
</table>

---

### 📈 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Binusha25Liyanage&show_icons=true&theme=radical&hide_border=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Binusha25Liyanage&layout=compact&theme=radical&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Binusha25Liyanage&theme=radical&hide_border=true" />
</p>

---

### 🐍 Contribution Snake

<p align="center">
  <img src="https://raw.githubusercontent.com/Binusha25Liyanage/Binusha25Liyanage/output/github-contribution-grid-snake-dark.svg" />
</p>

> Setup note: this image won't render until the snake workflow (included separately) runs once — see setup steps below.

---

### 📫 Connect with Me

<p align="left">
  <a href="https://github.com/Binusha25Liyanage"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <!-- add LinkedIn / email badges here -->
</p>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:8b1e3f&height=100&section=footer" />
</div>

name: Generate Snake Animation

on:
  schedule:
    - cron: "0 */6 * * *"    # runs every 6 hours
  workflow_dispatch: {}       # lets you trigger it manually
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write
    runs-on: ubuntu-latest
    steps:
      - name: Generate snake game from GitHub contribution grid
        uses: Platane/snk@v3
        with:
          github_user_name: Binusha25Liyanage
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push output to the "output" branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
