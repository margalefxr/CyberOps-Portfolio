# Análisis de riesgo operacional · Propagación de impacto y BCP

Metodología: impacto en cadena de dependencias con MAGERIT v3, salvaguardas con eficacia parcial en nodos intermedios y análisis de impacto y continuidad de negocio (BIA/BCP).

## Qué hice

Modelé cómo una degradación del servidor D pasa a dos nodos en paralelo (B y C) y acaba en el activo crítico (sistema A), con y sin salvaguardas.

## Resultado

La eficacia de una salvaguarda se aplica sobre el impacto que ya ha recibido el nodo, no sobre el daño original. Parece un detalle, pero cambia el resultado final y es un error habitual al calcular el riesgo residual.

## Relación con threat hunting

En un SOC este análisis sirve para decidir dónde poner detección primero. Si alguien compromete el servidor D, las técnicas de MITRE ATT&CK que interesan son las de movimiento lateral y escalada hacia B y C, y ahí es donde tiene sentido plantear hipótesis de caza. Así se prioriza por impacto de negocio y no por volumen de alertas.
