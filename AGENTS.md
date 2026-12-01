# 4u: instrucciones para agentes

App para compartir fotos, vídeos, GIFs, dibujos y animaciones HTML que salen
en un widget del móvil o del escritorio de la otra persona. Responde en
español. **Este repositorio es público**: nunca escribas aquí claves,
contraseñas, correos ni datos personales.

## Dónde está todo

- `desktop/`: escritorio, Tauri 2 (Rust) + React/TypeScript.
- `android/`: Android, Kotlin + Jetpack Compose + Glance (widget).
- `supabase/`: backend (migraciones, funciones Edge). Firebase solo para push.
- `docs/` manda sobre cualquier otra cosa: `PLAN.md`, `DECISIONS.md`,
  `TODO.md` (estado por hitos), `SETUP-ARCH.md` (instalación y publicación,
  §8), `TAREAS.md` (lo que se hace a mano). Léelos antes de cambios grandes y
  actualízalos si cambia el estado.

## Compilar y probar

- Escritorio en desarrollo: `cd desktop && npm run tauri dev`
  (comprobar: `npm run build` y `cargo build` en `desktop/src-tauri`).
- Android (necesita Java 17, no el de Android Studio):
  `cd android && JAVA_HOME=/usr/lib/jvm/java-17-openjdk ANDROID_HOME=~/Android/Sdk ./gradlew assembleDebug`
  (`installDebug` para instalar en el móvil conectado por USB).
- Base de datos, solo lectura: `npx supabase db query --remote --read-only "…"`.

## Cuidado

- Las migraciones nuevas que llegan a `main` **se aplican solas** en
  producción (integración de GitHub de Supabase). Revísalas bien antes de
  hacer push.
- Publicar versión: `scripts/release.sh X.Y.Z` (commit, tag y push; el CI
  compila y publica). Solo cuando Miguel lo pida.
- Secretos fuera del repo (en `~/.secrets`, `.env`, `google-services.json`,
  `local.properties`; ya ignorados por git). No los leas ni los copies salvo
  que haga falta para la tarea, y nunca los subas.
- No reescribas el historial de git ni hagas push forzado.
- La documentación del PC sobre 4u está en `~/dotfiles/notas/Desarrollos
  personales/4u.md`: actualízala al terminar (y el Registro del día, según
  `~/dotfiles/CLAUDE.md`).
