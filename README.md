<div align="center">

<img alt="FacePlugin" src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/brand/logo.png" width="380"/>

# ID Document Recognition SDK — Fully On-Premise

### Passport, driving licence and ID card capture with OCR, MRZ, barcode and document authenticity

**On-device and on-premise ID document recognition for Android, iOS, Flutter, React Native, .NET MAUI, Ionic, Windows and Docker. No cloud, no per-scan fees, and no document images leaving your infrastructure.**

<a href="https://faceplugin.com/"><img src="https://img.shields.io/badge/Website-faceplugin.com-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="FacePlugin ID document recognition SDK"></a>
<a href="https://doc.faceplugin.com/"><img src="https://img.shields.io/badge/Docs-doc.faceplugin.com-0A66C2?style=for-the-badge&logo=readthedocs&logoColor=white" alt="ID document recognition SDK documentation"></a>
<a href="https://hub.docker.com/u/faceplugin"><img src="https://img.shields.io/badge/Docker%20Hub-faceplugin-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="FacePlugin Docker images"></a>
<a href="https://faceplugin.com/contact-us/"><img src="https://img.shields.io/badge/Request-License%20%26%20Demo-FF6F00?style=for-the-badge" alt="Request an ID document recognition SDK license"></a>

`passport OCR` · `MRZ reader` · `barcode / PDF417` · `document liveness` · `100% offline` · `unlimited scans`

</div>

---

## What this repository is

This is the **product hub** for the FacePlugin **ID Document Recognition SDK**. Pick your platform below and clone that repository — each one is a runnable demo app with the SDK already wired in.

## What the SDK reads

| Capability | Detail |
| ---------- | ------ |
| **OCR** | Printed fields on passports, driving licences, national ID and residence cards |
| **MRZ** | Machine-readable zone on passports and ID cards, parsed and check-digit validated |
| **Barcode** | PDF417 and other 2D barcodes on driving licences and ID cards |
| **Face portrait** | The document photo, cropped and ready to match against a selfie |
| **Document liveness** | Authenticity checks that reject screen replays, printouts and photocopies |
| **Field data** | Name, date of birth, document number, expiry, issuing country and more |

## Screenshots

<p align="center">
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/mobile/home.png" width="240" alt="FacePlugin Document Reader — Home with Camera, Gallery, About and Recognition + Liveness"/>
&nbsp;
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/mobile/camera.png" width="240" alt="FacePlugin Document Reader — live camera overlay and Capture for ID scanning"/>
&nbsp;
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/mobile/result.png" width="240" alt="FacePlugin Document Reader — Result tab with OCR, MRZ, and barcode fields"/>
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/mobile/security.png" width="240" alt="FacePlugin Document Reader — Liveness tab with authenticity and document liveness"/>
&nbsp;
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/mobile/images.png" width="240" alt="FacePlugin Document Reader — Images tab with portrait, signature, and document crops"/>
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/desktop/demo-ui-result.png" width="560" alt="FacePlugin Document Recognition desktop demo — Result tab"/>
&nbsp;
<img src="https://raw.githubusercontent.com/Faceplugin-ltd/faceplugin-assets/main/screenshots/document-reader/desktop/demo-ui-security.png" width="560" alt="FacePlugin Document Recognition desktop demo — Security / document liveness tab"/>
</p>

## Choose your platform

