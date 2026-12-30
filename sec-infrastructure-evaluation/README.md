# TechSecure · Evaluación de seguridad lógica y control de accesos

Metodología: matriz de accesos, análisis de incidentes, riesgo por impacto × probabilidad y ciclo PDCA.

## Qué hice

Reconstruí dos incidentes de control de acceso, una cuenta con permisos de más y un dispositivo no gestionado conectado a la red corporativa, y propuse salvaguardas técnicas y de proceso.

## Resultado

En los dos casos la causa raíz era la misma: no había un modelo de acceso por mínimo privilegio ni un proceso de gestión de activos y NAC que detectara equipos desconocidos.

## Contexto

Una matriz de accesos fija es el punto de partida. En procesos de SOC e IAM ahora preguntan por Zero Trust: verificar identidad, dispositivo y contexto en cada petición y no solo en el login, y tratar como no confiable cualquier equipo que no esté en el inventario (NAC). El dispositivo no autorizado de este ejercicio es lo que detectaría un NAC o un EDR con descubrimiento de activos. Sin eso, es por donde se entra para moverse lateralmente. En [`audit-moldtek-internal-network`](../audit-moldtek-internal-network) sale el mismo problema de segmentación en una red real.
