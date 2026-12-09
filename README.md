<div align="center">

<img src="https://raw.githubusercontent.com/alexandra-seredkina/alexandra-seredkina/main/assets/banner.jpg" alt="Aleksandra Seredkina — Application Security Engineer" width="100%">

<br><br>

<a href="https://personal-site-omega-six-53.vercel.app/"><img src="https://img.shields.io/badge/Website-personal--site-141724?style=for-the-badge&logo=vercel&logoColor=ff3358" alt="Website"></a>
<a href="https://personal-site-omega-six-53.vercel.app/cv/Aleksandra_Seredkina_CV.pdf"><img src="https://img.shields.io/badge/CV-Download_PDF-ff3358?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV"></a>
<a href="https://www.linkedin.com/in/alexandra-seredkina/"><img src="https://img.shields.io/badge/LinkedIn-Profile-141724?style=for-the-badge&logo=linkedin&logoColor=a35bff" alt="LinkedIn"></a>
<a href="https://tryhackme.com/p/Meowness"><img src="https://img.shields.io/badge/TryHackMe-Top_2%25-141724?style=for-the-badge&logo=tryhackme&logoColor=3ddc97" alt="TryHackMe Top 2%"></a>
<a href="https://t.me/meownesss"><img src="https://img.shields.io/badge/Telegram-@meownesss-141724?style=for-the-badge&logo=telegram&logoColor=ff3358" alt="Telegram"></a>
<a href="mailto:itsec.seredkina@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-141724?style=for-the-badge&logo=gmail&logoColor=a35bff" alt="Email"></a>

</div>

---

### `// about`

<table>
<tr>
<td valign="middle">

**4+ years** of building production software — now I break it so it stays unbroken.  
I understand the code and the architecture, not just the exploits.

- **Web & API pentesting** — OWASP Top 10, IDOR, broken authentication & access control, JWT/OAuth, business logic bugs
- **Secure code review & threat modeling** — architecture reviews, secure-by-design guidance, developer coaching
- **DevSecOps** — GitLab CI/CD & GitHub Actions pipelines: Semgrep SAST, CodeQL, SCA, secret detection on every MR
- **Hardening** — strict CSP, rate limiting, security headers, Nginx, UFW, SSH policies, 2FA & access audits

`Tbilisi, Georgia · remote-friendly`

</td>
<td width="220" valign="middle" align="center">

<img src="https://raw.githubusercontent.com/alexandra-seredkina/alexandra-seredkina/main/assets/about.png" alt="Aleksandra Seredkina" width="205">

</td>
</tr>
</table>

---

### `// projects`

| Project | Description | Stack |
| :--- | :--- | :--- |
| **[ShadowBox](https://github.com/alexandra-seredkina/ShadowBox-Backend)**<br>[Backend](https://github.com/alexandra-seredkina/ShadowBox-Backend) · [Frontend](https://github.com/alexandra-seredkina/ShadowBox-Frontend) | Self-hosted anonymous email service with per-site aliases and zero phone requirement. Messages are encrypted on arrival so the server holds only ciphertext; keys stay in the browser. | `NestJS` `Next.js` `PostgreSQL` `Docker` `Nginx` `libsodium` |
| **[Personal site & blog](https://personal-site-omega-six-53.vercel.app/)** | Portfolio and trilingual MDX blog built as a security exercise: strict nonce-based CSP, zero cookies, zero third-party scripts, automated a11y checks, Gitleaks + Semgrep + CodeQL in CI. | `Next.js` `TypeScript` `Strict CSP` `Playwright` |
| **[My-Own-TCP-IP](https://github.com/alexandra-seredkina/My-Own-TCP-IP)** | User-space TCP/IP stack written in Rust on top of `/dev/net/tun` to explore networking from the packet layer up, documented as a step-by-step engineering diary. | `Rust` `Linux` `TUN` `Networking` |

---

### `// ctf & certifications`

**Certifications**
- **[PT1 — Penetration Tester](https://assets.tryhackme.com/certification-certificate/69f5a30b47ac3c1ea4c5a76b.pdf)** · TryHackMe *(05/2026)*
- **[Web Fundamentals](https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-QR2EWBCKM4.pdf)** & **[Jr Penetration Tester](https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-45EFJZY1GU.pdf)** · TryHackMe

**Recent CTFs**
- **FAUST CTF 2026** *(Attack-Defense)* — Team OpSec · **47th / 502** (Top 10%)
- **AvitoTech CTF 2026 · HoneyBadger** — 30h marathon · Web/API, Linux, Forensics *(certified)*
- **Alfa CTF 2026** — Security League · **Top 20% of 513** teams
- **T-CTF 2025** — Security League · **119th / 977** *(played solo)*

<div align="center">
<table>
<tr>
<td valign="middle" align="center">
<a href="https://tryhackme.com/p/Meowness"><img src="https://tryhackme-badges.s3.amazonaws.com/Meowness.png" alt="TryHackMe profile badge" height="115"></a>
</td>
<td valign="middle" align="center">
<img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=alexandra-seredkina&amp;layout=compact&amp;hide_border=true&amp;langs_count=6&amp;bg_color=0d1117&amp;title_color=ff3358&amp;text_color=eef0f7" alt="Top languages">
</td>
</tr>
</table>
</div>

---

### `// writing`

- **[A minimal DevSecOps pipeline in GitLab CI: SAST, secrets and dependencies](https://personal-site-omega-six-53.vercel.app/blog/devsecops-gitlab-pipeline)** — rolling out Semgrep, secret detection, and dependency audits on every MR without slowing the team down
- **[A strict, nonce-based CSP in Next.js — how this site does it](https://personal-site-omega-six-53.vercel.app/blog/strict-csp-nextjs)** — enforcing real script isolation with zero third-party trackers
- **[FAUST CTF 2026: one NULL that leaked every spaceship's flag](https://personal-site-omega-six-53.vercel.app/blog/faust-ctf-2026-imc)** — attack-defense write-up from FAUST CTF

---

### `// stack`

| Area | Tools & Technologies |
| :--- | :--- |
| **Application Security** | `OWASP Top 10` · `Burp Suite` · `Semgrep` · `CodeQL` · `Gitleaks` · `JWT & OAuth` · `Postman` |
| **Offensive & Crypto** | `Kali Linux` · `Metasploit` · `Wireshark` · `Nmap` · `Active Directory` · `libsodium` · `Argon2id` · `X25519` · `XChaCha20-Poly1305` · `WebCrypto` |
| **DevSecOps & Infra** | `GitLab CI/CD` · `GitHub Actions` · `Docker` · `Nginx` · `Postfix` · `Linux` · `Bash` · `Let's Encrypt` |
| **Engineering** | `TypeScript` · `React` · `Next.js` · `NestJS` · `Node.js` · `PostgreSQL` · `Prisma` · `Python` · `Rust` |
| **Testing & Quality** | `Playwright` · `Vitest` · `axe` · `Biome` · `ESLint` · `oxlint` |

---

<div align="center">

<sub>
<a href="https://personal-site-omega-six-53.vercel.app/">Website</a> ·
<a href="https://personal-site-omega-six-53.vercel.app/blog">Blog</a> ·
<a href="https://personal-site-omega-six-53.vercel.app/cv/Aleksandra_Seredkina_CV.pdf">CV</a> ·
<a href="https://personal-site-omega-six-53.vercel.app/.well-known/security.txt">security.txt</a> ·
<a href="mailto:itsec.seredkina@gmail.com">itsec.seredkina@gmail.com</a>
</sub>

</div>
