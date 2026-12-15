# Reglas del repositorio

Cliente web en React + Vite de AgroGestión, con el mismo diseño que la app Flutter. Consume la API FastAPI de `agrogestion` y cada perfil (admin, agricultor, contador, experto) ve solo lo que sus permisos permiten. Hace parte de AgroGestión junto con `agrogestion` (API) y `agrogestion_portada` (portada web).

## Comandos

- Instalar: `npm ci` (Node 24).
- Correr en local: copiar `.env.example` a `.env` y `npm run dev -- --host 127.0.0.1` (puerto 3000). Con `VITE_API_URL=/nube` se prueba contra el backend de la nube sin CORS.
- Probar todo: `npm run lint` y `npm test` (Vitest: `tests/modulos`, `tests/roles` y `tests/vistas`).
- Revisión de diseño, igual que el CI: `npm run build:fake`, `npm run preview:fake` y en otra terminal `node tool/capturar.mjs` (necesita Chrome o `CHROME_PATH`).
- Compilar: `npm run build`. Contenedor: `docker compose up -d --build`.
- Entregar: `node ~/repos/herramientas/skills/git/entregar.js "tipo: descripción" --probar "npm run lint && npm test"`.

## Reglas

- Todo en español: commits, PR, issues y textos de la interfaz.
- Una funcionalidad por rama y por PR, con su issue; commits `tipo: descripción`.
- Nada de force, reset --hard, amend ni rebase sobre lo publicado; se corrige con `git revert`.
- Sin atribución a herramientas de IA en commits, PRs ni archivos. `CLAUDE.md` y `.claude/` nunca se suben.
- Archivos de código de máximo 700 líneas y casi sin comentarios.
- Todo lo nuevo entra con sus pruebas en `tests/`; una pantalla nueva se agrega también a `tests/support/screens.js` para que la revise la captura por anchos. Una tarea solo se cierra con las pruebas en verde y su salida pegada en el PR.
- El `.env` real no se sube; cada variable va documentada en `.env.example`. La dirección de producción sale de la variable `API_BASE_URL` del repositorio.
- Los colores, letras, espacios, radios y sombras nuevos se definen en `src/styles/tokens.css` y se usan como variables.
- Ninguna pantalla se desborda a 320, 390, 820 ni 1280 px.
- Los permisos los decide la API; el cliente solo oculta lo que el perfil no puede usar.
- Datos personales según la Ley 1581 de 2012: nada de datos de la persona en la consola ni en las capturas de prueba (se usa `fakeApi`).
- Dependencias nuevas o actualizadas solo con aprobación; `package-lock.json` siempre va en el PR y el CI instala con `npm ci`.

## Estructura

- `src/main.jsx` y `src/App.jsx`: montaje y rutas; el admin entra a `/panel` y los demás perfiles a `/inicio`.
- `src/styles/`: `tokens.css` (sistema de diseño) y `base.css`.
- `src/components/ui/`: tarjetas, chips, formularios, hojas modales y estados de carga, vacío y error.
- `src/components/layout/`: estructura de la app, selector de finca y botón flotante.
- `src/pages/<módulo>/`: pantallas por módulo (producción, dinero, pecuario, admin, etc.).
- `src/services/`: una llamada al API por recurso; `http.js` maneja token, errores y sesión vencida.
- `src/context/`: sesión, finca activa y avisos. `src/hooks/`: carga asíncrona, confirmaciones y medios.
- `src/lib/`: permisos por perfil, formato de cifras, etiquetas y municipios del DANE.
- `src/dev/fakeApi.js`: API simulada que usan las pruebas y el modo `fake` (`vite --mode fake`).
- `tests/`: `modulos/`, `roles/`, `vistas/` y `support/` (arnés y lista de pantallas).
- `tool/capturar.mjs`: abre cada pantalla en cuatro anchos, guarda capturas y falla si algo se desborda.
- `Dockerfile`, `docker-compose.yml` y `docker/` (`nginx.conf`, `seguridad.conf`): imagen con nginx para Coolify, rutas de React y cabeceras de seguridad.
