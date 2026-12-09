# insternship01 — Ethical Hacking Internship Labs (Internship Studio)

Lab evidence, proof-of-concept notes, and vulnerability assessment write-ups completed for the **Internship Studio — Ethical Hacking** training program using authorized, intentionally vulnerable training targets.

> **Educational Scope Notice:** All testing documented in this repository was conducted strictly against intentionally vulnerable training labs (`portswigger.net/web-security`, `testasp.vulnweb.com`, and `zero.webappsecurity.com`).

---

## Intent

Created to document foundational application-security hands-on exercises—covering Cross-Site Scripting (XSS) injection contexts, HTTP request interception, automated scanner triage, and practical remediation patterns (`DOMPurify`, output encoding, HTTPS/HSTS).

---

## Tasks & Artifacts

| Folder | Task | Summary of Evidence |
|---|---|---|
| `Task1/` | **PortSwigger Web Security Academy XSS Labs** | `Screenshot 2024-06-23 140902.png` — completion of 5 Apprentice XSS labs (Reflected XSS, Stored XSS, DOM XSS via `document.write`, `innerHTML`, and jQuery `href`). |
| `Task2/` | **Reflected XSS Assessment (`testasp.vulnweb.com`)** | `Assesment report.txt` + Chrome DevTools/alert screenshots (`212052.png`, `212101.png`) + `Video of payload.rar` demonstrating `<script>alert(1)</script>` reflection on `Search.asp?tfSearch=...` and recommending `DOMPurify` + output encoding. |
| `Task 3/` | **Insecure Credential Transport (`zero.webappsecurity.com`)** | `Assessment Report.txt` + Netsparker (Invicti) finding screenshot (`220720.png`) documenting `Password Transmitted over HTTP` (CVSS 5.7, CWE-319) on the login form and recommending HTTPS + HSTS. |

---

## Requirements & Tools Referenced

- **Browsers & Lab Platforms:** Google Chrome, PortSwigger Web Security Academy, Burp Suite, Netsparker (Invicti), Wireshark
- **Archive Extraction:** WinRAR, 7-Zip, or `unrar` to extract `Task2/Video of payload.rar`

---

## How to Clone & Inspect

```bash
git clone https://github.com/KarthikeyaSuppa/insternship01.git
cd insternship01
```

Inspect the `.txt` write-ups and `.png` screenshots directly, or extract `Task2/Video of payload.rar` locally to view the recorded payload clip.

---

## Version Changes & Evolution

- **June 23, 2024:** Initialized repository and uploaded Task 1, Task 2, and Task 3 training deliverables.

---

## License

Distributed under the [MIT License](LICENSE).
