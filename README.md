# FormaPro — Procesador de Pagos (N8N)

Workflow de automatización en N8N para procesar notificaciones de pago de cursos en línea. Recibe un webhook, valida y normaliza los datos, los persiste en Supabase y envía un email de bienvenida al alumno.

---

## Flujo general

```
POST /pago
    ├─► Respuesta inmediata  {"ok": true}
    └─► Normalizar datos
            └─► Filtrar estados inválidos  (solo completed | refunded)
                    └─► Verificar duplicado en Supabase  (idempotencia)
                            └─► ¿completed o refunded?
                                    ├─► INSERT pago nuevo
                                    │       └─► Email HTML de bienvenida  (si tiene email)
                                    └─► UPDATE estado a refunded
```

---

## Tecnologías

| Herramienta | Uso |
|---|---|
| [N8N](https://n8n.io) | Motor de automatización (self-hosted o cloud) |
| [Supabase](https://supabase.com) | Base de datos PostgreSQL — tabla `pagos` |
| Gmail OAuth2 | Envío de email de bienvenida al alumno |

---

## Estructura del repositorio

```
.
├── FormaPro - PagosWR.json   # Workflow exportado desde N8N
├── pagos_rows.csv            # Datos de prueba (6 pagos de ejemplo)
└── README.md
```

---

## Esquema de la tabla `pagos` en Supabase

```sql
create table pagos (
  id_pago  text primary key,
  email    text,
  nombre   text,
  curso    text,
  importe  numeric,
  moneda   text,
  estado   text,   -- 'completed' | 'refunded'
  fecha    timestamptz
);
```

---

## Payload esperado en el webhook

`POST /webhook/pago`

```json
{
  "id_pago": "PAY-001",
  "email":   "ana@gmail.com",
  "nombre":  "Ana Ruiz",
  "curso":   "Excel Avanzado",
  "importe": "120000",
  "moneda":  "COP",
  "estado":  "completed",
  "fecha":   "2026-05-20T10:00:00Z"
}
```

### Campos y normalización automática

| Campo | Transformación aplicada |
|---|---|
| `id_pago` | Convertido a MAYÚSCULAS |
| `email` | Convertido a minúsculas |
| `nombre` | Espacios múltiples colapsados |
| `importe` | Convertido a número (acepta coma o punto decimal) |
| `moneda` | Convertido a MAYÚSCULAS |
| `estado` | Convertido a minúsculas |
| `fecha` | Convertido a ISO 8601; si está ausente usa `Date.now()` |

### Estados aceptados

| Estado | Acción |
|---|---|
| `completed` | INSERT en Supabase + email de bienvenida |
| `refunded` | UPDATE del registro existente a `refunded` |
| `failed` / otros | Descartado — el flujo se detiene |

---

## Cómo importar el workflow en N8N

1. Abre N8N y ve a **Workflows → Import from file**.
2. Selecciona `FormaPro - PagosWR.json`.
3. Configura las credenciales (ver sección siguiente).
4. Activa el workflow.

---

## Credenciales requeridas

### Supabase

1. En N8N ve a **Credentials → New → Supabase**.
2. Completa **Host** (`https://<tu-proyecto>.supabase.co`) y **Service Role Key**.
3. Nombra la credencial `Supabase account` (nombre que usa el workflow).

### Gmail OAuth2

1. En N8N ve a **Credentials → New → Gmail OAuth2**.
2. Completa con tu Client ID y Client Secret de Google Cloud Console.
3. Nombra la credencial `Gmail account`.

---

## Datos de prueba

El archivo `pagos_rows.csv` contiene 6 registros que cubren los casos principales:

| id_pago | Caso que prueba |
|---|---|
| PAY-001 | Flujo completo con email |
| PAY-003 | Rama `refunded` |
| PAY-004 | Email vacío — no envía correo |
| PAY-005 / PAY-006 / PAY-007 | Flujo normal, cursos distintos |

Puedes cargarlos directamente en la tabla `pagos` de Supabase con:

```sql
-- desde el SQL Editor de Supabase
copy pagos (id_pago, email, nombre, curso, importe, moneda, estado, fecha)
from stdin with (format csv, header true);
-- pega el contenido del CSV aquí
```

---

## Licencia

MIT
