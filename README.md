# CyberOps Portfolio · Xavier Margalef

Consultor GRC con base de SOC e Incident Response. ISO 27001, ENS y MAGERIT v3. 7 años en IT, los últimos como L3/SRE en producción en Glovo (Delivery Hero). Ahora preparo la SC-200 de Microsoft.

[LinkedIn](https://www.linkedin.com/in/xaviermargaleftech/) · [margalef.xr@gmail.com](mailto:margalef.xr@gmail.com) · Barcelona

Aquí hay dos cosas distintas y las tengo separadas:

1. Auditorías reales sobre infraestructura de terceros, con autorización expresa. Salen de colaboraciones independientes y de mi etapa como Cyber Security Analyst en Seccion9 (sep – nov 2026), donde hice auditorías EASM de superficie de ataque externa, correlación de amenazas con un honeypot, Wazuh, Suricata y Zeek, y bastionado con Ansible después de cada auditoría.
2. Laboratorios y ejercicios de mi formación en ciberseguridad: prácticas, retos de TryHackMe, escenarios con MAGERIT y ENS y apuntes técnicos.

En los dos casos parto de los activos, valoro el riesgo con MAGERIT v3 o ENS, ligo cada hallazgo a su evidencia y ordeno las correcciones por impacto. Uso como referencia ISO/IEC 27001, NIST SP 800-115, MITRE ATT&CK, CIS Controls v8 y, cuando aplica, RGPD y NIS2. Las técnicas ATT&CK de los informes las comprobé contra Enterprise v20.2 (diciembre de 2026) y ninguna está retirada ni sustituida.

## Auditorías reales

| Proyecto | Tipo | Resumen |
|---|---|---|
| [`audit-axezone-external-recon`](./audit-axezone-external-recon) | Reconocimiento externo (OSINT / recon pasivo) | Huella digital externa de una cadena de locales: 19 hallazgos. El más grave, un DNS huérfano con riesgo de *subdomain takeover* (CVSS 8.2); también dependencias de terceros sin DPA verificado. Metodología propia **[MSA](https://github.com/margalefxr/MSA-Playbook)-Recon**, correlación RGPD/LSSI-CE/ISO 27001/ENS. |
| [`audit-moldtek-internal-network`](./audit-moldtek-internal-network) | Reconocimiento de red interna | Red corporativa `/24` (92 hosts activos): segmentación deficiente de infraestructura crítica, credenciales en claro, CVE sin parchear. Metodología propia **[MSA](https://github.com/margalefxr/MSA-Playbook)-Interno**, correlación MITRE ATT&CK/ISO 27001/NIS2/CIS Controls v8. Con informe técnico y resumen ejecutivo de una página. |

> Confidencialidad: los datos que permitirían identificar al cliente real (dominio, IPs públicas, proveedores, nombres de empleados) se sustituyeron por valores ficticios antes de publicarse, conforme al RGPD y a la confidencialidad profesional habitual. Metodología, hallazgos, severidad (CVSS/CWE) y correcciones son fieles al trabajo original. Cada carpeta detalla en su README qué se anonimizó.

## Laboratorios y ejercicios formativos

| Proyecto | Área | Contenido |
|---|---|---|
| [`audit-shopcloud-cloud-assessment`](./audit-shopcloud-cloud-assessment) | Vulnerability Assessment | Escaneo y priorización de vulnerabilidades (WPScan) sobre un entorno WordPress de laboratorio; análisis CVE con criterios CVSS/PR/privilegios. |
| [`audit-fortune-bank-compliance`](./audit-fortune-bank-compliance) | Risk Assessment (MAGERIT v3) | Propagación de impacto entre activos dependientes y cálculo de riesgo residual tras aplicar salvaguardas. |
| [`sec-hardening-network-labs`](./sec-hardening-network-labs) | Risk Assessment (MAGERIT v3 / ENS) | Valoración de activos y cálculo de impacto repercutido sobre un escenario de administración pública. |
| [`sec-vulnerability-management-assessment`](./sec-vulnerability-management-assessment) | Vulnerability Management | Priorización y mitigación de hallazgos reales contra NIST NVD. |
| [`sec-infrastructure-evaluation`](./sec-infrastructure-evaluation) | Seguridad lógica | Evaluación de control de accesos y seguridad lógica sobre una infraestructura corporativa simulada. |
| [`sec-applied-defensive-operations`](./sec-applied-defensive-operations) | Defensive Operations | Evaluación de riesgos de seis escenarios de incidente: hospital, tecnológica, planta industrial, banca, robo de equipos e ingeniería social. |
| [`sec-advanced-threat-mitigation`](./sec-advanced-threat-mitigation) | Threat Mitigation | Auditoría de seguridad sobre una plataforma web corporativa. |
| [`sec-threat-hunting-operations`](./sec-threat-hunting-operations) | Threat Hunting | Propagación de impacto en una cadena de dependencias (MAGERIT v3) y continuidad de negocio (BIA/BCP). |
| [`secops-monitoring-soc-labs`](./secops-monitoring-soc-labs) | SOC / Monitorización | Investigación de un contenedor Docker no autorizado en un servidor de producción: triage, contención y análisis. |
| [`secops-incident-forensics-ir`](./secops-incident-forensics-ir) | Forense / IR | Desglose de un incidente: cadena de ataque, evidencias y lecciones aprendidas. |
| [`sec-gamified-defense-drills`](./sec-gamified-defense-drills) · [`secops-cli-automation`](./secops-cli-automation) · [`automation-bash-scripting`](./automation-bash-scripting) | Fundamentos / Scripting | Ejercicios introductorios de Python y Bash (CLI, permisos, automatización básica). Práctica de base. |
| [`core-cybersecurity-fundamentals`](./core-cybersecurity-fundamentals) · [`core-infosec-governance`](./core-infosec-governance) | Fundamentos / Gobierno | Fundamentos de ciberseguridad y gobierno de la seguridad de la información. |
| [`knowledge-base-engineering`](./knowledge-base-engineering) | Base de conocimiento | Apuntes técnicos de referencia (incl. stack Microsoft/Azure). |
| [`profile-career-roadmap`](./profile-career-roadmap) | Perfil | Trayectoria resumida; CV a petición. |

## Stack técnico

- Seguridad ofensiva y recon: Nmap · Burp Suite · OWASP ZAP · Metasploit · OpenVAS · WPScan · Kali Linux
- SOC y monitorización: Splunk · Elastic Stack · Kibana · Microsoft Sentinel · Sysmon · Datadog · Grafana
- Metodologías: MAGERIT v3 · ENS (RD 311/2022) · ISO/IEC 27001:2022 · NIST SP 800-115 · MITRE ATT&CK · CIS Controls v8 · PTES · OWASP WSTG
- Normativa: RGPD/LOPDGDD · LSSI-CE · NIS2
- Plataformas y lenguajes: Linux · Windows · Python · Bash · SQL · REST APIs · HTTP/S · DNS · TCP/IP · Git

## Repositorios relacionados

- [iso27001-isms-kit](https://github.com/margalefxr/iso27001-isms-kit): caso práctico de SGSI ISO 27001 (riesgos, SoA, decisiones y coste) y las plantillas con las que lo hice.
- [MSA-Playbook](https://github.com/margalefxr/MSA-Playbook): mi método de auditoría, el que usé en las dos auditorías reales de aquí.
- [OpsMatrix Lab](https://github.com/margalefxr/opsmatrix-lab): infraestructura defensiva por capas con Suricata, segmentación de red y TLS 1.3.
- [pe89-chacha20](https://github.com/margalefxr/pe89-chacha20): análisis criptográfico de ChaCha20 y Diffie-Hellman, con tests y las decisiones explicadas.
