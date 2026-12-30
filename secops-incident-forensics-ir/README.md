# Desglosa un incidente complejo · Forense e Incident Response

Metodología: reconstrucción de la cadena de ataque (kill chain), causa raíz técnica frente a organizativa y obligaciones normativas.

## Qué hice

Desglosé un incidente en pasos encadenados:

1. XSS en un portal web obsoleto (OWASP Top 10).
2. Robo de sesión.
3. Movimiento lateral hasta las bases de datos de tarjetas, porque la red no estaba segmentada.
4. Exfiltración, más fácil por un script de backup con credenciales de administrador en texto plano.

## Resultado

Ninguno de estos fallos bastaba por sí solo para llegar a los datos de tarjetas. Son tres fallos básicos (XSS sin corregir, red plana y credenciales en claro) que se suman. De fondo hay un problema de gestión de proyectos IT: nadie priorizó corregir ninguno a tiempo.

## Contexto normativo

El ejercicio pregunta qué auditoría suspende la empresa al llegar a los datos de tarjeta, y la respuesta es PCI-DSS. Si además la entidad está en el perímetro de NIS2, una brecha así obliga a una alerta temprana en 24 horas y a la notificación en 72, aunque la investigación forense no haya terminado. Por eso en el playbook de IR la pregunta de si hay que notificar va en paralelo a la contención desde las primeras horas.
