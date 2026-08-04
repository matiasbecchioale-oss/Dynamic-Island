# 🏝️ Dynamic Island for Windows

![GitHub release (latest by date)](https://img.shields.io/github/v/release/matiasbecchioale-oss/Dynamic-Island?style=for-the-badge&color=blue)
![GitHub stars](https://img.shields.io/github/stars/matiasbecchioale-oss/Dynamic-Island?style=for-the-badge&color=gold)
![GitHub forks](https://img.shields.io/github/forks/matiasbecchioale-oss/Dynamic-Island?style=for-the-badge&color=orange)
![GitHub license](https://img.shields.io/github/license/matiasbecchioale-oss/Dynamic-Island?style=for-the-badge&color=green)
![Python Version](https://img.shields.io/badge/python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)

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

* 🚀 **Última Versión Estable**: [`v1.3.0b`](../../releases/latest)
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
   git clone [https://github.com/matiasbecchioale-oss/dynamic-island-windows.git](https://github.com/TU_USUARIO/dynamic-island-windows.git)
   cd dynamic-island-windows
Instala las dependencias necesarias:

```
pip install PyQt6 winsdk psutil
```

Ejecuta la aplicación:

```
python isla.py
```

📜 Licencia
Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.

```
#### matiasbecchioale-oss
matiasbecchioale@gmail.com
