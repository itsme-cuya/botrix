<div align="center">

<!-- ANIMATED CYBER HEADER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:0f2942,100:00d2ff&height=210&section=header&text=BOTRIX&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=HYBRID%20ANDROID%20%E2%80%A2%20NODE.JS%20AUTOMATION%20%E2%80%A2%20EDGE%20SECURITY&descSize=15&descAlignY=58&descColor=7dd3fc&animation=twinkling" width="100%" alt="BOTRIX Animated Header"/>

<!-- ANIMATED TYPING TERMINAL -->
<a href="https://github.com/itsme-cuya/botrix">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&multiline=true&repeat=true&width=780&height=75&lines=SYSTEM+ONLINE+%E2%9A%A1+com.botrix.app+%5Bv1.0.0%5D;DEVELOPER+%E2%80%A2+SURYA+ALFARIZKY+%E2%80%94+BANDAR+LAMPUNG%2C+INDONESIA;SELF-MODE+GUARD+%7C+MULTI-DOWNLOADER+%7C+SIGNED+REMOTE+POLICY" alt="Typing SVG" />
</a>

<br/>

<!-- TECH & STATUS BADGES -->
<p>
  <img src="https://img.shields.io/badge/PACKAGE-com.botrix.app-0ea5e9?style=for-the-badge&logo=android&logoColor=white" alt="Package"/>
  <img src="https://img.shields.io/badge/VERSION-1.0.0-10b981?style=for-the-badge&logo=semver&logoColor=white" alt="Version"/>
  <img src="https://img.shields.io/badge/KOTLIN_%2B_JNI-NATIVE_HOST-7f52ff?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/NODE.JS-EMBEDDED_ENGINE-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/CLOUDFLARE-SIGNED_POLICY-f38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare"/>
</p>

<p>
  <img src="https://img.shields.io/badge/SECURITY-SELF_MODE_FAIL--CLOSED-ef4444?style=flat-square&logo=shield&logoColor=white" alt="Security"/>
  <img src="https://img.shields.io/badge/MEDIA-YT--DLP_%2B_FFMPEG-06b6d4?style=flat-square&logo=ffmpeg&logoColor=white" alt="Media"/>
  <img src="https://img.shields.io/badge/ORIGIN-BANDAR_LAMPUNG%2C_ID-dc2626?style=flat-square" alt="Origin"/>
</p>

<!-- LOCAL ANIMATED BANNER (opsional jika docs/assets/botrix-banner.svg di-update) -->
<img src="docs/assets/botrix-banner.svg" width="100%" alt="BOTRIX Cyber Architecture Banner"/>

</div>

---

### `01 // SYSTEM OVERVIEW`

**BOTRIX** adalah ekosistem otomasi WhatsApp berbasis **Hybrid Mobile & Edge Architecture** yang menggabungkan performa native Android (**Kotlin + C++ JNI + WebView Dashboard**) dengan mesin runtime **Node.js** tertanam (*embedded*), serta validasi kebijakan jarak jauh bertanda tangan kriptografis melalui **Cloudflare Workers**.

Dirancang dengan prinsip **Zero-Trust Self Mode**, efisiensi memori, dan kendali penuh di tangan pemilik perangkat.

---

### `02 // HYBRID ARCHITECTURE`

```mermaid
flowchart LR
    subgraph ANDROID["📱 ANDROID HOST (com.botrix.app)"]
        UI["MainActivity & WebView UI"]
        SEC["ControlPolicy & AiSecretStore"]
        SVC["BotService Foreground"]
        YT["YtDlpBridge & FFmpeg"]
    end

    subgraph NODE["⚙️ EMBEDDED NODE.JS ENGINE"]
        GATE["Central Self-Mode Gate"]
        ROUTER["Command Router & Plugins"]
        MEDIA["Sticker & Downloader Core"]
        GUARD["Anti-Delete / ViewOnce / Audit"]
    end

    subgraph EDGE["☁️ CLOUDFLARE WORKER EDGE"]
        POLICY["Signed Control Policy"]
        OTA["Release & Remote Config"]
    end

    UI <-->|AppBridge / JNI| SVC
    SVC <-->|Process Lifecycle| GATE
    GATE --> ROUTER
    ROUTER --> MEDIA
    ROUTER --> GUARD
    MEDIA <--> YT
    EDGE -->|Cryptographic Verify| SEC
