# Fortune Bank · Risk Assessment (MAGERIT v3, propagación de impacto)

Metodología MAGERIT v3 / ENS: valor propio frente a valor acumulado, propagación de impacto entre activos dependientes e impacto residual después de aplicar salvaguardas.

## Qué hice

Modelé una cadena de dependencias (sistema core de transferencias, middleware y servidor físico) y calculé cómo una degradación del 50 % en el servidor llega hasta el servicio de negocio, con y sin salvaguardas al 50 % de eficacia.

## Resultado

El activo que conviene proteger primero no es el sistema core, que es el que ve el cliente. Es el servidor del que depende todo lo demás, el punto único de fallo (SPOF).

## Contexto normativo

En un banco real ese servidor suele estar en un proveedor cloud o en un datacenter externo. Ahí aplica DORA (Digital Operational Resilience Act, obligatorio para entidades financieras de la UE desde enero de 2025), que pide mapear las dependencias críticas, probar la resiliencia operativa y gestionar el riesgo de proveedores TIC. El cálculo que aquí hago a mano con MAGERIT es lo que en una entidad sujeta a DORA se mantiene en el registro de proveedores TIC. Hacerlo a mano me sirve para comprobar si una herramienta GRC lo está calculando bien.
