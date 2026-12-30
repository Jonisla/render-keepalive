# render-keepalive

Mantiene despierto el bot de María en Render (plan free) con pings HTTP externos.

## Cómo funciona

- Un workflow de GitHub Actions corre un loop de ~5h20m haciendo ping a
  `https://agente-laboral-maria.onrender.com/api/ping` cada 4 minutos.
- Antes de terminar, el mismo workflow dispara la siguiente ejecución, así no
  depende del cron de GitHub (que puede saltear horas).
- Un cron horario queda como respaldo por si la cadena se corta.
- Cada ~25 días hace un commit de heartbeat para mantener activo el repo.
