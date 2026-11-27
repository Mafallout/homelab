# El servidor

Un HP EliteDesk 800 G4 Mini (i5-8500T, 16 GB, NVMe de 1 TB) con Debian 13 sin entorno gráfico.

## Antes de fiarme de él

Antes de montar nada le pasé memtest una noche entera, con 12 pasadas sin errores, y miré el SMART del disco, que estaba limpio. Después activé Secure Boot, que para memtest había que quitar.

## Que no se quede parado

- Actualizaciones de seguridad automáticas con unattended-upgrades.
- Se enciende solo cuando vuelve la luz después de un corte (ajuste de la BIOS).
- Si se cuelga, el watchdog de la placa lo reinicia.

## Ruido

La CPU va sin turbo y, de noche, a media velocidad, para que no se oiga el ventilador. Las cifras están en [monitorizacion.md](monitorizacion.md).
