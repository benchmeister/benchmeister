<p align="center">
  <img width="100%" src="assets/cover.svg" alt="Chua Wei Feng (@benchmeister) · Threat Hunter | Red Teamer · Singapore">
</p>

<p align="center">
  <a href="#published-cves"><img width="32%" src="assets/cves.svg" alt="5 published CVEs"></a>
  <a href="#more-github-advisories"><img width="32%" src="assets/ghsas.svg" alt="8 more GitHub advisories"></a>
  <a href="https://www.linkedin.com/in/weifengchua/"><img width="32%" src="assets/linkedin.svg" alt="Connect on LinkedIn"></a>
</p>

<p align="center">
  <img src="assets/OSEP.svg" width="139" alt="OffSec OSEP">
  <img src="assets/OSCP.svg" width="139" alt="OffSec OSCP">
  <img src="assets/OSTH.svg" width="139" alt="OffSec OSTH">
  <img src="assets/OSWP.svg" width="139" alt="OffSec OSWP">
  <br>
  <img src="assets/GCFA.svg" width="127" alt="GIAC GCFA">
  <img src="assets/BSCP.svg" width="174" alt="PortSwigger BSCP">
  <img src="assets/CPSA.svg" width="139" alt="CREST CPSA">
</p>

## Published CVEs

| Public record | Project & impact |
| :--- | :--- |
| **[CVE-2026-141307](https://nvd.nist.gov/vuln/detail/CVE-2026-141307)**<br>[GHSA-269m-hc43-wpqm](https://github.com/beenuar/AiSOC/security/advisories/GHSA-269m-hc43-wpqm) | **AiSOC**<br>Rule previews exposed another tenant’s detection rules. |
| **[CVE-2026-140427](https://nvd.nist.gov/vuln/detail/CVE-2026-140427)**<br>[GHSA-jf6c-f6mj-wcp8](https://github.com/durable-workflow/workflow/security/advisories/GHSA-jf6c-f6mj-wcp8) | **Durable Workflow**<br>Callers could complete, fail or renew tasks leased to another worker. |
| **[CVE-2026-136914](https://nvd.nist.gov/vuln/detail/CVE-2026-136914)**<br>[GHSA-2pm7-cp9g-6358](https://github.com/juggleim/im-server/security/advisories/GHSA-2pm7-cp9g-6358) | **JuggleIM**<br>Users could remove group members without permission. |
| **[CVE-2026-136913](https://nvd.nist.gov/vuln/detail/CVE-2026-136913)**<br>[GHSA-9r33-m6cv-vvc8](https://github.com/juggleim/im-server/security/advisories/GHSA-9r33-m6cv-vvc8) | **JuggleIM**<br>Users could edit other people’s profiles. |
| **[CVE-2026-135212](https://nvd.nist.gov/vuln/detail/CVE-2026-135212)**<br>[GHSA-mpxh-f6q6-6w8g](https://github.com/beenuar/AiSOC/security/advisories/GHSA-mpxh-f6q6-6w8g) | **AiSOC**<br>Users could read another tenant’s investigation by its run ID. |

## More GitHub advisories

<details>
<summary><strong>View 8 additional findings</strong></summary>

| Public record | Project & impact |
| :--- | :--- |
| [GHSA-v3j3-6669-26hg](https://github.com/durable-workflow/workflow/security/advisories/GHSA-v3j3-6669-26hg) | **Durable Workflow**<br>Embedded webhooks could access workflow state outside their configured namespace. |
| [GHSA-vq5w-97vx-4gj3](https://github.com/tx7do/go-wind-admin/security/advisories/GHSA-vq5w-97vx-4gj3) | **go-wind-admin**<br>Oversized requests could exhaust server memory without authentication. |
| [GHSA-r3vr-qg8v-9255](https://github.com/danielbrendel/hortusfox-web/security/advisories/GHSA-r3vr-qg8v-9255) | **HortusFox**<br>Cloning a plant could expose local files through a crafted photo path. |
| [GHSA-6h69-j26q-v29m](https://github.com/metadist/synaplan/security/advisories/GHSA-6h69-j26q-v29m) | **Synaplan**<br>Synaform’s URL attachment feature allowed server-side request forgery. |
| [GHSA-98xv-pw56-x8xj](https://github.com/Paca-AI/paca/security/advisories/GHSA-98xv-pw56-x8xj) | **Paca**<br>Signed-in users could read global agent settings and system prompts. |
| [GHSA-qf7w-x538-3669](https://github.com/Team-Commonly/commonly/security/advisories/GHSA-qf7w-x538-3669) | **Commonly**<br>Public activity exposed the names and IDs of other users’ private pods. |
| [GHSA-xpx6-45gw-wpvj](https://github.com/markrai/scrumboy/security/advisories/GHSA-xpx6-45gw-wpvj) | **ScrumBoy**<br>Users of a temporary board could delete tags on another board. |
| [GHSA-ccc7-vc5r-qp79](https://github.com/nilsteampassnet/TeamPass/security/advisories/GHSA-ccc7-vc5r-qp79) | **TeamPass**<br>Users could change password rotation settings on restricted items. Independently reported by Aditay Kumar and me. |

</details>

<!-- When adding a disclosure, update the counts in the navigation graphic, its alt text and the summary. Keep paired CVE and GHSA records on one row. -->
