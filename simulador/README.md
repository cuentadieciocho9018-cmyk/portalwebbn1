# Análisis Crediticio — Proyecto Standalone

Formulario de solicitud de crédito Banpro extraído del proyecto principal.
Funciona como sitio independiente.

## Estructura

```
analisis/
├── index.php          # Página principal (era solicitud.php)
├── cargando.html      # Pantalla de carga post-submit
├── send.php           # Endpoint que envía datos a Telegram
├── data.php           # Configuración (token + chat_id de Telegram)
├── styles.css         # Estilos completos del formulario
├── script.js          # Lógica de pasos, validaciones, fetch
├── protect.js         # Anti-inspección cliente
└── img/
    ├── IMG_2691.PNG   # Imagen de la tarjeta producto
    └── IMG_2696.PNG   # Logo
```

## Flujo

1. Usuario entra a `index.php`
2. Completa el formulario multi-paso (datos personales + simulación)
3. Click en "Solicitar Ahora" → `script.js` envía datos a `send.php`
4. `send.php` envía mensaje a Telegram
5. Usuario es redirigido a `cargando.html` → vuelve a `index.php`

## Deploy

### Requisitos
- PHP 7.4+
- Servidor con `file_get_contents` o `curl` habilitado (para llamar Telegram API)

### Configuración
1. Edita `data.php`:
   ```php
   <?php
   $token   = 'TU_BOT_TOKEN';
   $chat_id = 'TU_CHAT_ID';
   ```
2. Sube todos los archivos a Heroku/cualquier hosting PHP
3. Listo

### Heroku
```bash
git init
git add .
git commit -m "Initial commit"
heroku create nombre-app
git push heroku master
```

Crea un `composer.json` mínimo si Heroku lo pide:
```json
{ "require": { "php": ">=7.4" } }
```

## Notas

- Es independiente del gate/cloaking del proyecto original
- No requiere sesión previa
- Los datos van directo a Telegram vía bot
