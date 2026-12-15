# Devam Dholakia

CS student at the **University of Central Florida** (B.S. May 2028, 3.93 GPA). I like backend and real-time systems: typed APIs, stateless services, and connections that hold up on bad networks.

- 🛠️ Previously a Software Engineering Intern at **USAA** (Summer 2026), working on member search in Conversant, the CRM reps use to serve 14M+ members
- 🔬 Research Assistant on UCF's **Hardening Build Systems** project, studying CI/CD supply-chain attacks
- 🎓 Secretary of **AI@UCF** (450+ members)
- 📫 [devamd.dev](https://devamd.dev) · [LinkedIn](https://linkedin.com/in/devam-dholakia) · [devd4312@gmail.com](mailto:devd4312@gmail.com)

---

## Experience

### Software Engineering Intern, USAA
`Spring Boot` `GraphQL` `React` `Redux`

- Built product-based member search, cutting lookups from 4+ screens to one view with linked accounts aggregated in Spring Boot
- Replaced 6 hand-parsed legacy REST integrations with one typed GraphQL API, behind a feature flag with a one-switch fallback
- Designed the data model and API contract, then shipped to production in 3 independently reversible releases

### Research Assistant, Hardening Build Systems Project, UCF
`GitHub Actions` `Jenkins` `Maven`

- Built a taxonomy of CI/CD supply-chain attacks (secret exfiltration, binary backdoors, pipeline hijacking) from 100+ ACM papers to set screening criteria for a systematic review

---

## Selected projects

### 🎥 [uKnight](https://github.com/uKnight-Co/uKnight): anonymous video chat for students
`Spring Boot` `WebRTC` `Next.js` `PostgreSQL` `Redis` `Firebase` `GCP Cloud Run` `Docker`

Led a 6-engineer team and reached 72 .edu users in 3 weeks.

- **No double matches.** The matchmaking queue lives in Redis and is driven by atomic Lua scripts
- **Calls connect behind strict NATs and firewalls.** WebRTC signaling runs over STOMP/WebSockets, with TURN relay fallback over TCP 443 and automatic ICE restarts
- **Stateless instances.** Session and match data sit in Redis instead of server memory, so any Cloud Run instance can serve any user

### 🧭 [Paradise](https://github.com/Akhileshreddym/Paradise): haptic guidance for DeafBlind riders
`WebRTC` `WebGPU` `YOLO` `Depth Anything` `CLIP` `Gemini`

🏆 **3rd Place Overall, ShellHacks 2026.** Guides DeafBlind users to a Waymo and onto its door handle with no audio or screen.

- **50ms haptic loop.** Fuses 5 computer vision models across a phone and laptop into vibrations on two Joy-Cons
- **Catches what YOLO can't name.** YOLOv10s runs on the phone via WebGPU while a Mac runs Depth Anything V2 on the WebRTC stream to find walls and poles, alerting only on 3 of 5 consecutive hits
- **Finds the right car.** A CLIP-based classifier trained on 779 vehicle crops picks out the target Waymo at ~90% recall, with 4 false positives in 654 negatives

### 🏎️ [Apex](https://github.com/Akhileshreddym/Apex): F1 pit-wall simulator
`Next.js` `FastAPI` `WebSocket` `XGBoost` `NumPy`

- **0.91s lap-time MAE at mid-race**, 41% below a naive baseline, from a two-stage Ridge + XGBoost model using only laps run so far
- **10,000 Monte Carlo race simulations in 14ms (p95)** per strategy update, streamed to a live dashboard over WebSockets
- **14 features from 10,244 laps** across 11 Grands Prix and 22 drivers

The first version scored 0.35s MAE, which was too good. A base-pace feature was leaking circuit data into the model, so I removed it and re-evaluated using only laps already run in the current race. The honest number is 0.91s.

---

## Stack

**Languages:** Java · Python · C · JavaScript · TypeScript · SQL  
**Frameworks:** Spring Boot · React · Next.js · Redux · Node.js (Express) · FastAPI · GraphQL · WebRTC · WebSockets  
**ML & Data:** XGBoost · NumPy · pandas  
**Databases & Infra:** PostgreSQL · Redis · Docker · GCP Cloud Run · AWS  
**Tools & Testing:** Git/GitHub · GitHub Actions · JUnit

**Cert:** AWS Certified Cloud Practitioner (CLF-C02)  
**Awards:** 3rd Place Overall, ShellHacks 2026 · 1st Place, KnightHacks 2025 (Auritas Challenge)
