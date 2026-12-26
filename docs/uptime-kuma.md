# Uptime Kuma

Uptime Kuma comprueba cada minuto que cada servicio responde y, si alguno cae, me avisa por Telegram con un bot mío.

Ahora vigila el DNS de AdGuard (le pregunta por `cloudflare.com` y espera una IP), el panel de AdGuard, Grafana, Home Assistant, Actual, Caddy y su certificado, y la lista de canales de la tele. Cada servicio nuevo entra aquí en cuanto existe.

También vigila el router e internet por separado, para saber si ha fallado la línea o la red de casa. Sin internet el Telegram no sale, así que me entero cuando vuelve.

Kuma está dentro del servidor, así que si el servidor se apaga no avisa nadie. Para eso está el latido de Healthchecks, que avisa desde fuera si la máquina deja de dar señales. Otro aviso de Healthchecks salta si Kuma deja de responder.

## Cómo está montado

- En Docker con `network_mode: host`. Escucha solo en `127.0.0.1` y entro por `kuma.lab.jdsantana.com`, con Caddy.
- Versión exacta fijada (2.5.13). La actualizo yo a mano.
- Límite de 512 MB de memoria. En reposo usa unos 130 MB.
- Sin permisos de más: sin `NET_RAW` y con `no-new-privileges`. Sus datos, que llevan el token del bot de Telegram, solo los lee root.
- Base de datos SQLite, que es un solo fichero. Antes de la copia diaria se vuelca con `VACUUM INTO`, para copiarla entera aunque Kuma esté escribiendo en ella.
