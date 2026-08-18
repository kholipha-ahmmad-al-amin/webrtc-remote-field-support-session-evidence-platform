# FieldRelay Evidence
## The Problem
Field technicians often need remote support when an asset fails, but informal calls and messages do not preserve the facts, evidence, participants, and final resolution required for a defensible maintenance record.
## The Solution
FieldRelay Evidence combines a WebRTC peer signaling client with governed support sessions. Field technicians open sessions and add evidence. Remote experts join, guide resolution, and close the session. Every workflow event produces an auditable record.
## Live Demo & Tech Stack
Run `npm start` and open `http://localhost:12100`. The stack uses Node.js 22, WebSocket signaling, browser `RTCPeerConnection`, role based session controls, Node test runner, SQL migration, and CI.
| Area | Implementation |
| --- | --- |
| Peer setup | Browser WebRTC connection and WebSocket signal relay |
| Session governance | Field technician, remote expert, and auditor roles |
| Evidence | Participant, note, resolution, and lifecycle audit events |
| Quality | Parser checks, Node tests, CI, and database contract |
## Local Setup & Run Instructions
```bash
git clone https://github.com/kholipha-ahmmad-al-amin/webrtc-remote-field-support-session-evidence-platform.git
cd webrtc-remote-field-support-session-evidence-platform
npm ci
npm test
PORT=12100 npm start
```
Open a session as Field technician. Switch to Remote expert to join, record resolution evidence, and close it. Production deployment requires authenticated signaling plus TURN credentials for network traversal.
## System Documentation (Mermaid.js)
### Architecture
```mermaid
flowchart LR
 Field[Field browser] --> Signal[WebSocket signaling]
 Expert[Expert browser] --> Signal
 Field -. WebRTC media .- Expert
 Signal --> Audit[Session audit]
```
### ERD
```mermaid
erDiagram
 SUPPORT_SESSION ||--o{ SESSION_PARTICIPANT : has
 SUPPORT_SESSION ||--o{ SESSION_AUDIT_EVENT : produces
```
### Data Flow
```mermaid
flowchart TD
 Open[Open support session] --> Join[Expert joins]
 Join --> Signal[Exchange signaling]
 Signal --> Evidence[Record evidence]
 Evidence --> Close[Close resolution]
```
### Use Case
```mermaid
flowchart LR
 Technician --> U1((Open and evidence session))
 Expert --> U2((Join and resolve session))
 Auditor --> U3((Review session evidence))
 U1 --> U2 --> U3
```
### Sequence
```mermaid
sequenceDiagram
 participant F as Field technician
 participant S as Signal service
 participant E as Remote expert
 F->>S: Open session and signal offer
 E->>S: Join and signal answer
 E->>S: Close with resolution evidence
```
## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

