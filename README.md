<p align="center">
  <img src="./assets/banner-animated.svg" alt="Mentalist Karthesh — Cyber Security Researcher & Full-Stack Developer" width="100%" />
</p>

<p align="center">
  <strong>B.E. Cyber Security Student @ VCET &nbsp;|&nbsp; Aspiring Security Engineer &amp; Full-Stack Builder</strong><br />
  Designing anti-forgery verification portals, proctored coding judges, real-time hospital systems, and CTF challenges.
</p>

---

### `>_` Operator Profile (`whoami`)

<p align="center">
  <img src="./assets/whoami.svg" alt="Operator Profile Terminal" width="100%" />
</p>

<p align="center">
  <img src="./assets/radar.svg" alt="Live SOC Telemetry Radar" width="100%" />
</p>

---

### `>_` Core Domains

<p align="center">
  <img src="./assets/card1.svg" alt="Cyber Security & CTF" width="32%" />
  <img src="./assets/card2.svg" alt="3D Web & Portals" width="32%" />
  <img src="./assets/card3.svg" alt="Mentalism & Code" width="32%" />
</p>

---

### `>_` Cyber Security &amp; Engineering Arsenal

<p align="center">
  <img src="./assets/arsenal.svg" alt="Tech and Security Arsenal" width="100%" />
</p>

---

### `>_` Featured Security &amp; Full-Stack Projects

| Project | Security / Engineering Focus | Stack |
| :--- | :--- | :--- |
| [**vcet-certificate-vault**](https://github.com/mentalistkarthesh/vcet-certificate-vault) | PDF certificate parsing, anti-forgery &amp; duplicate detection, role-based faculty audit logs | `Next.js 16` · `TypeScript` · `PGlite/Postgres` · `Vitest` |
| [**codearena-online-judge**](https://github.com/mentalistkarthesh/codearena-online-judge) | Anti-AI/anti-cheat IDE (tab-switch monitor, paste-block, hidden backend test cases) | `React 19` · `Monaco` · `Judge0` · `Firebase` |
| [**cyber-placement-assessment-portal**](https://github.com/mentalistkarthesh/cyber-placement-assessment-portal) | JWT `httpOnly` cookie auth, rate-limited login security &amp; 3D CyberCanvas UI | `React` · `Three.js` · `Express` · `SQLite` |
| [**velammal-smartcare-hospital-suite**](https://github.com/mentalistkarthesh/velammal-smartcare-hospital-suite) | Real-time SSE OP queue, Kotlin Android PWA &amp; Python pharmacy print-spool sync | `Node.js` · `Kotlin` · `Firebase` · `Python` |
| [**leetcode-cohort-analyzer**](https://github.com/mentalistkarthesh/leetcode-cohort-analyzer) | Cohort coding analytics, `.xlsx` import/export &amp; serverless persistence | `React 19` · `TypeScript` · `Recharts` · `Netlify` |

---

### `>_` Hidden Mini-CTF Challenge

<p align="center">
  <img src="./assets/ctf-ticket.svg" alt="MIND HACKER — 02 Stages CTF Ticket" width="100%" />
</p>

Can you decode the intercepted transmission? **(2 Stages: Binary → ASCII → Base64 → Flag)**

```text
01010001 00110001 01010010 01000111 01100101 00110000 00110000 01111000
01010100 01101011 01010010 01100110 01010011 01000100 01010010 01000100
01010011 01111010 01001110 01010011 01011000 01111010 01001001 00110010
01100110 01010001 00111101 00111101
```

<details>
<summary><b>Click to reveal Hint &amp; Python Verification</b></summary>

1. Convert the 8-bit binary bytes to ASCII to get the Base64 string: `Q1RGe00xTkRfSDRDSzNSXzI2fQ==`
2. Decode the Base64 string to reveal the flag: `CTF{M1ND_H4CK3R_26}`

```python
import base64
bits = "01010001 00110001 01010010 01000111 01100101 00110000 00110000 01111000 01010100 01101011 01010010 01100110 01010011 01000100 01010010 01000100 01010011 01111010 01001110 01010011 01011000 01111010 01001001 00110010 01100110 01010001 00111101 00111101"
b64 = "".join(chr(int(b, 2)) for b in bits.split())
print(base64.b64decode(b64).decode())  # CTF{M1ND_H4CK3R_26}
```

</details>

---

### `>_` Connect

<p align="center">
  <a href="https://github.com/mentalistkarthesh">
    <img src="./assets/btn-github.svg" alt="GitHub Profile" width="84" height="84" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.linkedin.com/">
    <img src="./assets/btn-linkedin.svg" alt="LinkedIn" width="84" height="84" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="mailto:mentalistkarthesh@users.noreply.github.com">
    <img src="./assets/btn-email.svg" alt="Contact Email" width="84" height="84" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/mentalistkarthesh?tab=repositories">
    <img src="./assets/btn-terminal.svg" alt="Security Repositories" width="84" height="84" />
  </a>
</p>
