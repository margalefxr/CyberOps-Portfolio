# Silent Exposure · Fundamentos de pentesting

Metodología: el flujo clásico de un pentest. Reconocimiento, enumeración de directorios y archivos, análisis de la superficie expuesta y encadenamiento de vulnerabilidades hasta comprometer el sistema.

## Qué hice

En una máquina de laboratorio (`lab-nublar-os`) encontré varias debilidades y las encadené hasta el compromiso completo, con la evidencia de cada fase.

## Resultado

Ninguna vulnerabilidad era crítica por sí sola. El compromiso salió de juntar varias menores, que es lo que pasa en la mayoría de intrusiones reales.

## Por qué lo mantengo

El reconocimiento y la enumeración manual son lo que permite entender qué hace un escáner automático y ver sus falsos negativos. Y encadenar fallos menores es justo lo que un programa de gestión de vulnerabilidades intenta cortar priorizando por combinaciones de exposición y no solo por el CVSS de cada uno (lo trabajo en [`sec-vulnerability-management-assessment`](../sec-vulnerability-management-assessment)).
