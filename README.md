<img width="1171" height="768" alt="Gemini_Generated_Image_l85plsl85plsl85p" src="https://github.com/user-attachments/assets/724a1d9c-6a31-4534-80ca-219dee6ea044" />

# CompileTime OS 💻

<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Arduino_Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino Uno" />
  <img src="https://img.shields.io/badge/TFT_Shield-2.4%22-F37021?style=for-the-badge" alt="TFT Shield 2.4&quot;" />
</p>

**CompileTime OS** es un micro-sistema operativo educativo diseñado para la placa **Arduino Uno** utilizando una pantalla **TFT Shield de 2.4 pulgadas**.
Este proyecto integra una interfaz gráfica táctil, herramientas de monitoreo de sistema y aplicaciones de entretenimiento.

## 👥 Equipo de Desarrollo
Este proyecto fue desarrollado por estudiantes de Ingeniería en Sistemas y Computación:
- **Andrea Santana** <!-- Opcional: enlaza su perfil de GitHub si tiene -->
- **Andres Goméz** <!-- Opcional: enlaza su perfil de GitHub si tiene -->
- **Daniel Suárez** — [@danielsuarez-dev](https://github.com/danielsuarez-dev)

## 🚀 Características del Sistema
El sistema cuenta con cuatro módulos principales accesibles desde el menú de inicio:
- **INFO**: Muestra los créditos del equipo de desarrollo y detalles de la compilación.
- **MONITOR**: Visualiza en tiempo real el tiempo de actividad (Uptime), la memoria RAM disponible y el tipo de CPU.
- **MATRIX**: Una animación visual inspirada en el código "cascada" de la película Matrix.
- **PONG**: Un videojuego clásico con inteligencia artificial básica, sistema de puntuación y efectos de sonido.

<!-- Opcional: cuando tengas una foto o GIF del Arduino físico corriendo MONITOR, MATRIX o PONG, súbelo al repo y descomenta: -->
<!--
## 📸 Vista en Hardware Real
<img src="./demo.gif" width="500" alt="CompileTime OS ejecutándose en Arduino Uno" />
-->

## 🛠️ Especificaciones Técnicas
### Conexiones de la Pantalla (Pines Shield)
Para el correcto funcionamiento del panel táctil y la pantalla, se configuraron los siguientes pines:
- **YP (Y+):** A3
- **XM (X-):** A2
- **YM (Y-):** 9
- **XP (X+):** 8

### Paleta de Colores
El diseño visual utiliza códigos de colores hexadecimales específicos para una interfaz moderna:
- **Azul:** `0x03B3`
- **Naranja:** `0xFB22`
- **Amarillo:** `0xFE40`
- **Gris:** `0x6D36`

## 📦 Requisitos
- **Hardware:** Arduino Uno, Pantalla TFT LCD Shield 2.4".
- **Librerías de Arduino:**
  - `MCUFRIEND_kbv`
  - `Adafruit_GFX`
  - `TouchScreen`

## ⚡ Instalación y carga
1. Clona o descarga este repositorio:
   ```bash
   git clone [https://github.com/danielsuarez-dev/CompileTime-OS.git](https://github.com/danielsuarez-dev/CompileTime-OS.git)
   ```
2. Abre el archivo `Compile_Time_OS.ino` en **Arduino IDE**.
3. Instala las librerías `MCUFRIEND_kbv`, `Adafruit_GFX` y `TouchScreen` desde el **Gestor de Librerías** (`Programa → Incluir Librería → Administrar Bibliotecas...`).
4. Conecta la placa, selecciona **Arduino Uno** en `Herramientas → Placa` y elige el **puerto COM** correspondiente.
5. Haz clic en **Subir** para cargar el programa en la placa.

---

**Topics:** `arduino` · `arduino-uno` · `cpp` · `embedded-systems` · `tft-lcd` · `educational`
