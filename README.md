<p align="center">
  <img src="./assets/banner.svg" alt="Mentalist Karthesh Cyberpunk Banner" width="100%" />
</p>

<p align="center">
  <strong>Cyber Security Researcher &amp; Full-Stack Developer @ VCET (Department of Cyber Security)</strong><br />
  Crafting secure web portals, real-time systems, and CTF challenges — blending code, security research, and mentalism.
</p>

---

<p align="center">
  <img src="./assets/card1.svg" alt="Cyber Security & CTF" width="32%" />
  <img src="./assets/card2.svg" alt="3D Web & Portals" width="32%" />
  <img src="./assets/card3.svg" alt="Mentalism & Code" width="32%" />
</p>

---

### `>_` Tech &amp; Security Stack

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-050814?style=for-the-badge&logo=nextdotjs&logoColor=00f5d4" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-050814?style=for-the-badge&logo=react&logoColor=00f5d4" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-050814?style=for-the-badge&logo=typescript&logoColor=38bdf8" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-050814?style=for-the-badge&logo=tailwindcss&logoColor=00f5d4" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Three.js-WebGL-050814?style=for-the-badge&logo=threedotjs&logoColor=9b5de5" alt="Three.js" />
  <img src="https://img.shields.io/badge/Node.js-Express-050814?style=for-the-badge&logo=nodedotjs&logoColor=a3e635" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-Security-050814?style=for-the-badge&logo=python&logoColor=00f5d4" alt="Python" />
  <img src="https://img.shields.io/badge/PostgreSQL-SQLite-050814?style=for-the-badge&logo=postgresql&logoColor=38bdf8" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Firebase-Cloud-050814?style=for-the-badge&logo=firebase&logoColor=ffca28" alt="Firebase" />
  <img src="https://img.shields.io/badge/Kotlin-Android-050814?style=for-the-badge&logo=kotlin&logoColor=9b5de5" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Wireshark-Forensics-050814?style=for-the-badge&logo=wireshark&logoColor=00f5d4" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Kali_Linux-CTF-050814?style=for-the-badge&logo=kalilinux&logoColor=38bdf8" alt="Kali Linux" />
</p>

---

### `>_` Hidden Mini-CTF Challenge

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
    <img src="https://img.shields.io/badge/GitHub-mentalistkarthesh-050814?style=for-the-badge&logo=github&logoColor=00f5d4" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-050814?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" />
  </a>
  <a href="https://x.com/">
    <img src="https://img.shields.io/badge/X-Follow-050814?style=for-the-badge&logo=x&logoColor=9b5de5" alt="X" />
  </a>
  <a href="mailto:mentalistkarthesh@users.noreply.github.com">
    <img src="https://img.shields.io/badge/Email-Contact-050814?style=for-the-badge&logo=gmail&logoColor=a3e635" alt="Email" />
  </a>
</p>
