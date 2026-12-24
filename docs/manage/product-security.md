---
if: >-
  visitor.claims.unsigned.product !== "OM4ADO" && visitor.claims.unsigned.product !== "OAM"
---
# Product Security

OpsHub is committed to ensuring that <code class="expression">space.vars.OIM</code> is designed, developed, and delivered following industry-standard security practices. Our approach includes secure development practices, application security testing, third-party component monitoring, vulnerability management, and continuous patching of security issues.

Our security practices are aligned with widely accepted standards and frameworks such as OWASP and CWE, and security validation is incorporated throughout the product development lifecycle.

---

## Security Update

#### Resolved Vulnerabilities
 
<table>
    <thead>
        <tr>
            <th width="100">Category</th>
            <th width="60">Severity</th>
            <th>Summary</th>
            <th width="150">Impacted Area</th>
            <th width="90">Reported In Release</th>
            <th width="90">Fixed In Release</th>
        </tr>
    </thead>
    <tbody>
    <tr>
            <td>Third party</td>
            <td>High</td>
            <td>Uncontrolled Memory Allocation During Google Guava Collection Deserialization (<a href="https://github.com/advisories/GHSA-xxph-c9ww-hj94">GHSA-xxph-c9ww-hj94</a>)</td>
            <td>Not directly impacted as we do not use the affected classes in our product.</td>
            <td>7.241</td>
            <td>7.243</td>
        </tr>
 <tr>
            <td>Third party</td>
            <td>High</td>
            <td>Apache Tomcat Denial of Service via HTTP upgrade memory leak (<a href="https://github.com/advisories/GHSA-v63r-6wjc-6qxc">GHSA-v63r-6wjc-6qxc</a>)</td>
            <td>Not directly impacted as OIM does not expose unauthenticated HTTP endpoints.</td>
            <td>7.242</td>
            <td>7.243</td>
        </tr>
 <tr>
            <td>Third party</td>
            <td>High</td>
            <td>Apache Tomcat Denial of Service via WebSocket memory leak (<a href="https://github.com/advisories/GHSA-65r4-943x-97jj">GHSA-7pw5-29rm-g4w8</a>)</td>
            <td>Not directly impacted as OIM does not rely on WebSocket interactions for its operations.</td>
            <td>7.242</td>
            <td>7.243</td>
        </tr>
 <tr>
            <td>Third party</td>
            <td>High</td>
            <td>Apache Tomcat Denial of Service in HTTP/2 initial connection handling (<a href="https://nvd.nist.gov/vuln/detail/cve-2026-118233">CVE-2026-118233</a>)</td>
            <td>Not directly impacted s OIM does not use HTTP/2 in the connectors.</td>
            <td>7.242</td>
            <td>7.243</td>
        </tr>
 <tr>
            <td>Third party</td>
            <td>High</td>
            <td>Apache Tomcat Missing Release of Resource in HTTP/2 initial connection handling (<a href="https://github.com/advisories/GHSA-r5qp-9m8q-mjrm">GHSA-r5qp-9m8q-mjrm</a>)</td>
            <td>Not directly impacted as OIM does not use HTTP/2 in the connectors.</td>
            <td>7.242</td>
            <td>7.243</td>
        </tr>
 <tr>
            <td>Third party</td>
            <td>High</td>
            <td>Apache Tomcat Missing Release of Memory via WebSocket (<a href="https://github.com/advisories/GHSA-7pw5-29rm-g4w8">GHSA-7pw5-29rm-g4w8</a>)</td>
            <td>Not directly impacted as OIM does not rely on WebSocket interactions for its operations.</td>
            <td>7.242</td>
            <td>7.243</td>
        </tr>
    <tr>
        <td>Third party</td>
        <td>Medium</td>
        <td>Security vulnerability in Apache Log4j Core
            (<a href="https://cvemon.intruder.io/cves/CVE-2026-49844">CVE-2026-49844</a>)
        </td>
        <td>Not directly impacted as we do not use Log4j's MapMessage for logging.</td>
        <td>7.227</td>
        <td>7.243</td>
    </tr>
    </tbody>
</table>

 
### Open Vulnerabilities

