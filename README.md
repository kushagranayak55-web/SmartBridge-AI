# SmartBridge AI 📧🤖
### **Intelligent Email Automation & Context-Aware Drafting Suite**

**SmartBridge AI** ek productivity platform hai jo human communication aur Large Language Models (LLMs) ke beech ka gap khatam karta hai. Ek custom Chrome Extension aur robust Java Spring Boot backend ke integration se, ye users ko Gmail interface ke andar hi professional aur context-aware email replies generate karne ki power deta hai.

> **Current Status:** 🏗️ Under Active Development  
> **Target MVP:** June 2026

---

## 🚀 Key Features
* **Generative Drafting:** Thread context ke basis par high-quality drafts generate karne ke liye **Google Gemini Pro API** ka use.
* **Chrome Extension UI:** Gmail Compose window mein ek native user experience dene ke liye custom-built interface injection.
* **Tone Modulation:** Users ko Professional, Casual, aur Friendly tones ke beech instantly switch karne ki suvidha.
* **Reactive Backend:** Asynchronous AI prompt processing handle karne ke liye **Spring Boot 3.x** aur **Spring AI** ka use.
* **Privacy Focused:** Data integrity maintain karne ke liye sirf zaruri thread context process karne ka design.

---

## 🛠 Tech Stack
| Category | Technology |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 3.x, Spring AI |
| **AI/LLM Engine** | Google Gemini Pro API |
| **Frontend (UI)** | React.js, Tailwind CSS |
| **Integration** | Chrome Extension APIs (Manifest v3) |
| **Utilities** | Axios, Lombok, Maven |

---

## 🏗 System Architecture
Ye application ek **Client-Server Bridge architecture** use karti hai:
1. **The Extension:** Gmail events ko intercept karta hai aur relevant context extract karta hai.
2. **The Backend (Spring Boot):** Gemini AI ke saath communication orchestrate karta hai.
3. **The AI:** Response return karta hai jo wapas Gmail UI mein inject ho jata hai.


---

## 📂 Project Structure
```text
src/main/java/com/smartbridge
├── controller   <-- AI Generation & Configuration Endpoints
├── service      <-- Prompt Engineering & AI Logic
├── dto          <-- Request/Response Models
└── config       <-- Spring AI & Security Configuration

extension/
├── src/content  <-- Gmail DOM Injection Logic
├── src/popup    <-- User Settings & Tone Selector
└── manifest.json <-- Extension Permissions & Entry Points
