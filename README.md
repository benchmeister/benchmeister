<p align="center">
  <img width="100%" src="assets/cover.svg" alt="Chua Wei Feng (@benchmeister) · Threat Hunter | Red Teamer · Singapore">
</p>

<p align="center">
  <a href="#published-cves"><img width="32%" src="assets/cves.svg" alt="19 published CVEs"></a>
  <a href="#more-github-advisories"><img width="32%" src="assets/ghsas.svg" alt="26 more GitHub advisories"></a>
  <a href="https://www.linkedin.com/in/weifengchua/"><img width="32%" src="assets/linkedin.svg" alt="Connect on LinkedIn"></a>
</p>

<p align="center">
  <img src="assets/OSEP.svg" width="139" alt="OffSec OSEP">
  <img src="assets/OSCP.svg" width="139" alt="OffSec OSCP">
  <img src="assets/OSTH.svg" width="139" alt="OffSec OSTH">
  <img src="assets/OSWP.svg" width="139" alt="OffSec OSWP">
  <img src="assets/OSIR.svg" width="139" alt="OffSec OSIR">
  <br>
  <img src="assets/GCFA.svg" width="127" alt="GIAC GCFA">
  <img src="assets/BSCP.svg" width="174" alt="PortSwigger BSCP">
  <img src="assets/CRT.svg" width="128" alt="CREST CRT">
  <img src="assets/CPSA.svg" width="139" alt="CREST CPSA">
</p>

<p align="center">
  <img width="92%" src="assets/terminal.svg" alt="Terminal summary for benchmeister. 45 public findings across 30 projects, including 19 CVEs and 26 additional GHSAs.">
</p>

## Published CVEs

<sub>CVSS v3.1 base scores, severity labels and CWE IDs come from the linked GitHub advisories or published CVE records.</sub>

