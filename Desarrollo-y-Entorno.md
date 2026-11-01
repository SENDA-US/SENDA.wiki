# 💻 Guía de Desarrollo y Entorno

El [README principal](https://github.com/SENDA-US/SENDA) cubre la instalación rápida y los requisitos básicos. Esta página detalla los entresijos del desarrollo diario, la configuración avanzada de Docker y el flujo de trabajo en el entorno local o de laboratorio.

## 🐳 Gestión de Contenedores Docker

El proyecto cuenta con varios servicios: `senda_web` (backend), `senda_frontend`, `senda_redis`, `senda_celery_worker` y `senda_celery_beat`.

*   **Reiniciar un solo servicio:** Si haces cambios en el archivo `vite.config.ts` o en las variables de entorno, debes reiniciar el contenedor afectado para que los cambios surtan efecto:
    ```bash
    docker restart senda_frontend
    docker restart senda_web