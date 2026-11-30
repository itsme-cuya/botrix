<div align="center"><!-- ═══════════════════════════════════════════════ --><!--                 BOTRIX HEADER                   --><!-- ═══════════════════════════════════════════════ --><img src="https://capsule-render.vercel.app/api?type=waving&color=0:08080C,35:230D1B,70:C21868,100:FF4FA3&height=240&section=header&text=BOTRIX&fontSize=82&fontColor=FFFFFF&fontAlignY=38&desc=SMART%20WHATSAPP%20AUTOMATION%20ECOSYSTEM&descSize=15&descAlignY=60&descColor=FFB5D8&animation=twinkling" width="100%" alt="BOTRIX Neon Pink Header"/><br/><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=17&duration=2800&pause=900&color=FF4FA3&center=true&vCenter=true&width=800&height=80&lines=AUTOMATION+REDEFINED.;NATIVE+ANDROID+%2B+EMBEDDED+NODE.JS.;ENGINEERED+WITH+PRECISION.;BUILT+BY+SURYA+ALFARIZKY." alt="BOTRIX Typing Animation"/><br/>A powerful hybrid architecture. A smarter automation experience.

<br/><a href="https://github.com/itsme-cuya/botrix">
<img src="https://img.shields.io/badge/PROJECT-BOTRIX-FF4FA3?style=for-the-badge&logo=android&logoColor=white" alt="BOTRIX"/>
</a>
<img src="https://img.shields.io/badge/PLATFORM-ANDROID-FF85BD?style=for-the-badge&logo=android&logoColor=black" alt="Android"/>
<img src="https://img.shields.io/badge/ENGINE-NODE.JS-FF4FA3?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
<img src="https://img.shields.io/badge/ARCHITECTURE-HYBRID-C21868?style=for-the-badge&logo=probot&logoColor=white" alt="Hybrid Architecture"/><br/><br/>

<a href="#-about-botrix">ABOUT</a> •
<a href="#-core-features">FEATURES</a> •
<a href="#-system-architecture">ARCHITECTURE</a> •
<a href="#-technology-stack">TECH STACK</a> •
<a href="#-developer">DEVELOPER</a>

</div>---

◈ ABOUT BOTRIX

BOTRIX is a hybrid Android-based WhatsApp automation ecosystem designed to bring together native mobile performance, an embedded JavaScript runtime, and remotely managed security policies in one integrated application.

Rather than relying entirely on a traditional scripting environment, BOTRIX combines native Android components with an embedded Node.js engine, creating a foundation for automation, media processing, and extensible command execution.

Built around a modular architecture, BOTRIX aims to deliver a more integrated, efficient, and manageable automation experience directly from an Android device.

✦ Project Philosophy

Principle| Description
Native Performance| Android-native components handle application lifecycle and background services.
Hybrid Architecture| Kotlin, JNI, and embedded Node.js work together as one ecosystem.
Modular Automation| A command router and plugin-oriented structure organize automation capabilities.
Security First| Self-mode restrictions and signed remote policies are part of the system design.
Integrated Media| Media processing components provide downloader and FFmpeg integration.

---

◈ CORE FEATURES

BOTRIX is built around several integrated components.

01 — WhatsApp Automation Engine

A modular automation foundation powered by an embedded Node.js runtime.

- Command routing architecture.
- Plugin-oriented command organization.
- Centralized self-mode execution gate.
- Background automation service integration.

02 — Self-Mode Protection

A dedicated control layer designed to regulate automation behavior.

- Centralized Self-Mode Gate.
- Control policy integration.
- Fail-closed security approach.
- Restricted execution when policy validation does not permit operation.

03 — Media & Downloader Integration

Integrated media-related components designed to expand the application's capabilities.

- YouTube-DLP integration.
- FFmpeg processing bridge.
- Media downloading architecture.
- Sticker-related processing components.

04 — Advanced Message Utilities

Additional message-related components included in the project architecture.

- Anti-delete component.
- View-once handling component.
- Audit-related functionality.

Actual feature availability may depend on the current implementation and configuration.

05 — Remote Policy & Configuration

A remote management foundation built around Cloudflare Workers.

- Signed remote control policy.
- Cryptographic policy verification.
- Release and remote configuration integration.
- Centralized policy delivery architecture.

---

◈ SYSTEM ARCHITECTURE

BOTRIX uses a hybrid architecture consisting of three major layers.

