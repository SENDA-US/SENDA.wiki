# 🏃‍♂️ Metodología y Evolución (Sprints)

El proyecto se ha desarrollado utilizando la metodología ágil **Scrum**, dividido en 4 iteraciones semanales.

## 🏁 Sprint 1: Fundamentos y Autenticación
*   **Objetivo:** Asentar los cimientos arquitectónicos.
*   **Hitos:**
    *   Configuración del entorno y base de datos.
    *   Diseño del modelo relacional (ORM) y creación de entidades.
    *   Implementación de OAuth 2.0 y obtención de los primeros tokens.
    *   Lógica básica de gestión de participantes, dispositivos y asignaciones.

## ⚙️ Sprint 2: Automatización y Web Panel
*   **Objetivo:** Automatizar la descarga y crear la interfaz web.
*   **Hitos:**
    *   Implementación de Celery + Redis (sincronización cada 5 min).
    *   Refactorización de OAuth para evitar la caducidad del token a los 7 días.
    *   Creación de la API REST y el panel web en React.
    *   Sistema de exportación de datos (CSV y Excel) y registro de incidencias.

## 🎨 Sprint 3: Contenedores y UI
*   **Objetivo:** Dockerizar el sistema y mejorar la experiencia visual.
*   **Hitos:**
    *   Contenedorización completa (`docker-compose.yml`).
    *   Implementación del modo oscuro e internacionalización (ES/EN).
    *   Refactorización de filtros y validación de fechas futuras en exportaciones.
    *   Creación de *landing page* corporativa.

## 🚀 Sprint 4: Producción y Optimización
*   **Objetivo:** Despliegue final en la Universidad de Sevilla.
*   **Hitos:**
    *   Despliegue en la VM de la US con PostgreSQL real.
    *   Implementación de **Delta Sync** (optimización drástica de tiempos usando `SyncCursor`).
    *   Sistema de notificaciones de alertas automáticas por correo (Batería baja).
    *   Adaptación responsive (móviles) y ajustes de seguridad en producción.