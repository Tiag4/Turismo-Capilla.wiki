# Arquitectura y Reglas de Desarrollo (SSOT)

Este documento centraliza las directrices arquitectónicas y estándares de código obligatorios para el desarrollo del **Portal Turístico de Capilla del Monte**.

## 1. Patrones de Diseño Frontend
- **SOLID y Container-Presentational:** Todo componente que supere ~150 líneas debe desacoplarse. Se deben usar *Smart Containers* (manejo de estado) y *Dumb Components* (UI visual pura).
- **Lógica No Visual:** Toda lógica de *data fetching*, cálculos tarifarios y validaciones se encapsula estrictamente en **Custom Hooks**.
- **Tipado Defensivo (Safe Access):** Obligatorio el uso de Optional Chaining (?.) y Coalescencia Nula (??). *Cero tolerancia a errores "Cannot read properties of undefined".*

## 2. Identidad Visual y UI/UX
- **Tokens de Marca Oficiales:**
  - *Terracota Casonas / Atardecer:* #E06D39 / #C95627 (CTAs de reserva, badges).
  - *Verde Brote Uritorco:* #749B3F / #5C7E30 (Isotipo, naturaleza).
  - *Neutros Cálidos Sand:* #FAF8F5, #F4F0E8 (Fondos).
- **Reglas de Interfaz:**
  - Animaciones fluidas obligatorias (*slide-in/out*, *fade-in/out*) en overlays (modales, drawers).
  - *Scroll Lock* al abrir modales (overflow = 'hidden').
  - Prohibido el uso de lert(), confirm() y prompt() nativos. Utilizar notificaciones *toast* o modales propios.
  - Todo importe monetario debe formatearse con separador de miles en tiempo real.

## 3. Reglas de Git y Flujo de Trabajo
- **Commits Convencionales:** En español para el código fuente (ej. eat(bookings): agregar prevención de colisiones).
- **Staging Granular:** Prohibido el uso de git add . sin revisión previa (git status / git diff).
- **Ramas:** El trabajo principal se integra en develop. Prohibido trabajar directamente sobre main.
- **Restricciones Destructivas:** Cero operaciones de borrado masivo o mutaciones destructivas en la base de datos de producción sin validación.
