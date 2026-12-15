# Mohammed Ashick Rahman: Cyber Security Portfolio

Personal portfolio and CV of **Mohammed Ashick Rahman**, an entry-level Penetration Tester and SOC Analyst based in Chennai, India. Open to roles in the **UAE, Saudi Arabia, Qatar and India**, and available to join immediately.

**Live site:** https://mohyhunky.github.io/ashickkk.github.io/

## About this project

A single-page, responsive portfolio built with plain HTML, CSS and a little JavaScript. There is no framework and no build step, so it loads fast and is easy to host anywhere.

### What the page contains

| Section | What it shows |
|---|---|
| Hero | Availability, target roles and an animated terminal scan of a lab MS17-010 finding |
| Stats and tools | CGPA 9.0/10, CVSS 9.8 PoC validation, 130+ LeetCode problems, scrolling tool ticker |
| Method | My assessment workflow: reconnaissance, scanning, exploit validation, detection check, report and retest |
| Experience | Project Trainee at HTC Global Services (offensive security) and AI Intern at CodSoft |
| Sample finding | Excerpt from an authorized lab assessment: SMBv1 RCE (CVE-2017-0143) with evidence and remediation |
| Projects | OWASP Juice Shop assessment, BCA Synopsis Portal & AI Studio |
| Skills and education | Offensive, defensive, scripting and backend skills; BCA at HITS; languages |
| Contact | Email, LinkedIn, GitHub, TryHackMe and LeetCode links |

## Tech and design

- HTML5 and CSS3 (custom properties, grid, `prefers-color-scheme` for light and dark themes)
- Vanilla JavaScript for the terminal animation, which respects `prefers-reduced-motion`
- Google Fonts: Fraunces, Manrope and IBM Plex Mono
- Responsive down to mobile, with visible keyboard focus and print styles

## Run locally

```bash
git clone https://github.com/mohyhunky/ashickkk.github.io.git
cd ashickkk.github.io
# open index.html in your browser, or serve it:
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy on GitHub Pages

1. Put `index.html` in the repository root.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. The site goes live at `https://<username>.github.io/<repo-name>/`, for example `https://mohyhunky.github.io/ashickkk.github.io/`.

## Customize

All content is in `index.html`. Edit the text directly. Colors are set once in the `:root` block at the top of the `<style>` tag.

## Note on the security content

The vulnerability finding shown on the site comes from an **authorized assessment of an isolated virtual machine** in a lab environment. No real organization's systems are shown.

## Contact

- Email: mohammed.ashickk@gmail.com
- LinkedIn: https://www.linkedin.com/in/ashickkk
- TryHackMe: https://tryhackme.com/p/ashickk
- LeetCode: https://leetcode.com/u/ashickkk/

© 2026 Mohammed Ashick Rahman
