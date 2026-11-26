# Actual Budget

Actual Budget es donde llevo mis cuentas: el dinero que entra lo reparto en categorías (gastos fijos, el día a día, ahorro) y veo cuánto me queda en cada una. Los movimientos del banco llegan solos.

## Cómo está montado

- En Docker, con la versión fijada y un límite de 256 MB. Usa unos 60 MB.
- Con su propio usuario y no como root, el sistema de ficheros en solo lectura salvo su carpeta de datos, sin capacidades (`cap_drop: ALL`) y con `no-new-privileges`.
- Su puerto solo escucha en `127.0.0.1`. Entro por Caddy, en `finanzas.lab.jdsantana.com`, y Caddy solo deja pasar a mi PC y a mi móvil, no al resto de aparatos de Tailscale.
- Solo se entra con contraseña: quité las otras formas de entrar que trae de serie.

## El banco

Los movimientos llegan con Enable Banking, que conecta con el banco por la normativa europea de pagos (PSD2). Va en modo restringido, que es gratis y solo ve las cuentas que yo vinculo. El permiso del banco dura 90 días y luego se renueva desde Actual.

## La copia

Sus bases de datos son SQLite y entran en la copia diaria, volcadas antes con `VACUUM INTO`, como las de Kuma, Grafana y Home Assistant. No uso el cifrado propio de Actual porque las copias ya van cifradas con restic. La probé restaurando la copia del disco de 10 TB en un contenedor aparte y entrando con la contraseña: estaban las cuentas y los saldos.

## Lo que me encontré

En la versión que uso, Enable Banking todavía es experimental: no sale hasta que lo activas en las preferencias de Actual, y la documentación no lo dice. La primera vez que vinculé la cuenta dejé la fecha de inicio vacía y trajo 147 movimientos viejos, así que la vacié y la volví a vincular con fecha de inicio.
