# AxeZone · Auditoría de reconocimiento externo (OSINT / recon pasivo)

Rol: auditor de ciberseguridad. Metodología propia MSA-Recon, basada en PTES, OWASP WSTG y NIST SP 800-115.

Alcance: reconocimiento pasivo y de huella mínima sobre el dominio público de una cadena de 6 locales de ocio. Sin intrusión ni explotación.

## Qué contiene

- `reports/auditoria-reconocimiento-externo.pdf` / `.html`: el informe técnico completo. Riesgo global, 19 hallazgos con evidencia y comandos, correlación con RGPD, LSSI-CE, ISO 27001 y ENS, diagrama de arquitectura y anexos.

## Hallazgos destacados

- Un subdominio con DNS huérfano que apunta a un recurso cloud liberado. Riesgo de *subdomain takeover*: CVSS 8.2 si se confirma la toma de control, algo que el reconocimiento pasivo no permite comprobar.
- Cookies de seguimiento de Meta y TikTok que se cargan antes del consentimiento.
- Dos proveedores SaaS de reservas sin contrato de encargado de tratamiento (DPA) verificado. Uno de ellos hace transferencia internacional de datos.
- Sin cabeceras de seguridad HTTP, `xmlrpc.php` accesible y versiones de CMS y plugins a la vista. Crucé cada versión contra CVE reales y confirmé o descarté cada uno por versión exacta.

## Anonimización

Es un trabajo real, hecho por mi cuenta sobre un negocio real y con autorización verbal del propietario. Para publicarlo he cambiado por valores ficticios el dominio, las IP, los nombres de los proveedores de reservas y los nombres y ubicaciones de los locales. La metodología, los hallazgos, su CVSS y las correcciones son los del trabajo original.
