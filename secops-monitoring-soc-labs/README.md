# El contenedor desconocido · Respuesta a incidente en Docker

Metodología: triage de contenedores (`docker ps`, inspección de imagen, logs), separar lo autorizado de lo no autorizado y contener el contenedor sospechoso.

## Qué hice

En un servidor Ubuntu con una web corporativa en Docker (`web-corporativa`) encontré un segundo contenedor, `worker-17`, que no estaba documentado ni autorizado. Analicé su imagen y su comportamiento y lo contuve.

## Resultado

El contenedor no estaba atacando la web. Estaba ahí porque nadie controlaba qué se desplegaba en ese host, que es un problema de gobierno de la plataforma.

## Qué haría en un entorno real

Es un caso de cadena de suministro de software aplicado a contenedores. Habría que saber de dónde viene la imagen, si está firmada (SLSA) y si pudo entrar por un pipeline CI/CD sin control. Lo normal es escanear imágenes antes de desplegar, usar admission controllers que bloqueen imágenes sin firma y permitir solo un registro privado. Así no dependes de encontrarlo después con `docker ps`. La referencia es la guía de CISA y NSA sobre seguridad en Kubernetes.
