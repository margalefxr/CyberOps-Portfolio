# Demuestra tus habilidades · Evaluación de riesgos en seis escenarios

Metodología: clasificación de incidentes (ciberseguridad o seguridad de la información), riesgo por impacto × probabilidad, salvaguardas técnicas y administrativas y ciclo PDCA. Seis escenarios: ransomware en un hospital, filtración de datos en una tecnológica, fallo de un sistema crítico en una planta industrial, acceso no autorizado a un servidor bancario, robo de equipos con información sensible y fraude por ingeniería social.

## Qué hice

En cada escenario busqué la vulnerabilidad de fondo y no solo el ataque, clasifiqué el incidente y propuse salvaguardas con su ciclo PDCA. La filtración de la tecnológica, por ejemplo, es un fallo de política de datos y no un ataque técnico, aunque el resultado sea el mismo.

## Resultado

En la planta industrial faltaba un proceso de gestión de vulnerabilidades para OT/ICS, que funciona distinto que en IT porque parar para parchear puede parar la producción.

## Contexto normativo

Marco que miraría en tres de los casos si fueran reales (no forma parte del informe):

| Sector | Marco | Por qué |
|---|---|---|
| Hospital | NIS2 y RGPD art. 9 | Sanidad es sector crítico y los datos de salud son categoría especial |
| Planta industrial | IEC 62443 | Es el estándar para sistemas de control industrial; un PLC no se parchea con el SLA de un servidor de oficina |
| Tecnológica | ISO 27001, controles A.5 | Es un fallo de gobierno y políticas, sin incidente técnico detrás |
