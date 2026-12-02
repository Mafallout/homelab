<div align="center">

# homelab

Estoy montando un pequeño servidor en casa para la red de mi familia.<br>
Es el DNS de la casa y filtra la publicidad y los rastreadores, guarda copias cifradas de su configuración y lo administro desde fuera sin abrir puertos.

Bitácora: [jdsantana.com/homelab](https://jdsantana.com/homelab)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/grafana-oscuro.webp">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/grafana-claro.webp">
  <img alt="Panel de Grafana con los últimos 7 días del servidor." src="docs/img/grafana-claro.webp">
</picture>

## Cómo está montado

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/esquema-oscuro.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/esquema-claro.svg">
  <img alt="Esquema: los aparatos de casa usan el mini PC como DNS, con 1.1.1.1 de segundo DNS sin filtrar. Yo entro desde fuera por Tailscale. El mini PC hace copias a Cloudflare R2 y al WD Gold de 10 TB." src="docs/img/esquema-claro.svg">
</picture>

- El router reparte dos DNS: el del servidor y 1.1.1.1 de respaldo. Lo he probado dejando el servidor apagado dos horas y la casa sigue con internet.
- AdGuard va en Debian, sin Docker, porque la familia depende de él y así arranca aunque Docker falle. Caddy también va en el sistema.
- Lo demás va en contenedores, cada uno con su versión fijada y su límite de memoria.
- Desde fuera solo se llega por Tailscale: el router no reenvía ningún puerto al servidor.

> [!NOTE]
> AdGuard da servicio a 16 aparatos de casa, pero los móviles Android casi no pasan por el filtro: mandan la mayoría de sus consultas al DNS de respaldo, 1.1.1.1. Para arreglarlo tendría que quitar el respaldo, y entonces la casa se quedaría sin internet si se cae el servidor, así que lo dejo así.

## Qué hay montado

### La base

- HP EliteDesk 800 G4 Mini (i5-8500T, 16 GB, NVMe de 1 TB) con Debian 13 sin entorno gráfico y con IP fija. Todo lo hago por SSH.
- SSH con llave FIDO2, en dos YubiKey por si pierdo una, sin contraseña y sin login de root. El móvil tiene su propia clave, que solo vale desde casa o por Tailscale.
- Cortafuegos con UFW, que solo deja pasar lo que está en la tabla de [docs/red.md](docs/red.md).
- Actualizaciones de seguridad automáticas, y se reinicia solo si se cuelga. Más detalles en [docs/servidor.md](docs/servidor.md).
- Docker con su propio volumen y logs acotados, para que un contenedor no llene el disco del sistema ([docs/docker.md](docs/docker.md)).
- El disco de 10 TB, por USB, para las fotos y las películas. El servidor arranca igual si falta ([docs/wdgold.md](docs/wdgold.md)).

### Servicios

| Servicio | Para qué | Instalado en | Detalles |
| --- | --- | --- | --- |
| AdGuard Home | DNS de toda la casa, con listas de bloqueo suaves y cifrado hacia fuera y dentro de casa | Debian | [red](docs/red.md) |
| Caddy | Proxy inverso con HTTPS: Kuma, Grafana, Home Assistant y Actual con nombre propio, solo por Tailscale | Debian | [caddy](docs/caddy.md) |
| Uptime Kuma | Vigila cada servicio y me avisa por Telegram si alguno cae | Docker | [uptime-kuma](docs/uptime-kuma.md) |
| Prometheus y Grafana | Gráficas del servidor y avisos al móvil si se calienta, se llena un disco o se queda sin RAM | Docker | [monitorizacion](docs/monitorizacion.md) |
| Home Assistant | La domótica de casa, de momento sin aparatos | Docker | [home-assistant](docs/home-assistant.md) |
| Lista Casa | 12 canales de TDT en abierto para la tele, con su guía, que se preparan solos cada día | Docker | [lista-casa](docs/lista-casa.md) |
| Actual Budget | Mis cuentas, con los movimientos del banco traídos solos. Solo entro desde mi PC y mi móvil | Docker | [actual](docs/actual.md) |

### Avisos y copias

- Copias diarias cifradas con restic en Cloudflare R2 y en el disco de 10 TB. Ya he probado a restaurarlas.
- Un aviso desde fuera: cada 5 minutos el servidor le pregunta a su AdGuard y, si no recibe una IP, me salta una alarma en el móvil.
- Avisos iguales si se caen Docker o Uptime Kuma, si falla una copia o si el disco da señales de fallo.

## Lo que me ha costado

- Docker se salta UFW: un puerto publicado por un contenedor queda abierto aunque `ufw status` no lo diga. Por eso lo que es solo de casa lo publico en la IP de casa del servidor o en `127.0.0.1`.
- Docker 29 guardaba las imágenes fuera de su volumen, en el disco del sistema. Lo vi al medir cuánto ocupaba cada sitio y lo moví.
- El servicio de Caddy de Debian escribía en el log todas sus variables, también el token de Cloudflare. Lo quité y cambié el token.
- La alerta de temperatura de Grafana apuntaba a un aviso de Telegram que todavía no existía, y Grafana no arrancaba. Primero tiene que existir el aviso y después la alerta.
- Los días de fútbol la operadora bloquea parte de Cloudflare, y con eso a veces no llegaban ni la lista de canales ni las copias. La lista se prepara de madrugada, y si falla se queda la del día anterior.

## Siguiente

Immich para las fotos y las luces de mi cuarto en Home Assistant.

## En este repo

- [docs/](docs/): una página por cada parte del servidor, con cómo está montada y por qué.
- [scripts/](scripts/): `lista-casa.py`, que prepara cada día la lista de canales, y `canales.txt`, con los 12 canales.
