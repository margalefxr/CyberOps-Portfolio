# Base de conocimiento técnico (Microsoft / Azure / fundamentos)

Mis apuntes de fundamentos de ciberseguridad y del stack Microsoft/Azure: terminología (amenaza, vulnerabilidad, exploit, riesgo, impacto, mitigación), ingeniería social y notas de administración en cloud.

## Responsabilidad compartida

El proveedor cloud protege la infraestructura física y la plataforma. La identidad (Entra ID), el cifrado de los datos, los permisos sobre recursos y los parches del sistema operativo dentro de una VM siguen siendo cosa del cliente. Muchos incidentes cloud (buckets S3 públicos, roles IAM con permisos de más, claves subidas a repositorios) vienen de no tener clara esa frontera. De ahí salen luego Zero Trust y CSPM (Cloud Security Posture Management).
