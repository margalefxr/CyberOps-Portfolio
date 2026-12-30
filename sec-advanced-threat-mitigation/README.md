# Black Mamba · Auditoría de seguridad web corporativa

Metodología MAGERIT v3 (activos, dependencias, impacto y riesgo potencial y residual) con referencia al Esquema Nacional de Seguridad (ENS).

## Qué hice

Evalué la infraestructura que sostiene una web corporativa. Salieron 8 hallazgos. Los más graves eran versiones obsoletas de PHP, MariaDB y WordPress: sin evidencia de explotación, pero expuestas a vulnerabilidades conocidas.

## Resultado

Califiqué la postura de seguridad como Deficiente por los componentes fuera de soporte y la falta de un proceso de actualización, que ya es un hallazgo de gestión de vulnerabilidades aunque no hubiera incidente confirmado.

## Contexto normativo

El informe traduce cada hallazgo a riesgo de negocio: interrupciones del servicio, pérdida de confianza y, si hay datos personales, obligaciones del RGPD. "PHP 7.0.33 fuera de soporte" pasa a ser un incumplimiento del art. 32 (medidas técnicas y organizativas apropiadas). Si esta web forma parte de la cadena de suministro de otra empresa, también es lo que esa empresa debería mirar en su evaluación de riesgo de terceros.
