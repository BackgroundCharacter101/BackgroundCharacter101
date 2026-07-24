<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,10,20&height=210&section=header&text=BackgroundCharacter101&fontSize=48&fontColor=fff&animation=fadeIn&fontAlignY=35&desc=Cybersecurity%20%E2%80%A2%20DevSecOps%20Engineer&descAlignY=55&descSize=20"/>
</div>

<h1 align="center">🛡️ Cybersecurity & DevSecOps Engineer</h1>
<h3 align="center">Defensive Tooling • Malware Analysis • Web AppSec • Secure Automation</h3>

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=21&duration=3200&pause=900&color=00D9FF&center=true&vCenter=true&width=520&lines=Building+security+tools+in+Rust+%26+Python;Malware+detection+%26+ML+classification;Web+vulnerability+scanning+%26+AppSec;Red-team+tooling+for+authorized+testing;Shipping+with+CI%2FCD+%26+DevSecOps" alt="Typing..." />
</div>

---

### 🎯 About Me

- 🛡️ **DevSecOps Engineer** — I build security *into* the pipeline: detection engines, scanners, and hardening utilities
- 🦀 **Systems & Security Developer** — Rust and Python for performance-critical, privacy-first security tooling
- 🔬 **Malware Analysis & Detection** — heuristics, YARA, entropy analysis, and ML-based PE classification
- 🌐 **Application Security** — web vulnerability scanning, exploit validation, and compliance mapping
- 🔴 **Red Team & Research** — C2 / RAT development for authorized penetration testing
- 🎓 **HND Student** @ National Institute of Business Management (NIBM)

---

### 🚀 Featured Security Projects

<div align="center">

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🛡️ RustGuard</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Rust-Antivirus-000000?style=flat-square&logo=rust"/>
        <img src="https://img.shields.io/badge/Detection-7--Layer-00D9FF?style=flat-square"/>
      </p>
      <p><b>Privacy-first Windows antivirus built in Rust.</b> 100% local — no data leaves the machine.</p>
      <ul>
        <li>7-layer pipeline: whitelist → SHA-256 → cache → hash DB → <b>YARA</b> → heuristics → context engine</li>
        <li>Entropy analysis, PE section inspection, suspicious-import detection</li>
        <li>SQLite-backed malware hash database with early-exit performance</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🤖 MalGuard-AI</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/ML-XGBoost-EB5E28?style=flat-square"/>
        <img src="https://img.shields.io/badge/Model-ONNX-005CED?style=flat-square&logo=onnx"/>
      </p>
      <p><b>Privacy-first PE malware classifier for RustGuard.</b> No cloud APIs, trained on your terms.</p>
      <ul>
        <li>Classifies PE files → <code>CLEAN</code> / <code>MALWARE</code> / <code>CRACK/PUA</code></li>
        <li>32 structural signals, gradient-boosted decision trees</li>
        <li>~2–5 ms inference, ~200–400 KB model, embeds directly into RustGuard</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🌊 Waves Scanner</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-FastAPI-3776AB?style=flat-square&logo=python"/>
        <img src="https://img.shields.io/badge/Engine-Playwright-2EAD33?style=flat-square&logo=playwright"/>
      </p>
      <p><b>Web application vulnerability scanner.</b> Comprehensive checking with exploit validation.</p>
      <ul>
        <li>XSS, SQLi, SSRF, CSRF/IDOR, CVE scanning, API fuzzing, GraphQL & LLM security</li>
        <li>Proof-of-exploit generation + AI-powered analysis</li>
        <li><b>SARIF</b> & PDF reporting with compliance mapping</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🔴 Ethical RAT</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Go-C2-00ADD8?style=flat-square&logo=go"/>
        <img src="https://img.shields.io/badge/Use-Authorized%20Only-yellow?style=flat-square"/>
      </p>
      <p><b>Educational C2 framework for red-team operations.</b> Authorized pentesting & research only.</p>
      <ul>
        <li>Client-server architecture with web-based C2 dashboard</li>
        <li>Standalone agent, real-time monitoring & control</li>
        <li>Built to demonstrate modern C2 tradecraft for defenders</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">👁️ Vigil</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-Endpoint-3776AB?style=flat-square&logo=python"/>
        <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows"/>
      </p>
      <p><b>Webcam-aware endpoint auto-lock for Windows.</b> Locks when you leave — or a stranger sits down.</p>
      <ul>
        <li>Face-presence detection with configurable timeout</li>
        <li>Camera-aware: pauses for Zoom/Teams/OBS, releases when locked</li>
        <li>Silent tray app with autostart + global pause hotkey</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🧼 Cleansweep</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-Privacy-3776AB?style=flat-square&logo=python"/>
        <img src="https://img.shields.io/badge/CLI-Windows-0078D6?style=flat-square&logo=windows"/>
      </p>
      <p><b>Privacy-first Windows system cleaner.</b> Secure shredding + smart cache clearing.</p>
      <ul>
        <li>Secure file shredding for unrecoverable deletion</li>
        <li>Intelligent cache detection and removal</li>
        <li>Fast, scriptable CLI — no telemetry, no data collection</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🦉 Strix (M1)</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Electron-React%2019-47848F?style=flat-square&logo=electron"/>
        <img src="https://img.shields.io/badge/Secure-by%20Default-00D9FF?style=flat-square&logo=shieldsdotio"/>
      </p>
      <p><b>AI-native desktop IDE, hardened by design.</b> A lightweight VS Code-class editor with security baked in.</p>
      <ul>
        <li>No secrets in the bundle, strict CSP without <code>unsafe-eval</code>, sandboxed IPC</li>
        <li>Built-in AI chat, coding agents, and run-and-fix loop</li>
        <li>Local-first model stack (Ollama / LM Studio) + optional <b>Cybersec mode</b></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">⚡ Strix M2</h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Rust-Native-000000?style=flat-square&logo=rust"/>
        <img src="https://img.shields.io/badge/GPU-Rendered-76B900?style=flat-square&logo=nvidia"/>
      </p>
      <p><b>Ground-up native-Rust rebuild of Strix.</b> GPU-rendered IDE for maximum performance.</p>
      <ul>
        <li>Native Rust core — no Electron overhead</li>
        <li>GPU-accelerated rendering pipeline</li>
        <li>Carries forward the secure-by-default architecture</li>
      </ul>
    </td>
  </tr>
