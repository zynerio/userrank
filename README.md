# UserRank

Sistema de ranking de usuarios **autoalojado**, escrito en PHP vanilla + MySQL, pensado para juegos que necesitan puntuaciones globales sin depender de servicios externos. Incluye panel de administración, API JSON para enviar y consultar rankings, instalador web y addon oficial para **Godot 4.x**.

## Características

- **Panel de administración** con login (CSRF, bloqueo de intentos, contraseñas con `password_hash`).
- **Varios juegos**, cada uno con su propia **API key** (`uk_…`), que se regenera o borra desde el panel.
- **Reset de rankings por juego**: botón «Borrar puntuaciones» en la ficha de cada juego, ideal para limpiar pruebas.
- **Ranking paginado en la ficha**, organizado en **pestañas** (*Puntuaciones*, *Últimos envíos*, *API y campos*): lista de puntuaciones por mejor resultado de cada jugador, con selector de 10/25/50/100 por página (25 por defecto).
- **Filtros y exportación en la ficha**: país, fase, dificultad y campos filtrables combinados con la paginación, con descarga del ranking en **CSV** o **JSON**.
- **Vista de jugador**: posición global, mejor marca e historial de los últimos envíos (enlace desde cada fila o buscador en la ficha).
- **Activar/desactivar juegos** desde el listado, sin entrar en la ficha.
- **Reglas anti-trampas por juego** (en *Ficha → Ajustes*): intervalo mínimo entre envíos por jugador, rango de puntuación (mín/máx) y límite de envíos por IP/minuto, con respuestas `429`/`400` y `Retry-After`.
- **Baneos** de jugador o IP con motivo y caducidad opcional; la ficha del jugador avisa y permite banear/desbanear.
- **Temporadas** por fecha (activa calculada automáticamente) con selector en la ficha y parámetro `season` en la API (`current`, id o histórico).
- **Feed de actividad**: tarjeta «Actividad reciente» en el Inicio (con IP) y acción `latest` en la API con los últimos envíos.
- **Webhooks** con evento `score_submitted` (+ botón *Probar*), secreto `whsec_…` cifrado, verificación HMAC-SHA256 (`X-Userank-Signature`), cola con reintentos y backoff sin necesidad de cron.
- **Varios administradores**: alta, edición y borrado de usuarios desde el menú «Usuarios» (nadie puede borrarse a sí mismo).
- **Backup .sql** de toda la base de datos desde el Inicio del panel.
- **API JSON** con 5 acciones: `game_info`, `submit_score`, `ranking`, `player_rank` y `latest`.
- **Filtros combinados** en los rankings: país, fase, dificultad y **campos personalizados** por juego (texto o número, configurables como filtrables).
- **Mejor puntuación por jugador**: cada jugador aparece una sola vez en el ranking con su mejor marca.
- **Límite de peticiones** de 120/min por juego con respuesta `429`.
- **Instalador web** en 4 pasos: requisitos, base de datos, configuración y finalizar.
- **Addon GDScript** para Godot 4.x: `UserRank.setup("…")`, señales y callbacks (incluye `latest()`).
- Sin frameworks, sin Composer, sin dependencias de `mod_rewrite` (funciona en hosting compartido).

## Requisitos

| Componente | Mínimo | Recomendado |
|------------|--------|-------------|
| PHP        | 7.4    | 8.x         |
| PHP (ext.) | `pdo_mysql` | + `openssl`, `mbstring` |
| MySQL      | 5.7    | 8.x / MariaDB 10.3+ |
| Servidor   | Apache o Nginx | con HTTPS |

`openssl` se recomienda para guardar las API keys cifradas (AES-256-GCM); sin él, la clave se almacena de forma reversible igualmente.

## Instalación rápida

1. Copia la carpeta del proyecto a tu servidor (ej: `C:\wamp64\www\userank` o `/var/www/userank`).
2. Abre `http://TU-SERVIDOR/userank/install.php` y sigue los 4 pasos.
3. Inicia sesión en el panel, crea un juego y copia su **API key**.

Guía completa (Wamp, VPS, hosting compartido, manual y solución de problemas): **[docs/instalacion.md](docs/instalacion.md)**.

## Uso rápido

Desde cualquier cliente HTTP:

```bash
curl -X POST "https://TU-SERVIDOR/userank/api/index.php?action=submit_score" \
  -H "X-Userank-Key: uk_TU_CLAVE" \
  -H "Content-Type: application/json" \
  -d '{"player":"Ana","score":1500,"country":"ES","phase":"1"}'
```

```bash
curl "https://TU-SERVIDOR/userank/api/index.php?action=ranking&phase=1" \
  -H "X-Userank-Key: uk_TU_CLAVE"
```

Referencia completa (parámetros, filtros, códigos de error, ejemplos de respuesta): **[docs/API.md](docs/API.md)**.

## Godot 4.x

1. Copia `godot/addons/userank` dentro de tu proyecto (`res://addons/userank`).
2. Habilita el plugin **UserRank** en *Proyecto → Ajustes del proyecto → Plugins*.
3. Copia la cadena **«Configuración para Godot»** desde la ficha del juego en el panel y usa:

```gdscript
UserRank.setup("…cadena copiada del panel…")

UserRank.submit_score("Ana", 1500, {"country": "ES"}, {}, func(ok, data, error):
    if ok:
        print("Enviado, id: ", data["id"])
)
```

Guía completa del addon (métodos, señales, errores, exportaciones web): **[docs/godot.md](docs/godot.md)**.

## Estructura del proyecto

```
userank/
├── install.php        Instalador web (borrar tras instalar)
├── index.php          Front controller del panel (?view=…&action=…)
├── api/index.php      API JSON (?action=…)
├── config/            config.php (generado), config.sample.php, schema.sql
├── src/               Clases PHP (Auth, Games, Scores, ApiKeys, …)
├── views/             Plantillas del panel
├── assets/            CSS y JS del panel
├── storage/logs/      Registro de errores (protegido)
├── godot/addons/userank/  Addon para Godot 4.x
├── docs/              instalacion.md, API.md, godot.md
└── .htaccess          Protección de directorios (Apache)
```

## Crear una release

Desde Windows, ejecuta `create_release.bat`. La versión se obtiene de
`config/config.sample.php`; también puede indicarse como primer argumento:

```bat
create_release.bat
create_release.bat 1.2
create_release.bat 1.2 C:\ruta\salida
```

El ZIP se genera en `Backups/release/` por defecto. No incluye `config.php`,
copias de seguridad, registros locales, archivos con secretos, la versión
estática de `web/` ni carpetas auxiliares.

## Seguridad

- Borra `install.php` después de instalar (el instalador se bloquea solo si ya existe `config/config.php` con `installed => true`, pero dejarlo es innecesario).
- Usa **HTTPS** en producción.
- La API key viaja en la cabecera `X-Userank-Key` (o `?key=` como alternativa): guárdala en secreto y regenera si se filtra.
- Todas las escrituras del panel pasan por tokens CSRF; las contraseñas usan `password_hash`.
- Las carpetas `src/`, `config/` y `storage/` devuelven **403** vía `.htaccess` (en Nginx, bloquea también esas rutas — ver instalación).

## Documentación

| Documento | Contenido |
|-----------|-----------|
| [docs/instalacion.md](docs/instalacion.md) | Requisitos, instalación en Wamp/VPS/hosting, manual, problemas |
| [docs/API.md](docs/API.md) | Referencia completa de la API JSON con ejemplos |
| [docs/godot.md](docs/godot.md) | Addon de Godot 4.x: instalación, métodos, señales |