flowchart TB
    subgraph ANDROID["ANDROID NATIVE HOST"]
        UI["MainActivity / WebView Dashboard"]
        SEC["ControlPolicy / AiSecretStore"]
        SVC["BotService / Foreground Service"]
        MEDIA["YtDlpBridge / FFmpeg"]
    end

    subgraph ENGINE["EMBEDDED NODE.JS ENGINE"]
        GATE["Central Self-Mode Gate"]
        ROUTER["Command Router"]
        PLUGINS["Plugin System"]
        UTIL["Media / Sticker Utilities"]
        GUARD["Message Utilities / Audit"]
    end

    subgraph CLOUD["CLOUD INFRASTRUCTURE"]
        WORKER["Cloudflare Workers"]
        POLICY["Signed Control Policy"]
        CONFIG["Release / Remote Config"]
    end

    UI <-->|AppBridge / JNI| SVC
    SEC --> SVC
    SVC <-->|Runtime Lifecycle| GATE
    GATE --> ROUTER
    ROUTER --> PLUGINS
    ROUTER --> UTIL
    ROUTER --> GUARD
    UTIL <--> MEDIA
    WORKER --> POLICY
    WORKER --> CONFIG
    POLICY --> SEC
    CONFIG --> SVC

    style ANDROID fill:#190D17,stroke:#FF4FA3,color:#FFFFFF
    style ENGINE fill:#170D1A,stroke:#FF85BD,color:#FFFFFF
    style CLOUD fill:#200D19,stroke:#C21868,color:#FFFFFF

Architecture Breakdown

Layer| Technology| Responsibility
Android Host| Kotlin| Native application and service lifecycle
Native Bridge| C++ / JNI| Native integration layer
Dashboard| WebView| Application interface
Automation Engine| Embedded Node.js| Command execution and automation runtime
Media Processing| YT-DLP / FFmpeg| Media-related processing integration
Remote Infrastructure| Cloudflare Workers| Remote policy and configuration delivery

---

◈ TECHNOLOGY STACK

<div align="center"><img src="https://skillicons.dev/icons?i=kotlin,cpp,nodejs,android,cloudflare,js,git,github&theme=dark" alt="Technology Stack"/><br/><br/>

Technology| Role
Kotlin| Native Android development
C++ / JNI| Native integration
Node.js| Embedded JavaScript runtime
WebView| Dashboard interface
FFmpeg| Media processing
YT-DLP| Media downloader integration
Cloudflare Workers| Remote infrastructure
GitHub| Source code management

</div>---

◈ PROJECT IDENTITY

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:100813,50:541338,100:FF4FA3&height=110&section=header&text=ENGINEERED%20FOR%20AUTOMATION&fontSize=23&fontColor=FFFFFF&animation=fadeIn" width="100%" alt="Project Identity"/>Not just automation. An integrated ecosystem.

BOTRIX represents an approach to building Android-based automation through native engineering, modular software architecture, and security-conscious system design.

</div>---

◈ DEVELOPER

<div align="center"><img src="https://capsule-render.vercel.app/api?type=soft&color=0:08080C,50:3A1029,100:FF4FA3&height=120&text=SURYA%20ALFARIZKY&fontSize=36&fontColor=FFFFFF&animation=twinkling" width="100%" alt="Developer Banner"/>SURYA ALFARIZKY

SOFTWARE DEVELOPER • PROJECT CREATOR

📍 BANDAR LAMPUNG, INDONESIA 🇮🇩

Building ideas into functional technology.

<br/><a href="https://github.com/itsme-cuya">
<img src="https://img.shields.io/badge/GITHUB-itsme--cuya-FF4FA3?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile"/>
</a><a href="https://github.com/itsme-cuya/botrix">
<img src="https://img.shields.io/badge/REPOSITORY-BOTRIX-C21868?style=for-the-badge&logo=github&logoColor=white" alt="BOTRIX Repository"/>
</a><br/><br/>

DESIGNED & DEVELOPED BY

"SURYA ALFARIZKY"

<sub>Bandar Lampung, Indonesia</sub>

</div>---

◈ REPOSITORY

<div align="center"><a href="https://github.com/itsme-cuya/botrix">
<img src="https://img.shields.io/badge/EXPLORE-BOTRIX%20SOURCE%20CODE-FF4FA3?style=for-the-badge&logo=github&logoColor=white" alt="Explore BOTRIX"/>
</a><br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF4FA3,50:3A1029,100:08080C&height=120&section=footer&animation=twinkling" width="100%" alt="BOTRIX Footer"/>BOTRIX — ENGINEERED WITH PURPOSE. BUILT FOR POSSIBILITIES.

<sub>© Surya Alfarizky • Bandar Lampung, Indonesia</sub>

</div>
