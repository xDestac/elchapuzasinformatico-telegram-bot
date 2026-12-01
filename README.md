# Bot de Telegram RSS para El Chapuzas Informático (`@el_chapuzasinformatico`)

Lee el feed RSS de El Chapuzas Informático (`https://elchapuzasinformatico.com/feed/`) cada 15 minutos mediante GitHub Actions y publica las noticias nuevas en el canal `@el_chapuzasinformatico` con el título, el enlace y la vista previa grande de Telegram.

## Configuración rápida en GitHub

1. **Crea el bot en Telegram (o usa uno existente):**
   - Habla con `@BotFather`, ejecuta `/newbot` y copia el token.
   - Añade el bot como **administrador** del canal `@el_chapuzasinformatico` con permiso para **publicar mensajes**.

2. **Sube este proyecto a un repositorio privado en GitHub.**

3. **Configura los Secrets en GitHub:**
   Ve a `Settings → Secrets and variables → Actions → New repository secret` y añade:
   - `TELEGRAM_BOT_TOKEN`: el token de `@BotFather` *(obligatorio)*.
   - `TELEGRAM_CHAT_ID`: `@el_chapuzasinformatico` *(opcional; si no lo pones, usa `@el_chapuzasinformatico` por defecto)*.
   - `RSS_URL`: `https://elchapuzasinformatico.com/feed/` *(opcional; si no lo pones, usa esa URL por defecto)*.

4. **Prueba manual:**
   Ve a la pestaña **Actions → Publicar RSS El Chapuzas Informático en Telegram → Run workflow**.
   - En la **primera ejecución**, el bot publicará solo la **última noticia** y marcará las anteriores como vistas en `historial.json` para no inundar el canal.
   - A partir de ahí, se ejecutará automáticamente cada 15 minutos.
