# Proxy Render v2 (Control de rutas en Laravel)

Proxy reverso simplificado para Render.com donde **Laravel controla las rutas**.

## Diferencias con proxy-render (v1)

| Característica | v1 (proxy-render) | v2 (proxy-render-nuevo) |
|----------------|-------------------|-------------------------|
| Control de rutas | Nginx (variables de entorno) | Laravel (tabla `proxy_routes`) |
| ALLOWED_PATHS | Variable de entorno | Columna en BD |
| BLOCKED_PATHS | Variable de entorno | Columna en BD |
| ROOT_REDIRECT | Variable de entorno | Columna en BD |
| Cambios de config | Requiere redeploy | Dinámico (BD) |

## Configuración

### 1. Registrar el proxy en Laravel

Antes de desplegar, registra el dominio en la tabla `proxy_routes`:

```php
use App\Models\ProxyRoute;

ProxyRoute::create([
    'domain' => 'mi-proxy.onrender.com',
    'nombre' => 'Mi Proxy',
    'allowed_paths' => 'panel,api,assets',  // Rutas permitidas (vacío = todas)
    'blocked_paths' => '.env,.git,vendor',   // Rutas bloqueadas
    'root_redirect' => '/panel/inicio',      // Redirección de /
    'estado' => 'Activo'
]);
```

### 2. Variables de entorno en Render

Solo necesitas configurar:

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `LARAVEL_APP_URL` | URL del backend Laravel | `https://zcentral.onrender.com` |
| `PORT` | Puerto (Render lo configura) | `8080` |
| `MAX_UPLOAD_SIZE` | Límite de upload en MB | `100` |
| `PROXY_TIMEOUT` | Timeout en segundos | `60` |

### 3. Desplegar en Render

1. Crear nuevo Web Service en Render
2. Conectar este repositorio
3. Seleccionar Docker como entorno
4. Configurar las variables de entorno
5. Desplegar

## Flujo de una petición

```
Usuario → Proxy Render v2 → Cloudflare → Laravel
                 ↓
        ¿Es archivo estático?
           ↓           ↓
          Sí          No
           ↓           ↓
    Cache local    Laravel decide:
    (30 días)      - ¿Ruta permitida?
                   - ¿Redirigir raíz?
                   - ¿Bloquear?
```

## Cache de archivos estáticos

El proxy cachea automáticamente estos tipos de archivos por **30 días**:

```
css, js, jpg, jpeg, png, gif, ico, svg, webp,
woff, woff2, ttf, eot, otf, mp4, webm, pdf
```

### Headers de respuesta

| Header | Valor |
|--------|-------|
| `Cache-Control` | `public, immutable` |
| `Expires` | 30 días |
| `X-Cache-Status` | `HIT`, `MISS`, `EXPIRED` |

### Verificar cache

```bash
curl -I https://mi-proxy.onrender.com/css/app.css
# Buscar: X-Cache-Status: HIT
```

## Gestión de rutas

Todas las configuraciones se manejan desde Laravel:

```php
// Cambiar rutas permitidas
$proxy = ProxyRoute::where('domain', 'mi-proxy.onrender.com')->first();
$proxy->allowed_paths = 'panel,api,nuevo-modulo';
$proxy->save();

// Desactivar proxy
$proxy->estado = 'Inactivo';
$proxy->save();

// Cambiar redirección
$proxy->root_redirect = '/nueva-pagina';
$proxy->save();
```

Los cambios son **inmediatos**, sin necesidad de redesplegar el proxy.

## Proxy HTTP para Telegram

Este proxy también incluye funcionalidad de **proxy HTTP forward** para peticiones salientes a la API de Telegram, útil cuando la IP del servidor principal está bloqueada por Telegram.

### ¿Cómo funciona?

```
Laravel (VPS bloqueada) → Proxy Render → api.telegram.org
                            (IP limpia)
```

### Endpoint disponible

**POST** `/telegram-proxy.php`

**Payload:**
```json
{
  "bot_token": "tu_token_de_bot",
  "method": "sendMessage",
  "params": {
    "chat_id": "123456789",
    "text": "Mensaje de prueba",
    "parse_mode": "Markdown"
  }
}
```

**Respuesta:** La respuesta original de la API de Telegram

### Uso desde Laravel

El `TelegramController` usa automáticamente este proxy. Detecta el dominio del proxy mediante el header `X-Proxy-Domain` y usa ese mismo proxy para las peticiones salientes:

```php
// Petición entra por: https://proxy1.onrender.com
// Header X-Proxy-Domain: proxy1.onrender.com
// Laravel usa: https://proxy1.onrender.com/telegram-proxy.php
// Proxy reenvía a: https://api.telegram.org/bot{token}/...
```

### Ventajas

- **Sin bloqueo**: Telegram ve la IP de Render, no la del VPS
- **Automático**: Usa el mismo proxy por el que entró la petición
- **Multi-proxy**: Cada dominio usa su propio proxy
- **Fallback**: Si no detecta proxy, hace petición directa (desarrollo local)
