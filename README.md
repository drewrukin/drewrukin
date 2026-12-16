# Andrew Rukin (Андрей Рукин)

**Application Security Researcher**

I work across software security research, source code analysis, and open-source engineering. Alongside finding and helping resolve vulnerabilities, I develop practical tools and methodologies that make security review more systematic and reproducible.

Public records currently credit my work on 37 CVEs and 2 GHSAs across ten open-source projects.

Each record below credits my contribution as a finder or reporter.

*Only disclosed vulnerabilities cleared for publication are included. The table describes how the affected versions behave; published issues have already been fixed. Never postpone updates. :0)*

| Project | Advisory | Finding |
| :--- | :--- | :--- |
| **Apache Ranger** | **[CVE-2026-40920](https://www.cve.org/CVERecord?id=CVE-2026-40920)** | **Any domain user can become the KMS Key Admin with a single URL parameter.** |
|  | **[CVE-2026-42537](https://www.cve.org/CVERecord?id=CVE-2026-42537)** | **PostgreSQL JDBC options turn Ranger’s connection test into code execution.** |
|  | **[CVE-2026-44416](https://www.cve.org/CVERecord?id=CVE-2026-44416)** | **A user-supplied Java class name turns configuration validation into code execution on Ranger Admin.** |
|  | [CVE-2026-55814](https://www.cve.org/CVERecord?id=CVE-2026-55814) | Plugin download APIs expose data without authentication |
|  | [CVE-2026-65942](https://www.cve.org/CVERecord?id=CVE-2026-65942) | Ranger’s TLS verifier ignores certificate names and accepts the wrong host. |
|  | [CVE-2026-65948](https://www.cve.org/CVERecord?id=CVE-2026-65948) | UnixAuth allows unlimited password attempts |
|  | [CVE-2026-65945](https://www.cve.org/CVERecord?id=CVE-2026-65945) | A JWT rejected for one audience is logged but remains valid for another Ranger service. |
| **Apache Airflow** | [CVE-2026-49487](https://www.cve.org/CVERecord?id=CVE-2026-49487) | Airflow decrypts deferred trigger arguments and returns a Gemini API key in task metadata. |
|  | **[CVE-2026-49486](https://www.cve.org/CVERecord?id=CVE-2026-49486)** | **Airflow protects the FTPS login with TLS, then sends the file itself without encryption.** |
|  | [CVE-2026-65017](https://www.cve.org/CVERecord?id=CVE-2026-65017) | Airflow masks the global Celery secret but exposes the same setting for a team. |
|  | [CVE-2026-68076](https://www.cve.org/CVERecord?id=CVE-2026-68076) | An encoded team Connection ID makes Airflow log in to another team’s service. |
|  | [CVE-2026-86467](https://www.cve.org/CVERecord?id=CVE-2026-86467) | A valid SAML response from one browser logs another into the attacker’s Airflow account. |
|  | [CVE-2026-86843](https://www.cve.org/CVERecord?id=CVE-2026-86843) | Free-text parameters in Airflow’s shipped Teradata DAG become SQL. |
|  | [CVE-2026-96285](https://www.cve.org/CVERecord?id=CVE-2026-96285) | Airflow constructs a nested object before its type check, executing code in the Scheduler. |
|  | **[CVE-2026-101031](https://www.cve.org/CVERecord?id=CVE-2026-101031)** | **A fake “what is my IP?” service makes Airflow’s example DAG run a shell command on the worker.** |
|  | [GHSA-h6wx…3jg7](https://github.com/andreax79/airflow-code-editor/security/advisories/GHSA-h6wx-5586-3jg7) | Airflow Code Editor lets a read-only viewer upload Python that Airflow executes. |
|  | [CVE-2026-140278](https://www.cve.org/CVERecord?id=CVE-2026-140278) | Two `_token` cookies make Airflow logout miss one token. |
|  | [CVE-2026-140279](https://www.cve.org/CVERecord?id=CVE-2026-140279) | A revoked Airflow token can obtain a fresh token after expiry. |
| **Apache Impala** | **[CVE-2026-56207](https://www.cve.org/CVERecord?id=CVE-2026-56207)** | **Impala accepts the wrong signature and logs the attacker in as any chosen user.** |
|  | **[CVE-2026-57866](https://www.cve.org/CVERecord?id=CVE-2026-57866)** | **A SQL query with “api.openai.com” anywhere in the URL makes Impala send the cluster’s AI API key to an attacker’s server.** |
|  | **[CVE-2026-93684](https://www.cve.org/CVERecord?id=CVE-2026-93684)** | **A table alias turns a SQL query into stored XSS in another user's browser.** |
|  | [CVE-2026-90466](https://www.cve.org/CVERecord?id=CVE-2026-90466) | Impala checks a JAR path before normalizing it, then loads code outside the trusted folder. |
|  | **[CVE-2026-97720](https://www.cve.org/CVERecord?id=CVE-2026-97720)** | **A JWT with any username and any non-empty signature gets full access to the Impala executor Web UI.** |
| **Apache HBase** | [CVE-2026-49326](https://www.cve.org/CVERecord?id=CVE-2026-49326) | A predictable scanner ID lets one HBase Thrift user read another user’s rows. |
| **Apache Hive** | **[CVE-2026-53561](https://www.cve.org/CVERecord?id=CVE-2026-53561)** | **An inverted signature check makes Hive accept forged SAML bearer tokens.** |
| **Apache Solr** | [CVE-2026-86312](https://www.cve.org/CVERecord?id=CVE-2026-86312) | Solr’s health check routes a health-only user to read and update handlers. |
|  | [CVE-2026-48963](https://www.cve.org/CVERecord?id=CVE-2026-48963) | Solr grants read-only users write access through extraction and replication handlers. |
| **Apache Knox** | **[CVE-2026-93913](https://www.cve.org/CVERecord?id=CVE-2026-93913)** | **Knox trusts a supplied token ID, letting users reactivate someone else’s disabled token.** |
|  | [CVE-2026-93874](https://www.cve.org/CVERecord?id=CVE-2026-93874) | Caller-supplied identity fields reveal other Knox users’ token inventories. |
| **FreeIPA** | [CVE-2026-14612](https://www.cve.org/CVERecord?id=CVE-2026-14612) | Off-by-one errors overflow buffers during OAuth2 device authorization |
|  | [CVE-2026-19550](https://www.cve.org/CVERecord?id=CVE-2026-19550) | A read-only trust permission lets FreeIPA import attacker-supplied AD trust data. |
|  | [CVE-2026-115221](https://www.cve.org/CVERecord?id=CVE-2026-115221) | FreeIPA treats certificate CN as ownership proof, letting hosts revoke others’ certificates. |
| **389 Directory Server** | [CVE-2026-14969](https://www.cve.org/CVERecord?id=CVE-2026-14969) | Equal encrypted attributes look identical because 389 DS reuses one IV. |
|  | [CVE-2026-15041](https://www.cve.org/CVERecord?id=CVE-2026-15041) | PBKDF2 password verification uses a non-constant-time comparison |
|  | [CVE-2026-150108](https://www.cve.org/CVERecord?id=CVE-2026-150108) | Attackers can brute-force passwords via SASL PLAIN without triggering account lockout. |
|  | [CVE-2026-18651](https://www.cve.org/CVERecord?id=CVE-2026-18651) | 389 DS reports a locked-account bind as failed but leaves the connection authenticated. |
|  | [CVE-2026-19404](https://www.cve.org/CVERecord?id=CVE-2026-19404) | Anonymous LDAP clients can start or stop CleanAllRUV maintenance |
|  | **[CVE-2026-19843](https://www.cve.org/CVERecord?id=CVE-2026-19843)** | **A crafted LDAP entry name becomes a root command when an administrator opens it.** |
| **Graphite Carbon** | [GHSA-465h…m286](https://github.com/graphite-project/carbon/security/advisories/GHSA-465h-6wj7-m286) | An empty password bypasses Carbon's configured SSH keys and executes code as the Carbon service. |

### Selected upstream fixes

| Project | Fix |
| :--- | :--- |
| Apache Airflow | [Use Airflow connection credentials for Cloud Monitoring instead of environment ADC](https://github.com/apache/airflow/pull/77462) |
|  | [Prevent GCS-to-SFTP path traversal without blocking valid `../` destinations](https://github.com/apache/airflow/pull/74186) |
|  | [Stop Airflow from sending files without encryption after an FTPS error](https://github.com/apache/airflow/pull/74183) |
|  | [Keep sensitive edge worker workloads out of logs](https://github.com/apache/airflow/pull/68355) |
| Apache Hadoop / HDFS | [Mask delegation tokens in WebHDFS client logs](https://github.com/apache/hadoop/pull/8565) |
| FreeIPA | [Stop old passkey responses from being used to log in again](https://github.com/freeipa/freeipa/pull/8508) |
| 389 Directory Server | [Reject mismatched certificate names in dynamic certificate requests](https://github.com/389ds/389-ds-base/pull/7680) |
|  | [Prevent authentication with truncated MD5 and GOST-YESCRYPT password verifiers](https://github.com/389ds/389-ds-base/pull/7849) |
|  | [Check password history for every value in a multi-password change](https://github.com/389ds/389-ds-base/pull/7888) |

### Tools & methodology

- **[LLM Code Security Review](https://github.com/drewrukin/llm-code-security-review)** — a methodology for reviewing source code security with an LLM.
- **[Security Review MCP Server](https://github.com/drewrukin/llm-code-security-review-mcp)** — an MCP server for running LLM source code security reviews.
- **[Dependency-Track MCP](https://github.com/drewrukin/dtrack-mcp)** — vulnerability triage tooling with alias deduplication, cross-project discovery, and triage carry-over between versions.

---

Interested in application security research, source code review, or practical LLM audit workflows? Explore the projects above and their public discussions.

<sub>Selected public work · Updated December 2026</sub>
