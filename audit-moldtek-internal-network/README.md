# MoldTek Industrial · Auditoría de seguridad de red interna

Rol: auditor de ciberseguridad. Metodología propia MSA-Interno, una adaptación de MSA-Recon a red interna (fases MI1 a MI6).

Alcance: reconocimiento interno no intrusivo de una red corporativa `/24` con 92 hosts activos. Sin explotación, sin captura de credenciales y sin pruebas de acceso.

## Qué contiene

- `reports/auditoria-seguridad-red-interna.pdf` / `.html`: informe técnico completo. Riesgo global, 7 hallazgos (MAT-01 a MAT-07) con evidencia y comandos, correlación con MITRE ATT&CK, ISO 27001, ENS, NIS2 y CIS Controls v8, topología de red, decisiones y límites de alcance.
- `reports/resumen-ejecutivo-1pagina.pdf` / `.html`: resumen de una página para dirección, con semáforo de severidad, CVE/CWE, impacto legal, económico y operativo, y correcciones.

## Hallazgos destacados

- Credenciales de administración de un dispositivo que viajan en claro por HTTP.
- La infraestructura crítica (gestión remota de servidores, hipervisores, NAS) está en la misma red que los puestos de usuario. Es el hallazgo con más impacto del informe.
- La administración remota del controlador de dominio es accesible desde toda la red de usuarios. NLA lo mitiga en parte, y lo comprobé durante el ejercicio.
- Un servidor con una CVE conocida (CVSS 6.3) sin parchear desde hace más de un año.

## Anonimización

Es un trabajo real, hecho por mi cuenta sobre la red de una empresa real y con autorización del responsable. He cambiado por valores ficticios el nombre de la empresa y los nombres de usuarios y equipos, que son datos personales según el RGPD. Las IP son privadas (RFC 1918, `192.168.1.0/24`) y no identifican a nadie, así que las dejé como estaban. La metodología, los hallazgos, la severidad y las correcciones son los del trabajo original.