<table>
    <thead>
        <tr>
            <th width="100">Category</th>
            <th width="60">Severity</th>
            <th>Summary</th>
            <th width="250">Impacted Area</th>
            <th width="90">Reported In Release</th>
            <th width="80">ETA</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Third Party</td>
            <td>High</td>
            <td>Apache Tomcat Denial of Service via HTTP Upgrade Memory Leak (<a href="https://github.com/advisories/GHSA-v63r-6wjc-6qxc">GHSA-v63r-6wjc-6qxc</a>)</td>
            <td>Not directly impacted as OIM does not expose unauthenticated HTTP endpoints.</td>
            <td>7.242</td>
            <td>Dec 2026</td>
        </tr>
        <tr>
            <td>Third Party</td>
            <td>High</td>
            <td>Apache Tomcat Denial of Service via WebSocket Memory Leak (<a href="https://github.com/advisories/GHSA-7pw5-29rm-g4w8">GHSA-7pw5-29rm-g4w8</a>)</td>
            <td>Not directly impacted as OIM does not rely on WebSocket interactions for its operations.</td>
            <td>7.242</td>
            <td>Dec 2026</td>
        </tr>
        <tr>
            <td>Third Party</td>
            <td>High</td>
            <td>Apache Tomcat Denial of Service in HTTP/2 Initial Connection Handling (<a href="https://www.cve.org/CVERecord?id=CVE-2026-118233">CVE-2026-118233</a>)</td>
            <td>Not directly impacted as OIM does not use HTTP/2 in the connectors.</td>
            <td>7.242</td>
            <td>Dec 2026</td>
        </tr>
        <tr>
            <td>Third Party</td>
            <td>High</td>
            <td>Apache Tomcat Missing Release of Resource in HTTP/2 Initial Connection Handling (<a href="https://www.cve.org/CVERecord?id=CVE-2026-116830">CVE-2026-116830</a>)</td>
            <td>Not directly impacted as OIM does not use HTTP/2 in the connectors.</td>
            <td>7.242</td>
            <td>Dec 2026</td>
        </tr>
        <tr>
            <td>Third Party</td>
            <td>High</td>
            <td>Apache Tomcat Missing Release of Memory via WebSocket (<a href="https://www.cve.org/CVERecord?id=CVE-2026-116600">CVE-2026-116600</a>)</td>
            <td>Not directly impacted as OIM does not rely on WebSocket interactions for its operations.</td>
            <td>7.242</td>
            <td>Dec 2026</td>
        </tr>
    </tbody>
</table>

## Application Security

OpsHub applies a multi-layered approach to ensure the security of OpsHub Integration Manager.

- Application vulnerability testing is conducted for every release using an industry-leading web application security testing provider.
- Security testing ensures that OpsHub Integration Manager and its deployment environment are protected against external attacks.
- Secure coding practices and validation are implemented in accordance with OWASP guidelines.

Security scans are performed regularly and it is ensured that no high or critical vulnerability exists in the product at the time of release.
 
---

## Code Security Audits

OpsHub conducts a security audit of the entire code base as part of every release.

The audit includes:

- Analysis for high and critical vulnerabilities
- Coverage of OWASP Top 10 vulnerabilities
- Validation against CWE security guidelines

Any high or critical vulnerabilities identified during the audit are resolved prior to release.
 
---

## Third-Party Library Security

OpsHub products include certain third-party libraries bundled with the product. These components do not require additional licenses or installation and are monitored as part of our product security program.
 
---

### Vulnerability Scanning

OpsHub uses **Grype**, a software composition analysis (SCA) tool, to scan builds and container images for vulnerabilities in third-party libraries.

Grype identifies dependencies within software artifacts and compares them against authoritative vulnerability databases to detect known security issues.
 
---

### Remediation Timeframes

Vulnerabilities identified through scanning are remediated according to the following timelines, measured from the date a fix becomes available in the affected third-party library.

| Severity | Remediation Timeframe |
|---|---|
| Critical | 10 business days |
| High | 20 business days |
 
---

## Security Reports and Artifacts

For each release, OpsHub publishes security documentation and artifacts to a shared document repository.

These include:

- Software Bill of Materials (SBOM)
- Security scan reports
- False positive reports with documented explanations

All release-related security artifacts are available here:

[Security Reports Repository](https://opshubtrial-my.sharepoint.com/:f:/g/personal/support_opshub_com/IgD2uaOzmshMT7EV7ULZBVSKAeJvTIW5Qs-hY3pzQlP605U?e=CsAdEx)

Each release has a dedicated folder containing the corresponding reports.
 
---

## Security Issue Patching Policy

OpsHub continuously monitors publicly disclosed vulnerabilities related to core platform components used by the product.

- Security advisories related to Apache Tomcat and Java are actively monitored and patches are applied when required.
- If a severe security issue is reported by a customer or discovered internally by OpsHub, it is patched as soon as reasonably feasible.