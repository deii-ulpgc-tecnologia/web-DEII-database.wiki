# Authentication

La API usa autenticación JWT.

### Nota

El login usa `username`, no `email`.

## Obtener token
Haz una petición `POST` a:

```text
/api/login/
```

Body JSON:
```json
{
  "username": "tu_usuario",
  "password": "tu_password"
}
```
Ejemplo:
```bash
curl -X POST http://127.0.0.1:8000/api/login/ \
  -H "Content-Type: application/json" \
  -d '{
    "username": "tu_usuario",
    "password": "tu_password"
  }'
```
Respuesta esperada:
```json
{
  "refresh": "token_refresh",
  "access": "token_access"
}
```

## Verificar token

Haz una petición `POST` a:
```text
/api/login/verify/
```

Body JSON:
```json
{
  "token": "token_access"
}
```

Ejemplo:
```bash
curl -X POST http://127.0.0.1:8000/api/login/verify/ \
  -H "Content-Type: application/json" \
  -d '{
    "token": "token_access"
  }'
```

Si el token es válido, la respuesta será `200 OK`.

## Usar token en rutas protegidas

Incluye el token en la cabecera:

```text
Authorization: Bearer token_access
```

Ejemplo:
```bash
curl http://127.0.0.1:8000/api/alguna-ruta/ \
  -H "Authorization: Bearer token_access"
```