</table>

</div>

---

### 🧰 Tech & Security Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=rust,python,go,bash,docker,linux,fastapi,sqlite,git,githubactions" />

</div>

```yaml
Languages:      Rust, Python, Go, Bash, PowerShell, Batch
Security:       YARA, Malware Heuristics, Entropy/PE Analysis, SARIF, Exploit Validation
Blue Team:      Antivirus Engineering, Endpoint Hardening, Detection Pipelines
Red Team:       C2 / RAT Development, Web AppSec (XSS/SQLi/SSRF/CSRF), API Fuzzing
ML / AI:        XGBoost, ONNX, PE Feature Extraction, AI-assisted Analysis
DevSecOps:      GitHub Actions, CI/CD, Docker, Automated Builds & Testing
Web / Backend:  FastAPI, Uvicorn, Playwright, HTTPX, SQLite
Packaging:      Cargo, PyInstaller, Go Build, Cross-platform Compilation
```

---

### 📈 GitHub Statistics

<div align="center">

<table>
  <tr>
    <td width="50%" align="center">
      <img height="200" src="https://github-readme-stats.vercel.app/api?username=BackgroundCharacter101&show_icons=true&theme=midnight-purple&hide_border=true&custom_title=⚡%20GitHub%20Stats&ring_color=00D9FF&text_color=e6edf3&icon_color=00D9FF&title_color=00D9FF"/>
    </td>
    <td width="50%" align="center">
      <img height="200" src="https://github-readme-stats.vercel.app/api/top-langs/?username=BackgroundCharacter101&layout=compact&theme=midnight-purple&hide_border=true&langs_count=8&custom_title=💻%20Language%20Distribution&card_width=400&title_color=00D9FF" />
    </td>
  </tr>
</table>

<img width="900" src="https://github-readme-activity-graph.vercel.app/graph?username=BackgroundCharacter101&theme=react-dark&hide_border=true&radius=14&area=true&custom_title=Contribution%20Activity&point_size=6&line_thickness=2&bg_color=0d1117&color=00D9FF&line=00D9FF&point=ffffff"/>

</div>

---

### 🔧 Areas of Focus

<div align="center">

| Domain | Skills & Technologies |
|--------|----------------------|
| **Malware Detection** | YARA, heuristics, entropy analysis, PE inspection, ML classification (XGBoost/ONNX) |
| **Application Security** | Web vuln scanning, XSS/SQLi/SSRF/CSRF, API fuzzing, exploit validation, SARIF |
| **Blue Team / Defense** | Antivirus engineering, endpoint hardening, secure deletion, detection pipelines |
| **Red Team** | C2 / RAT development, offensive tooling for authorized testing |
| **DevSecOps** | CI/CD, GitHub Actions, Docker, automated security testing, secure packaging |
| **Systems Programming** | Rust, Windows internals, registry & process management, performance tuning |

</div>

---

### 🌱 Currently Growing Into

- 🔍 Deepening detection engineering — signature + behavioral + ML hybrid pipelines
- 🧪 Threat modeling and secure-by-design architecture for the tools I ship
- ☁️ Container & supply-chain security, SBOMs, and CI/CD hardening
- 📜 Working toward hands-on offensive/defensive security certifications

---

### 🌟 Connect

<div align="center">

<a href="https://github.com/BackgroundCharacter101">
  <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=00D9FF" />
</a>
<a href="mailto:backgroundcharacter101@gmail.com">
  <img src="https://img.shields.io/badge/Email-Get%20in%20Touch-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=00D9FF" />
</a>

</div>

---

### ⚠️ Responsible Use Notice

<div align="center">
<sub>All offensive-security projects are built for <b>education</b> and <b>authorized security research</b> only.<br>
Deploy only against systems you own or have explicit written permission to test.<br>
Unauthorized or malicious use is strictly prohibited and may violate the law.</sub>
</div>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,10,20&height=100&section=footer&text=Secure%20by%20Design.&fontSize=20&fontColor=fff&animation=fadeIn&fontAlignY=70"/>
</div>

<p align="center"><i>"Break it to defend it — then automate the defense." — BackgroundCharacter101</i></p>