| Public record | Project, vulnerability & impact |
| :--- | :--- |
| **[CVE-2026-163960](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/163xxx/CVE-2026-163960.json)**<br>[GHSA-xpjm-jfr7-8w5r](https://github.com/synzen/MonitoRSS/security/advisories/GHSA-xpjm-jfr7-8w5r) | **MonitoRSS**<br>Server-side request forgery (SSRF)<br>**CVSS 7.7 · High** &nbsp; <sub>CWE-918</sub><br>Article previews could fetch and return content from internal addresses. Fixed in v8.0.0-rc.2 for the 8.0 branch. |
| **[CVE-2026-163959](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/163xxx/CVE-2026-163959.json)**<br>[GHSA-vc6j-q34v-727f](https://github.com/synzen/MonitoRSS/security/advisories/GHSA-vc6j-q34v-727f) | **MonitoRSS**<br>Server-side request forgery (SSRF)<br>**CVSS 7.7 · High** &nbsp; <sub>CWE-918</sub><br>Feed previews and URL validation could access private network addresses. Fixed in v8.0.0-rc.2 for the 8.0 branch. |
| **[CVE-2026-163958](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/163xxx/CVE-2026-163958.json)**<br>[GHSA-mpx7-54xq-v9j3](https://github.com/synzen/MonitoRSS/security/advisories/GHSA-mpx7-54xq-v9j3) | **MonitoRSS**<br>Missing authentication<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-306</sub><br>Callers who could reach an internal service could read delivery logs and counts for any feed. Fixed in v7.5.3 and v8.0.0-rc.3. |
| **[CVE-2026-162587](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/162xxx/CVE-2026-162587.json)**<br>[GHSA-673g-22mh-gfq6](https://github.com/cortexkit/magic-context/security/advisories/GHSA-673g-22mh-gfq6) | **Magic Context**<br>Broken access control<br>**CVSS 3.3 · Low** &nbsp; <sub>CWE-639</sub><br>Authorization bypass. Affected versions 0.33.0–before 0.49.166. |
| **[CVE-2026-160962](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/160xxx/CVE-2026-160962.json)**<br>[GHSA-r3vw-vj4h-3g5r](https://github.com/LiveHelperChat/livehelperchat/security/advisories/GHSA-r3vw-vj4h-3g5r) | **LiveHelperChat**<br>Broken access control<br>**CVSS 5.4 · Moderate** &nbsp; <sub>CWE-639</sub><br>Unauthorized access to chat-related data. Fixed in v5.09v. |
| **[CVE-2026-160961](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/160xxx/CVE-2026-160961.json)**<br>[GHSA-v9c3-9xcf-mrxg](https://github.com/LiveHelperChat/livehelperchat/security/advisories/GHSA-v9c3-9xcf-mrxg) | **LiveHelperChat**<br>Broken access control<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-639</sub><br>Unauthorized access to message-related data. Fixed in v5.09v. |
| **[CVE-2026-160960](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/160xxx/CVE-2026-160960.json)**<br>[GHSA-45qh-qx68-8g6j](https://github.com/hydropix/TranslateBooksWithLLMs/security/advisories/GHSA-45qh-qx68-8g6j) | **TranslateBooksWithLLMs**<br>Path traversal<br>**CVSS 9.1 · Critical** &nbsp; <sub>CWE-22</sub><br>Unauthorized file operations. Fixed in v1.8.2. |
| **[CVE-2026-160959](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/160xxx/CVE-2026-160959.json)**<br>[GHSA-6ch5-c9hj-vhh7](https://github.com/hydropix/TranslateBooksWithLLMs/security/advisories/GHSA-6ch5-c9hj-vhh7) | **TranslateBooksWithLLMs**<br>Server-side request forgery (SSRF)<br>**CVSS 5.8 · Moderate** &nbsp; <sub>CWE-918</sub><br>Unintended server-side requests. Fixed in v1.8.3. |
| **[CVE-2026-160958](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/160xxx/CVE-2026-160958.json)**<br>[GHSA-hx8g-j6mw-cr2q](https://github.com/measure-sh/measure/security/advisories/GHSA-hx8g-j6mw-cr2q) | **Measure**<br>Broken access control / mass assignment<br>**CVSS 5.4 · Moderate** &nbsp; <sub>CWE-915</sub><br>Unauthorized cross-tenant resource creation. Fixed in v0.16.0. |
| **[CVE-2026-156185](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/156xxx/CVE-2026-156185.json)**<br>[GHSA-xjvx-93vh-xqhp](https://github.com/voidauth/voidauth/security/advisories/GHSA-xjvx-93vh-xqhp) | **VoidAuth**<br>Account enumeration / information disclosure<br>**CVSS 5.3 · Moderate** &nbsp; <sub>CWE-204</sub><br>Account information could be disclosed. Fixed in v1.19.4. |
| **[CVE-2026-156184](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/156xxx/CVE-2026-156184.json)**<br>[GHSA-m93w-76h8-p2m2](https://github.com/Zipstack/unstract/security/advisories/GHSA-m93w-76h8-p2m2) | **Unstract**<br>Broken authentication / default credentials<br>**CVSS 7.5 · High** &nbsp; <sub>CWE-1392</sub><br>Cross-tenant data exposure. Fixed in v0.207.0. |
| **[CVE-2026-152630](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/152xxx/CVE-2026-152630.json)**<br>[GHSA-gp3h-2wx6-9ccw](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-gp3h-2wx6-9ccw)<br><sub>Finder · shared credit</sub> | **Wizarr**<br>Invitation authorization bypass<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-863</sub><br>Invitation authorization could be bypassed. |
| **[CVE-2026-147284](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/147xxx/CVE-2026-147284.json)**<br>[GHSA-2hgc-rp3m-8h4x](https://github.com/Worklenz/worklenz/security/advisories/GHSA-2hgc-rp3m-8h4x) · [GHSA-fmxh-4fr5-fpmw](https://github.com/Worklenz/worklenz/security/advisories/GHSA-fmxh-4fr5-fpmw) | **Worklenz**<br>Missing project authorization in task-template imports<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-639</sub><br>Signed-in users could add tasks to projects they could not access. Fixed in v3.4.3. |
| **[CVE-2026-147283](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/147xxx/CVE-2026-147283.json)**<br>[GHSA-pg75-fvgr-6p9j](https://github.com/Worklenz/worklenz/security/advisories/GHSA-pg75-fvgr-6p9j) | **Worklenz**<br>Missing project authorization in the imports API<br>**CVSS 8.1 · High** &nbsp; <sub>CWE-639</sub><br>Signed-in users could delete projects they could not access. Fixed in v3.4.3. |
| **[CVE-2026-141307](https://nvd.nist.gov/vuln/detail/CVE-2026-141307)**<br>[GHSA-269m-hc43-wpqm](https://github.com/beenuar/AiSOC/security/advisories/GHSA-269m-hc43-wpqm) | **AiSOC**<br>Cross-tenant authorization bypass (IDOR)<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-639</sub><br>Rule previews exposed another tenant’s detection rules. |
| **[CVE-2026-140427](https://nvd.nist.gov/vuln/detail/CVE-2026-140427)**<br>[GHSA-jf6c-f6mj-wcp8](https://github.com/durable-workflow/workflow/security/advisories/GHSA-jf6c-f6mj-wcp8) | **Durable Workflow**<br>Missing task ownership check<br>**CVSS 7.1 · High** &nbsp; <sub>CWE-639</sub><br>Callers could complete, fail or renew tasks leased to another worker. |
| **[CVE-2026-136914](https://nvd.nist.gov/vuln/detail/CVE-2026-136914)**<br>[GHSA-2pm7-cp9g-6358](https://github.com/juggleim/im-server/security/advisories/GHSA-2pm7-cp9g-6358) | **JuggleIM**<br>Missing group authorization<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-862</sub><br>Users could remove group members without permission. |
| **[CVE-2026-136913](https://nvd.nist.gov/vuln/detail/CVE-2026-136913)**<br>[GHSA-9r33-m6cv-vvc8](https://github.com/juggleim/im-server/security/advisories/GHSA-9r33-m6cv-vvc8) | **JuggleIM**<br>Insecure direct object reference (IDOR)<br>**CVSS 7.1 · High** &nbsp; <sub>CWE-639</sub><br>Users could edit other people’s profiles. |
| **[CVE-2026-135212](https://nvd.nist.gov/vuln/detail/CVE-2026-135212)**<br>[GHSA-mpxh-f6q6-6w8g](https://github.com/beenuar/AiSOC/security/advisories/GHSA-mpxh-f6q6-6w8g) | **AiSOC**<br>Cross-tenant authorization bypass (IDOR)<br>**CVSS 5.3 · Moderate** &nbsp; <sub>CWE-639</sub><br>Users could read another tenant’s investigation by its run ID. |

## More GitHub advisories

<details>
<summary><strong>View 26 additional findings</strong></summary>

<sub>“CVE pending · maintainer requested” means the maintainer confirmed a request but no CVE ID is public yet. Plain “CVE pending” means I’m tracking assignment; a request is unconfirmed.</sub>

| Public record | Project, vulnerability & impact |
| :--- | :--- |
| [GHSA-cp3g-47vp-8mpr](https://github.com/pixlcore/xyops/security/advisories/GHSA-cp3g-47vp-8mpr)<br><em>(CVE pending · maintainer requested)</em> | **xyOps**<br>Missing ownership check<br>**CVSS 8.3 · High** &nbsp; <sub>CWE-639</sub><br>Any signed-in user could overwrite other users’ account records. Fixed in v1.1.21. |
| [GHSA-4c4v-wgjc-6746](https://github.com/pixlcore/xyops/security/advisories/GHSA-4c4v-wgjc-6746)<br><em>(CVE pending · maintainer requested)</em> | **xyOps**<br>Path traversal<br>**CVSS 7.1 · High** &nbsp; <sub>CWE-73</sub><br>Users who could create or edit buckets could delete arbitrary storage records through bucket file entries. Fixed in v1.1.21. |
| [GHSA-fw7v-p7mp-qgvw](https://github.com/SolidInvoice/SolidInvoice/security/advisories/GHSA-fw7v-p7mp-qgvw)<br><em>(CVE pending)</em> | **SolidInvoice**<br>SQL injection<br>**CVSS 5.4 · Moderate** &nbsp; <sub>CWE-89</sub><br>Users could inject SQL through an unrestricted sorting parameter. Fixed in v3.2.0. |
| [GHSA-5fvh-8gjg-96c4](https://github.com/ever-co/gauzy/security/advisories/GHSA-5fvh-8gjg-96c4)<br><em>(CVE pending)</em> | **Gauzy**<br>Missing authorization<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-862</sub><br>Users could create public links to records they were not allowed to read. Fixed in v111.355.8. |
| [GHSA-8mw7-g6q4-mc6w](https://github.com/ever-co/gauzy/security/advisories/GHSA-8mw7-g6q4-mc6w)<br><em>(CVE pending)</em> | **Gauzy**<br>Missing authorization<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-639</sub><br>Any tenant member could read the entire organization contact book. Fixed in v111.348.2. |
| [GHSA-vf26-m6cf-r26j](https://github.com/ever-co/gauzy/security/advisories/GHSA-vf26-m6cf-r26j)<br><em>(CVE pending)</em> | **Gauzy**<br>Missing authorization<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-862</sub><br>Any tenant member could read interviewer notes and ratings for every candidate. Fixed in v111.348.2. |
| [GHSA-r7xm-h69f-q6f6](https://github.com/FuzzyGrim/Yamtrack/security/advisories/GHSA-r7xm-h69f-q6f6)<br><em>(CVE pending)</em><br><sub>Analyst · shared credit</sub> | **Yamtrack**<br>Insecure direct object reference (IDOR)<br>**CVSS 5.4 · Moderate** &nbsp; <sub>CWE-863</sub><br>Users could delete other users’ import schedules. Fixed in v0.27.0. |
| [GHSA-wvmq-q3mm-fxpc](https://github.com/arnegiacomo/fugleramme/security/advisories/GHSA-wvmq-q3mm-fxpc)<br><em>(CVE pending · maintainer requested)</em> | **Fugleramme**<br>Server-side request forgery (SSRF)<br>**CVSS 3.1 · Low** &nbsp; <sub>CWE-918</sub><br>The server could send the stored BirdNET-Go password to a caller-chosen address. Fixed in v1.2.0. |
| [GHSA-6j2h-6cm5-2h32](https://github.com/ludwig-ai/ludwig/security/advisories/GHSA-6j2h-6cm5-2h32)<br><em>(CVE pending · maintainer requested)</em> | **Ludwig**<br>Uncontrolled resource consumption<br>**CVSS 7.5 · High** &nbsp; <sub>CWE-400</sub><br>Small prediction requests could exhaust time and memory on the prediction server. Fixed in v0.18.3. |
| [GHSA-8v3v-cjch-4c85](https://github.com/ludwig-ai/ludwig/security/advisories/GHSA-8v3v-cjch-4c85)<br><em>(CVE pending · maintainer requested)</em> | **Ludwig**<br>Path traversal / server-side request forgery<br>**CVSS 5.8 · Moderate** &nbsp; <sub>CWE-22</sub><br>Prediction requests could make the server read local files or fetch caller-supplied URLs. Fixed in v0.18.3. |
| [GHSA-r4f5-wv48-76ff](https://github.com/ludwig-ai/ludwig/security/advisories/GHSA-r4f5-wv48-76ff)<br><em>(CVE pending · maintainer requested)</em> | **Ludwig**<br>Uncontrolled resource consumption<br>**CVSS 7.5 · High** &nbsp; <sub>CWE-400</sub><br>Prediction batches could consume excessive time or memory in the KServe adapter. Fixed in v0.18.3. |
| [GHSA-85hp-fmf7-vf6v](https://github.com/chrisvel/tududi/security/advisories/GHSA-85hp-fmf7-vf6v)<br><em>(CVE pending · maintainer requested)</em> | **Tududi**<br>Information disclosure<br>**CVSS 5.3 · Moderate** &nbsp; <sub>CWE-200 · CWE-209</sub><br>Unauthenticated callers could read internal database state and raw database errors. Fixed in v2.1.8. |
| [GHSA-hq2w-84rj-6x23](https://github.com/mrifqidaffaaditya/WA-AKG/security/advisories/GHSA-hq2w-84rj-6x23)<br><em>(CVE pending · maintainer requested)</em> | **WA-AKG**<br>Missing ownership check<br>**CVSS 7.6 · High** &nbsp; <sub>CWE-639</sub><br>Users could read, modify and delete other users’ broadcast templates. Fixed in v1.8.0. |
| [GHSA-5x5x-46v3-rxw8](https://github.com/danielbrendel/hortusfox-web/security/advisories/GHSA-5x5x-46v3-rxw8)<br><em>(CVE pending · maintainer requested)</em> | **HortusFox**<br>Path traversal<br>**CVSS 8.1 · High** &nbsp; <sub>CWE-22</sub><br>Ordinary users could delete arbitrary files by changing and then removing a plant photo. Fixed in v6.5. |
| [GHSA-qf67-3jm6-mqvv](https://github.com/prest/prest/security/advisories/GHSA-qf67-3jm6-mqvv)<br><em>(CVE pending · maintainer requested)</em> | **pREST**<br>Missing field-level authorization<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-639</sub><br>Table metadata could expose column names hidden by field permissions. Fixed in v2.8.0. |
| [GHSA-chj8-j5fv-r3r5](https://github.com/rusq/slackdump/security/advisories/GHSA-chj8-j5fv-r3r5)<br><em>(CVE pending · maintainer requested)</em> | **Slackdump**<br>Path traversal<br>**CVSS 5.3 · Moderate** &nbsp; <sub>CWE-22</sub><br>The viewer could disclose channel metadata from a separate Slackdump archive. Fixed in v4.6.0. |
| [GHSA-64hq-pv86-x9vj](https://github.com/ErugoOSS/Erugo/security/advisories/GHSA-64hq-pv86-x9vj)<br><em>(CVE pending)</em><br><sub>Finder · shared credit</sub> | **Erugo**<br>Email verification bypass<br>**CVSS 4.8 · Moderate** &nbsp; <sub>CWE-287</sub><br>New users could bypass email verification during registration. |
| [GHSA-mc89-m476-2cgx](https://github.com/ErugoOSS/Erugo/security/advisories/GHSA-mc89-m476-2cgx)<br><em>(CVE pending)</em><br><sub>Finder · shared credit</sub> | **Erugo**<br>Missing authorization and credential exposure<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-862 · CWE-522</sub><br>Signed-in users, including reverse-share guests, could read system settings and the SMTP password. |
| [GHSA-v3j3-6669-26hg](https://github.com/durable-workflow/workflow/security/advisories/GHSA-v3j3-6669-26hg)<br><em>(CVE pending · maintainer requested)</em> | **Durable Workflow**<br>Cross-namespace authorization bypass<br>**CVSS 9.6 · Critical** &nbsp; <sub>CWE-639</sub><br>Embedded webhooks could access workflow state outside their configured namespace. |
| [GHSA-vq5w-97vx-4gj3](https://github.com/tx7do/go-wind-admin/security/advisories/GHSA-vq5w-97vx-4gj3)<br><em>(CVE pending)</em> | **go-wind-admin**<br>Denial of service via memory exhaustion<br>**CVSS 7.5 · High**<br>Oversized requests could exhaust server memory without authentication. |
| [GHSA-r3vr-qg8v-9255](https://github.com/danielbrendel/hortusfox-web/security/advisories/GHSA-r3vr-qg8v-9255)<br><em>(CVE pending · maintainer requested)</em> | **HortusFox**<br>Path traversal<br>**CVSS 6.5 · Moderate** &nbsp; <sub>CWE-22</sub><br>Cloning a plant could expose local files through a crafted photo path. |
| [GHSA-6h69-j26q-v29m](https://github.com/metadist/synaplan/security/advisories/GHSA-6h69-j26q-v29m)<br><em>(CVE pending · maintainer requested)</em> | **Synaplan**<br>Server-side request forgery (SSRF)<br>**CVSS 5.0 · Moderate** &nbsp; <sub>CWE-918</sub><br>Synaform could fetch a user-supplied URL from the server and return the page text. |
| [GHSA-98xv-pw56-x8xj](https://github.com/Paca-AI/paca/security/advisories/GHSA-98xv-pw56-x8xj)<br><em>(CVE pending · maintainer requested)</em> | **Paca**<br>Missing role check<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-862</sub><br>Signed-in users could read global agent settings and system prompts. |
| [GHSA-qf7w-x538-3669](https://github.com/Team-Commonly/commonly/security/advisories/GHSA-qf7w-x538-3669)<br><em>(CVE pending · maintainer requested)</em> | **Commonly**<br>Missing authorization<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-862</sub><br>Public activity exposed the names and IDs of other users’ private pods. |
| [GHSA-xpx6-45gw-wpvj](https://github.com/markrai/scrumboy/security/advisories/GHSA-xpx6-45gw-wpvj)<br><em>(CVE pending · maintainer requested)</em> | **ScrumBoy**<br>Cross-board authorization bypass (IDOR)<br>**CVSS 5.3 · Moderate** &nbsp; <sub>CWE-639</sub><br>Users of a temporary board could delete tags on another board. |
| [GHSA-ccc7-vc5r-qp79](https://github.com/nilsteampassnet/TeamPass/security/advisories/GHSA-ccc7-vc5r-qp79)<br><em>(CVE pending · maintainer requested)</em> | **TeamPass**<br>Insecure direct object reference (IDOR)<br>**CVSS 4.3 · Moderate** &nbsp; <sub>CWE-639</sub><br>Users could change password rotation settings on restricted items. Independently reported by Aditay Kumar and me. |

</details>

<p align="center">
  <img width="100%" src="assets/bay.svg" alt="A skyline of my GitHub activity from 30 Nov 2025 to 5 Dec 2026. Each column is one week. Each lit floor marks one day with contributions.">
</p>

<!-- Update the badge, terminal, alt text and summary when changing the findings. The skyline is a dated activity snapshot. -->
