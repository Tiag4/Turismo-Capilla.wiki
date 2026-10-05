## 1. Nombre del proyecto

**Portal Turístico y Motor de Reservas (OTA) Capilla del Monte**
*(Evolución del proyecto original "Landing Turismo Capilla del Monte")*

---

## 2. Integrantes del proyecto

* **Tiago Nicolitsis**
* **Martino Costigliolo**
* **Juan Larcher**

---

## 3. Descripción general del proyecto

El proyecto ha evolucionado de una simple landing page a una **plataforma web turística y motor de reservas (OTA)** integral para la localidad de Capilla del Monte, Córdoba.

La plataforma no solo centraliza información para turistas, permitiendo buscar atractivos y alojamientos, sino que cuenta con un **Dashboard Administrativo** para que los prestadores y la comisión de turismo gestionen la oferta y demanda en tiempo real.

---

## 4. Actores Clave y Roles

1. **Turista:** Consulta atractivos/paseos serranos, busca alojamientos disponibles y realiza solicitudes de reserva.
2. **Cabañero / Prestador:** Administra sus establecimientos, fotos, tarifas por noche y gestiona reservas (confirmar/cancelar).
3. **Comisión de Turismo (Admin):** Administra el portal, aprueba las cabañas dadas de alta por los prestadores (habilitación mediante isActive = true), modera contenidos e invita prestadores formalmente adheridos.

---

## 5. Arquitectura y Tecnologías (Multirepo)

El desarrollo se rige bajo una estricta arquitectura **Multirepo**:

* **Frontend (Portal y Dashboard):**
  * **Portal Turístico:** Aplicación pública orientada a conversión (CRO).
  * **Dashboard:** Aplicación privada de gestión (backoffice).
  * *Tecnologías:* Astro 5, React, Tailwind CSS v4.
  * *Patrones:* Componentes desacoplados (Container-Presentational), Custom Hooks, y tipado defensivo estricto (Optional Chaining).
* **Backend (API REST y Negocio):**
  * Se encarga de la lógica transaccional y prevención de overbooking (solapamiento de fechas de reserva).
  * *Stack Base de Datos:* PostgreSQL.
  * *Stack Lógica:* Java (Spring Boot) / Node.js (NestJS + Prisma).

---

## 6. Estado Actual y Últimos Avances

**Estado: En Fase de Desarrollo Activo (Integración Core)**

El equipo está trabajando sobre la rama develop integrando la funcionalidad administrativa con el portal de cara al cliente. Los últimos hitos incluyen:
* **Flujo de Aprobación de Alojamientos:** Desarrollo del circuito donde el cabañero da de alta una propiedad y la Comisión de Turismo (Admin) la aprueba desde el Dashboard para que impacte automáticamente en el Portal.
* **Unificación de Entornos:** Sincronización del Dashboard (puerto 5174) y el Portal (puerto 5173) contra la misma base de datos local para desarrollo integral.
* **Separación de Vistas del Dashboard:** Creación de rutas modulares (ej. /prestadores) para diferenciar los paneles de administración de la Comisión frente a los paneles de los Cabañeros.
