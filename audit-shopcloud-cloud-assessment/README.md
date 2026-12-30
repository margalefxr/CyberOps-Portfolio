# ShopCloud · Vulnerability Assessment (WordPress / e-commerce)

Ejercicio de laboratorio sobre una tienda WordPress/WooCommerce.

## Qué hice

Escaneé los 10 plugins con WPScan, crucé las versiones con NVD, WPScan y Patchstack y prioricé por CVSS y explotabilidad real. Salieron tres componentes vulnerables: WP File Manager 6.8, Really Simple SSL 7.2.3 y, en menor medida, Jetpack 15.7. El enunciado pedía además un CVE con privilegios altos e impacto contenido, y ese es CVE-2024-31229, un SSRF de Really Simple SSL 7.2.3 (CVSS 5.5, `PR:H`).

## Resultado

El hallazgo más grave (AUD-001) es CVE-2020-25213 en WP File Manager 6.8: una RCE sin autenticación con CVSS 10.0 y exploit público, que clasifiqué como no conformidad mayor. A partir de ahí encadené una inyección SQL en el panel de clientes, credenciales en claro y hashes MD5 en la base de datos y una escalada local por el bit SUID de `/usr/bin/base64`, hasta comprometer el servidor. El detalle, con la cronología sacada de los logs de SSH, está en [`reports/informe-shop-cloud.md`](reports/informe-shop-cloud.md).

## Contexto normativo

Casi todo lo que corre en una tienda WordPress es software de terceros: CMS, plugins, tema y pasarela de pago. Para gestionarlo hace falta un SBOM y una política de parcheo con SLA por criticidad, más que escaneos sueltos, y es la superficie que cubre el Cyber Resilience Act (CRA) del lado del fabricante. Si la tienda trata datos de clientes, explotar uno de estos CVE activa la notificación de brechas del RGPD (art. 33 y 34, 72 horas a la AEPD), y con pago con tarjeta entra PCI-DSS.
