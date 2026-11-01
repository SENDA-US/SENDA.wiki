# 🏗️ Arquitectura y Modelo de Datos

La plataforma sigue una **Arquitectura en Capas** para garantizar el desacoplamiento y la mantenibilidad.

## 🧱 Capas de la Aplicación
1. **Capa de Presentación:** Interfaz web gráfica (React + Tailwind).
2. **Capa de Lógica de Negocio:** Reglas, OAuth 2.0, ETL (Django + Celery).
3. **Capa de Acceso a Datos:** ORM de Django.
4. **Capa de Persistencia:** Base de datos relacional (PostgreSQL).

## 🔐 Estrategia OAuth 2.0 (Cuenta por participante)
Se decidió implementar **una cuenta Google por participante** (en lugar de una por pulsera).
*   **Ventaja principal:** Aislamiento total de los datos. Si una pulsera se reasigna a otro participante, los datos fisiológicos no se mezclan.
*   **Gestión de Tokens:** El sistema renueva automáticamente el *Access Token* usando el *Refresh Token*. El estado se monitoriza (`ACTIVE`, `EXPIRED_OR_REVOKED`) y se generan alertas si el usuario debe reconectar su cuenta.

## 🗃️ Entidades Principales de la Base de Datos (PostgreSQL)

*   **`Participant`:** Almacena el código del participante (`SENDA_001`, `PILOTO_002`), correo y estado.
*   **`Fitbit`:** Inventario físico (`F_001`). Su estado (Free, In use, Maintenance, Inactive) se calcula dinámicamente.
*   **`Assignment`:** Tabla intermedia para el estudio rotativo (fechas de inicio, fin estimado y fin real).
*   **`GoogleAccount`:** Almacena credenciales OAuth (Access Token, Refresh Token, expiración).
*   **`PhysiologicalData`:** Tabla genérica para variables (sueño, pasos, HR, SpO2, etc.) con marcas de tiempo.
*   **`SyncLog`:** Historial de cada proceso de sincronización (éxito/error, registros descargados).
*   **`SyncCursor`:** *Crucial para la optimización.* Guarda el `timestamp` de la última descarga exitosa por cuenta y variable, permitiendo el **Delta Sync** (descargar solo datos nuevos).
*   **`Alert`:** Centraliza incidencias (batería baja, token expirado, dispositivo apagado) con prioridad y estado.