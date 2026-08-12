# Member Home Spec — Player Passport Dashboard

Domain: `member`

## Capabilities

### 1. Player Passport Home (`/member/home`)

**Status: new**

El home del miembro es un dashboard centrado en los players a cargo del parent.

**Switcher de players** — Barra superior que lista los players del member
(`GET /api/players/`). Seleccionar un player cambia toda la vista (card + KPIs +
listas). Estado por defecto: primer player activo.

**Profile Card (estilo FIFA/pasaporte)** — Card de perfil del player seleccionado
con: foto (si existe), nombre, posición, jersey number, edad, rating/OVR derivado
(por definir), club/categoría. Inspirada en `player-passport.html`.

**KPIs por player** — 3-4 métricas de rápida lectura:
- Último training: fecha + feedback resumen (del report más reciente completed).
- Próximos bookings: count de slots futuros confirmados del player.
- Total actividades trabajadas: count de activities con grade/feedback.
- Total horas entrenadas: suma de duración de sesiones.
- Jersey number: mostrado en la card (no KPI).

**Secciones** (panel derecho, tabs o layout):
- Último training + feedback (inline + link al report).
- Próximos bookings (list).
- Actividad reciente / historial (timeline).

### 2. Player Activity Summary endpoint

**Status: new**

`GET /api/member/players/<id>/summary/` devuelve por player:
- `last_report`: report más reciente completed (id, live_session_id, date, name,
  coach, overall_rating, summary, status).
- `upcoming_bookings`: slots futuros confirmados/attended (count + primeros N).
- `total_activities`: count de activities con grade/feedback.
- `total_hours`: suma de horas (float) de sesiones con report/attend.
- `player`: id, full_name, position, jersey_number, date_of_birth, age, photo.

Respuesta JSON de ejemplo:

```json
{
  "player": {
    "id": 112,
    "full_name": "Mateo Martinez",
    "position": "Defender",
    "jersey_number": 7,
    "age": 12,
    "photo_url": null
  },
  "last_report": {
    "id": 91,
    "live_session_id": 44,
    "session_name": "Sesion de Tiro y Finalizacion",
    "session_date": "2026-08-13",
    "coach_name": "Jose Fernandez",
    "overall_rating": 7.8,
    "summary": "Buen manejo de pierna izquierda...",
    "status": "completed"
  },
  "upcoming_bookings": [{"id": 520, "date": "2026-08-20", "start_time": "18:00", "event_type": "Master Class"}],
  "upcoming_count": 2,
  "total_activities": 34,
  "total_hours": 18.5
}
```

### 3. Frontend types & page

- `services/member/shared/types/passport.ts`: `PlayerSummary`, `PlayerPassportData`.
- `services/member/server/loaders/home.ts` agrega `players` (list) y
  `passport` (summary del player seleccionado) — vía el nuevo endpoint.
- `MemberHomePage.svelte` se reestructura: switcher + card + KPIs + secciones.
- Empty states: player sin reports / sin bookings / sin foto.

## Delta rules

- `jersey_number` ya existe en `Player` — no migrar modelo.
- El switcher recuerda el último player seleccionado en `sessionStorage`.
- La card usa foto real si existe; placeholder con iniciales si no.

## Provenance

Formalized by Open Design from candidate 7388a5f0-e301-439e-b1e2-ae0503c3a37b.