| Platform | Repository |
| -------- | ---------- |
| **Android** | [ID-Document-Recognition-Android](https://github.com/Faceplugin-ltd/ID-Document-Recognition-Android) |
| **iOS** | [ID-Document-Recognition-iOS](https://github.com/Faceplugin-ltd/ID-Document-Recognition-iOS) |
| **Flutter** | [ID-Document-Recognition-Flutter](https://github.com/Faceplugin-ltd/ID-Document-Recognition-Flutter) |
| **React Native** | [ID-Document-Recognition-React-Native](https://github.com/Faceplugin-ltd/ID-Document-Recognition-React-Native) |
| **.NET MAUI** | [ID-Document-Recognition-DotNet-MAUI](https://github.com/Faceplugin-ltd/ID-Document-Recognition-DotNet-MAUI) |
| **Ionic Capacitor** | [ID-Document-Recognition-Ionic-Capacitor](https://github.com/Faceplugin-ltd/ID-Document-Recognition-Ionic-Capacitor) |
| **Ionic Cordova** | [ID-Document-Recognition-Ionic-Cordova](https://github.com/Faceplugin-ltd/ID-Document-Recognition-Ionic-Cordova) |
| **Windows** | [ID-Document-Recognition-Windows](https://github.com/Faceplugin-ltd/ID-Document-Recognition-Windows) |
| **Linux / Docker** | [ID-Document-Recognition-Docker](https://github.com/Faceplugin-ltd/ID-Document-Recognition-Docker) |

**Document liveness on its own**, without OCR: [ID-Document-Liveness-Detection-Docker](https://github.com/Faceplugin-ltd/ID-Document-Liveness-Detection-Docker).

## Quick start

```bash
docker pull faceplugin/document-reader:latest
```

The server exposes an HTTP API on port **8082**. On mobile, clone the platform repository above, place the engine from its Releases page, and run the demo on a physical phone.

Full setup, the response JSON and the security-check fields: **[doc.faceplugin.com](https://doc.faceplugin.com/)**.

## Other FacePlugin products

| Product | Hub | Use it when |
| ------- | --- | ----------- |
| **Face Recognition** | [Face-Recognition-SDK](https://github.com/Faceplugin-ltd/Face-Recognition-SDK) | Match the selfie to the document portrait, 1:1 or 1:N |
| **Face Liveness Detection** | [Face-Liveness-Detection-SDK](https://github.com/Faceplugin-ltd/Face-Liveness-Detection-SDK) | Confirm the selfie is a live person, not a photo or replay |

Combine all three for a complete **eKYC** flow: read the document, confirm it is genuine, check the selfie is a live person, then match that selfie to the document photo.

## Frequently asked questions

<details>
<summary><b>Which documents are supported?</b></summary>

Passports, national ID cards, driving licences and residence permits across a wide range of issuing countries. Ask us for the current supported-document list for the countries you operate in.
</details>

<details>
<summary><b>What is the difference between OCR and MRZ?</b></summary>

OCR reads the printed text anywhere on the document. MRZ reads the machine-readable zone — the two or three lines of monospaced characters on passports and many ID cards — which carries check digits, so it validates as well as reads.
</details>

<details>
<summary><b>Does it check whether the document is genuine?</b></summary>

Yes. Document liveness rejects screen replays, printouts and photocopies. It needs a licence that includes that feature.
</details>

<details>
<summary><b>Is this a cloud API?</b></summary>

No. Everything runs on your own servers or on the end user's device. Document images never leave your infrastructure.
</details>

<details>
<summary><b>Does it work offline?</b></summary>

Yes. Licensing is offline and inference needs no internet connection, including in air-gapped environments.
</details>

<details>
<summary><b>Can it extract the photo for face matching?</b></summary>

Yes. The SDK returns the document portrait cropped, ready to pass to the [Face Recognition SDK](https://github.com/Faceplugin-ltd/Face-Recognition-SDK) for selfie-to-document matching.
</details>

## Support

| | |
| --- | --- |
| 🌐 Website | [faceplugin.com](https://faceplugin.com) |
| 📘 Documentation | [doc.faceplugin.com](https://doc.faceplugin.com) |
| 🤗 Hugging Face | [FacePlugin-Ltd](https://huggingface.co/FacePlugin-Ltd) |
| 🐳 Docker Hub | [faceplugin](https://hub.docker.com/u/faceplugin) |
| ✉️ Email | [info@faceplugin.com](mailto:info@faceplugin.com) |
| 💬 Telegram | [@FacePluginSupport](https://t.me/FacePluginSupport) |
| 📱 WhatsApp | [+1 (469) 278-4822](https://wa.me/14692784822) |

<div align="center">
<sub><b>Keywords:</b> ID document recognition SDK · passport OCR · MRZ reader · machine readable zone · driving licence scanner · ID card reader · PDF417 barcode · document liveness detection · document authenticity · document fraud detection · identity document verification · eKYC · KYC · customer onboarding · age verification · SIM registration · on-premise document OCR · offline ID scanning · Android · iOS · Flutter · React Native · .NET MAUI · Ionic · Windows · Linux · Docker</sub>
</div>
