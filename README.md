# 🏝️ Dynamic Island for Windows

Una implementación fluida, moderna y liviana de la **Dynamic Island** para Windows, desarrollada en **Python 3** y **PyQt6**.

El proyecto integra eventos e interacciones visuales adaptativas en la parte superior de la pantalla, sincronizándose en tiempo real con las APIs de medios y notificaciones del sistema operativo.

---

## ✨ Características Principales

* 🎵 **Control de Medios en Tiempo Real**: Sincronización automática con Spotify, navegadores y reproductores multimedia de Windows mediante `winsdk`.
* 🔔 **Notificaciones Integradas**: Lectura e interacción con notificaciones nativas del sistema.
* ⚡ **Animaciones Fluidas**: Renderizado de alta precisión con aceleración gráfica y cálculo de bordes adaptativos.
* 🛠️ **Personalización**: Temas, colores de acento dinámicos y ajustes de escala en tiempo real.
* 🪟 **Integración Nativa**: Soporte para capas transparentes de Windows (`WA_TranslucentBackground`) y optimización de renderizado DWM.

---

## 📦 Descargas & Releases

Puedes descargar la versión ejecutable directa (sin necesidad de instalar Python) desde la sección de **[Releases / Lanzamientos](../../releases)**:

* 🚀 **Última Versión Estable**: [`v1.0.0`](../../releases/latest)
  * Incluye `.exe` portable listo para ejecutar en Windows 10 / 11.
  * Correcciones de rendimiento y sincronización de animaciones.

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje**: Python 3.10+
* **Interfaz Gráfica**: PyQt6 (QtWidgets, QtGui, QtCore, QtSvg)
* **Integración OS**: `winsdk` (Windows SDK), `ctypes`, `psutil`

---

## 🚀 Ejecución desde Código Fuente

Si prefieres ejecutar el código directamente o contribuir al desarrollo:

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/TU_USUARIO/dynamic-island-windows.git](https://github.com/TU_USUARIO/dynamic-island-windows.git)
   cd dynamic-island-windows
Instala las dependencias necesarias:

Bash
pip install PyQt6 winsdk psutil
Ejecuta la aplicación:

Bash
python isla.py
📜 Licencia
Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.
