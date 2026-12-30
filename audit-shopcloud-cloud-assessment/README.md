# ShopCloud · Vulnerability Assessment (WordPress / e-commerce)

Ejercicio de laboratorio sobre una tienda WordPress/WooCommerce.

## Qué hice

Escaneé con WPScan, crucé las versiones con NVD y Wordfence y prioricé por CVSS y por explotabilidad real. Los componentes vulnerables eran WP File Manager, Really Simple SSL y Jetpack. El enunciado pedía un CVE con privilegios altos e impacto contenido, así que elegí CVE-2024-31229 sobre WP File Manager y no la RCE más llamativa.

## Resultado

El riesgo más alto no estaba en el plugin más conocido. Estaba en el que juntaba versión desactualizada y un vector de explotación creíble para esta tienda.

## Contexto normativo

Casi todo lo que corre en una tienda WordPress es software de terceros: CMS, plugins, tema y pasarela de pago. Para gestionarlo hace falta un SBOM y una política de parcheo con SLA por criticidad, más que escaneos sueltos, y es la superficie que cubre el Cyber Resilience Act (CRA) del lado del fabricante. Si la tienda trata datos de clientes, explotar uno de estos CVE activa la notificación de brechas del RGPD (art. 33 y 34, 72 horas a la AEPD), y con pago con tarjeta entra PCI-DSS.
