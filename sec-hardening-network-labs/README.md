# Ayuntamiento de Bollullos · Risk Assessment (MAGERIT v3 / ENS, sector público)

Metodología MAGERIT v3 y Esquema Nacional de Seguridad (ENS). Valoración de activos en las dimensiones C, I, D, Au y T, y propagación de impacto desde el servidor de base de datos hasta el sistema de gestión de clientes del ayuntamiento.

## Qué hice

Calculé el valor propio y el acumulado de los activos, el impacto repercutido si cae el servidor de base de datos, el riesgo inicial y residual y el coste-beneficio de las salvaguardas (ROSI), con un valor del activo de 40.000 €.

## Resultado

Las dimensiones críticas del sistema son integridad y autenticidad (4). Con una dependencia del 80 % y una degradación del 30 %, la caída del servidor repercute un 24 % en todas las dimensiones.

## Contexto normativo

Para una entidad local española el ENS (RD 311/2022) es obligatorio por ley. Si el sistema tratara datos de ciudadanos (padrón, expedientes, tasas), también aplicaría el RGPD. Y con la trasposición de NIS2 parte de la administración local entrará en el perímetro de entidades supervisadas.
