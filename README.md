## Demonstration Environment, Dependencies & Pre-Session Readiness

### 1. Hardware & Software Prerequisites

* **Hardware:** Standard developer workstation or laptop capable of running concurrent local Node.js processes and a modern web browser (minimum 8 GB RAM, dual-core CPU). No external hardware security keys (e.g., physical YubiKeys) or dedicated GPUs are required, as FIDO2 hardware handshakes and NLP inference are emulated within the prototype.
* **Runtime & Tooling:**
  * **Node.js & npm:** Node.js (`v20.x` or `v24.x`) and npm (`v10.x` or `v11.x`) installed and configured on the system `PATH`.
  * **IDE / Terminal:** Visual Studio Code with integrated split PowerShell/Bash terminals to run the backend and frontend servers concurrently.
  * **Web Browser:** Any modern Chromium- or Gecko-based browser (Chrome, Edge, or Firefox) for rendering the React 19 Single-Page Application, Chart.js analytics, and React Flow pipeline graphs.

---

### 2. Network Access & Local Port Allocation

* **Offline / Localhost Execution:** The demonstration runs entirely over local loopback interfaces (`localhost` / `127.0.0.1`) and does not require external internet access during the live session. All dependencies (`express`, `cors`, `react`, `chart.js`, `@xyflow/react`, `tailwindcss`) are pre-installed locally in `node_modules`.
* **Required Local Ports:**

| Port | Service | Local Endpoint |
| :--- | :--- | :--- |
| **`4000`** | Node.js / Express Policy Decision Engine (PDE) REST Microservice | `http://localhost:4000` |
| **`5173`** | Vite / React Frontend Administrative Dashboard | `http://localhost:5173` |

---

### 3. Test Accounts, Tokens & Sample Data

#### Test Accounts & Credentials
* **Administrative Dashboard:** Pre-authenticated as a simulated SME IT administrator (`Admin: User`) to eliminate login bottlenecks during live sessions.
* **API Authentication Token:** Uses a mock OAuth 2.0 Bearer token (`Authorization: Bearer mock_token` or `mock_oauth2_token_sme_sec`) to validate the REST endpoint's `200 OK` vs. `401 Unauthorized` access control gates.

#### Pre-Loaded Sample Data & Attack Vectors
Configured in `frontend/src/data/simulationScenarios.js` and accessible via the **Simulation Trigger** modal:

1. **Executive Wire Transfer (Hyper-Personalized GenAI)** — *High-risk baseline* (`DMARC: FAIL`, `S_p = 0.85`, non-compliant device, geographic anomaly, `HIGH` sensitivity).
2. **Vendor Bank Account Update (Synthetic Invoice)** — *Medium-risk step-up MFA baseline* (`DMARC: PASS`, `S_p = 0.62`, `HIGH` sensitivity).
3. **IT Cloud Portal Password Expiry** — *Medium-risk credential harvesting vector* (`DMARC: FAIL`, `S_p = 0.68`, `LOW` sensitivity).
4. **Benign Internal Townhall Memo** — *Clean baseline* (`DMARC: PASS`, `S_p = 0.10`, `LOW` sensitivity).

---

### 4. Pre-Session Verification Checklist

All demonstration workflows have been tested and verified on the target workstation:

- [x] **Concurrent Service Startup:** Verified clean execution of `node server.js` on port `4000` alongside `npm run dev` on port `5173` with zero port conflicts or CORS errors.
- [x] **End-to-End UI & Mathematical Verification:** Confirmed that triggering all four simulation vectors dynamically recalculates `PVF`, `UCR`, sensitivity multipliers (`1.25x`), and Composite Risk Scores (`R_c`), updating dashboard charts, XAI Diagnostics bars, React Flow pipeline nodes, Policy Engine threshold sliders, and the FIDO2 Access Gateway screen.
- [x] **REST API Endpoint Validation:** Verified via `curl` `POST` requests against `/api/v1/zerotrust/evaluate-risk` that authenticated payloads return structured JSON directives (`200 OK`) in `< 15 ms`, while unauthenticated requests are rejected with `401 Unauthorized`.

