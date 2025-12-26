## 🚀 Despliegue y Hosting

Este proyecto utiliza **Firebase Hosting** y está totalmente automatizado con **GitHub Actions**.

### 🤖 Automatización de Despliegues

| Evento | Entorno | URL | Comportamiento |
| :--- | :--- | :--- | :--- |
| **Pull Request** | Preview | Temporal (vía bot) | Crea una URL de prueba y la publica en un comentario del PR. |
| **Merge a `main`** | Producción | [aitoflower.com](https://aitoflower.com) | Actualiza el sitio oficial inmediatamente. |

### 🛠️ Detección de Entorno
La aplicación detecta automáticamente en qué entorno se está ejecutando mediante la URL (`window.location.hostname`):
- **LOCAL:** `localhost`
- **PREVIEW:** URLs que contienen `--pr-` (Canales de prueba).
- **PROD:** Dominio principal.

> ⚠️ **Nota:** Los entornos de Preview comparten la base de datos de producción. Evita realizar cambios estructurales o borrados masivos en los datos durante las pruebas en PRs.

### 💻 Comandos Manuales
Si necesitas desplegar a mano:
```bash
# 1. Build de Angular
npm run build

# 2. Desplegar a producción
firebase deploy --only hosting