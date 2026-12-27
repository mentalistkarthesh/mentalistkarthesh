<p align="center">
  <img src="./assets/banner.gif" alt="Mentalist Karthesh — Cyber Security Researcher & Full-Stack Developer" width="100%" />
</p>

<p align="center">
  <img src="./assets/hero-intro.svg" alt="Karthesh — 3D Operator Profile" width="100%" />
</p>

<p align="center">
  <img src="./assets/wave-divider.svg" alt="" width="100%" />
</p>

<h3 align="center">Core Domains</h3>

<p align="center">
  <img src="./assets/card1.svg" alt="Cyber Security & CTF" width="32%" />
  <img src="./assets/card2.svg" alt="3D Web & Full-Stack" width="32%" />
  <img src="./assets/card3.svg" alt="Mentalism & Logic" width="32%" />
</p>

<p align="center">
  <img src="./assets/wave-divider.svg" alt="" width="100%" />
</p>

<h3 align="center">Cyber Security &amp; Engineering Arsenal</h3>

<p align="center">
  <img src="./assets/arsenal.svg" alt="Cyber Security & Engineering Arsenal" width="100%" />
</p>

<p align="center">
  <img src="./assets/wave-divider.svg" alt="" width="100%" />
</p>

<h3 align="center">Featured Security &amp; Full-Stack Projects</h3>

<p align="center">
  <img src="./assets/projects-showcase.svg" alt="Featured Projects Showcase" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/mentalistkarthesh/vcet-certificate-vault">VCET Certificate Vault</a> &nbsp;•&nbsp;
  <a href="https://github.com/mentalistkarthesh/codearena-online-judge">CodeArena Online Judge</a> &nbsp;•&nbsp;
  <a href="https://github.com/mentalistkarthesh/cyber-placement-assessment-portal">Cyber Placement Portal</a> &nbsp;•&nbsp;
  <a href="https://github.com/mentalistkarthesh/velammal-smartcare-hospital-suite">Velammal SmartCare</a> &nbsp;•&nbsp;
  <a href="https://github.com/mentalistkarthesh/leetcode-cohort-analyzer">LeetCode Cohort Analyzer</a>
</p>

<p align="center">
  <img src="./assets/wave-divider.svg" alt="" width="100%" />
</p>

<h3 align="center">Interactive Mini-CTF Challenge</h3>

<p align="center">
  <img src="./assets/ctf-ticket.svg" alt="MIND HACKER — 02 Stages CTF Ticket" width="100%" />
</p>

<p align="center">
  Can you decode the intercepted transmission? <strong>(2 Stages: Binary → ASCII → Base64 → Flag)</strong>
</p>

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

<p align="center">
  <img src="./assets/wave-divider.svg" alt="" width="100%" />
</p>

<h3 align="center">Connect With Me</h3>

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
