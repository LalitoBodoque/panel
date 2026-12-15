# Panel

EvaDí y Proyectos en pestañas, más un botón que abre CalenGoo por Tasker. Se ve en https://lalitobodoque.github.io/panel/

- `index.html`: la barra y las pestañas. No lleva claves ni datos: cada app usa los suyos.
- `sw.js`: guarda el panel en el cel. Cada cambio en este repo sube `VERSION` (`panel-v2`, `panel-v3`...).
- Los cambios de EvaDí y Proyectos se hacen en sus repos; aquí se ven solos.
- Abrir sin recargar: `start_url` lleva `#abrir` y `launch_handler` pide `focus-existing`. Si el Panel ya está abierto, el ícono o Tasker solo lo traen al frente. Un cambio en `manifest.json` entra en el cel al reinstalar la app (y entonces hay que volver a escoger Panel en la tarea de Tasker `Boton Panel abrir`).
