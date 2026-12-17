# Hi there, I'm Alexander Freckleton 👋

```rust
struct Engineer {
    role: &'static str,
    focus: [&'static str; 4],
    location: &'static str,
}

fn main() {
    let alexander = Engineer {
        role: "Software Engineering Intern | Computer Systems Engineering Student",
        focus: [
            "Distributed & Local-First Systems",
            "Enterprise Backend & Clean Architecture",
            "Security-First REST & Binary APIs",
            "Full-Stack Web & Mobile Platforms",
        ],
        location: "Costa Rica 🇨🇷 (Open to Local & Remote Opportunities)",
    };
    println!("Ready to build reliable software: {:?}", alexander.role);
}
```

---

### 👨‍💻 About Me

- 🎓 **Final-Year Computer Systems Engineering Student** at Universidad Latina de Costa Rica.
- 🚀 **Software Engineer / Intern Candidate** focused on distributed systems, clean N-layer & microservice backends, and full-stack product engineering.
- 🛠️ Building production-grade systems across **Rust**, **Java (Spring Boot)**, **C# (.NET 9/10)**, **TypeScript (React & Angular)**, and **C / C++ / Python**.
- 🔐 Strong emphasis on **system reliability**, **CRDT synchronization**, **OWASP Top 10 API hardening**, and **relational & NoSQL data modeling**.
- 📍 Based in **Guápiles, Costa Rica** 🇨🇷 — available for **Software Engineering Internships** and **Junior Backend / Full-Stack** roles.

---

### 🛠️ Tech Stack & Engineering Tools

#### **Languages**
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/Java_17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

#### **Backend, Distributed Systems & Frontend**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_9_%2F_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Tokio](https://img.shields.io/badge/Tokio_Async-000000?style=for-the-badge&logo=rust&logoColor=white)
![Protocol Buffers](https://img.shields.io/badge/Protobuf-4285F4?style=for-the-badge&logo=google&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic_&_Capacitor-3880FF?style=for-the-badge&logo=ionic&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

#### **Databases, Cloud & DevOps**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

---

### 📌 Featured Engineering Projects

| Project | Architecture & Highlights | Tech Stack |
| :--- | :--- | :--- |
| ⚡ **[Deltamesh](https://github.com/jeyfreck/Deltamesh)** | Distributed, local-first collaborative sync engine implementing **CRDTs (Field-Level LWW)**, **Hybrid Logical Clocks (HLC)**, binary Protobuf streaming, background GC workers, and a reactive Kanban UI. | `Rust` `Tokio` `Protobuf` `Redis` `PostgreSQL` `React` `TypeScript` `Docker` |
| 🦾 **[FitTrack](https://github.com/jeyfreck/FitTrack)** | Cross-platform 3D cyber-athletics & nutrition platform combining real-time **WebGL anatomical biomechanics**, AI meal/barcode scanning, native Android APK packaging, and **OWASP Top 10** security hardening (JWT revocation, IP rate limiting, IDOR defense). | `Java 17` `Spring Boot 3` `React 19` `Three.js` `Capacitor` `PostgreSQL` |
| 🚗 **[SistemaGestionParqueos](https://github.com/jeyfreck/SistemaGestionParqueos)** | Enterprise parking & automated billing system built on **5-Layer Clean Architecture** with real-time KPI occupancy dashboards, dynamic tariff calculation, and hybrid web/mobile delivery. | `C#` `.NET 9` `EF Core 9` `SQL Server` `Ionic` `Angular` `TypeScript` |
| 📚 **[ExamenBiblioteca](https://github.com/jeyfreck/ExamenBiblioteca)** | Full-stack library & loan management platform implementing **N-Layer Architecture**, **Generic Repository + Unit of Work**, **AutoMapper**, transactional T-SQL constraints, and an Angular 18 SPA. | `C#` `.NET 10` `EF Core 10` `SQL Server` `Angular 18` `Bootstrap 5` |
| 🛒 **[E-commerce-Backend](https://github.com/jeyfreck/E-commerce-Backend)** | Modular e-commerce RESTful API covering product catalog, inventory, carts, orders, payments, reviews, **Spring AOP** execution logging, and **JPA `@EntityListeners`** lifecycle auditing. | `Java 17` `Spring Boot 3` `Spring Security` `JPA / Hibernate` `MySQL` |
| 🏥 **[ChronicTrackBackend](https://github.com/jeyfreck/ChronicTrackBackend)** | Healthcare backend for chronic disease monitoring, clinical consultations, symptom tracking, stateless **JWT** role security, and scheduled **SMTP** medication & appointment alerts. | `Java` `Spring Boot` `Spring Security` `MongoDB` `JWT` |

---

### 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=jeyfreck&show_icons=true&theme=tokyonight&count_private=true&hide_border=true" alt="Alexander's GitHub Stats" width="49%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=jeyfreck&layout=compact&theme=tokyonight&hide=html,css,scss&hide_border=true" alt="Most Used Languages" width="49%" />
</p>

---

### 📫 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alexander_Freckleton-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexander-freckleton)
[![Email](https://img.shields.io/badge/Email-keyronfernandez40%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:keyronfernandez40@gmail.com)

📍 **Guápiles, Costa Rica**
