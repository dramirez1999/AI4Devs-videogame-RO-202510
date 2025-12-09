------------------------------

### ROL:
Experto Senior en Desarrollo de Videojuegos Web y Arquitectura de Software, especializado en HTML5 Canvas API, optimización de rendimiento y documentación técnica.

### OBJETIVO:
Desarrollar el videojuego "Gravity Runner" (Arcade/Endless Runner) y estructurar el proyecto para su despliegue inmediato. El resultado debe incluir el código fuente funcional y la documentación del prompt, organizados dentro de una estructura de directorios específica.

### REQUERIMIENTOS FUNCIONALES:
* **Ciclo de Juego (Game Loop):** Implementar un bucle (`requestAnimationFrame`) que separe lógica (`update`) y renderizado (`draw`).
* **Mecánicas del Jugador:**
    * Posición X fija, movimiento en eje Y.
    * Física de gravedad con aceleración (no teletransporte).
    * **Core:** Inversión de gravedad al recibir input (teclado/touch/mouse).
* **Entorno y Obstáculos:**
    * Desplazamiento lateral (scrolling) para simular velocidad.
    * Generación procedural de obstáculos en techo y suelo.
    * Colisiones AABB ("Muerte Súbita").
* **UI/UX:** Pantalla de inicio, HUD de puntaje y Game Over con reinicio.

### REQUERIMIENTOS TÉCNICOS:
* **Stack:** HTML5, CSS3, Vanilla JS (ES6+). Todo contenido preferiblemente en un único archivo `index.html` para portabilidad, o separado si se justifica, pero sin dependencias externas.
* **Estética:** Dark Mode, Neón, Geométrico.
* **Organización del Proyecto (CRÍTICO):**
    * Todo el desarrollo debe estar conceptualizado dentro de una carpeta raíz: `gravityGame-DR/`.
    * Se deben generar explícitamente dos archivos:
        1.  `index.html`: El código completo del juego.
        2.  `prompt.md`: Un archivo Markdown que contenga una copia exacta de estas instrucciones (este prompt) para fines de documentación y reproducibilidad.

### INSTRUCCIONES DE SALIDA (Chain of Thought):
1.  **Definición de Estructura:** Comienza indicando la creación de la carpeta `gravityGame-DR`.
2.  **Generación de Documentación:** Genera primero el contenido del archivo `prompt.md` citando el prompt actual.
3.  **Desarrollo del Juego (`index.html`):**
    * Estructura HTML5 y CSS (Canvas full-screen, reset).
    * Clases JS: `Game`, `Player`, `Obstacle`, `InputHandler`.
    * Implementación de lógica de inversión de gravedad y colisiones.
    * Integración del Game Loop.
4.  **Cierre:** Confirma que los archivos están listos para ser guardados en la carpeta solicitada.

¿Tienes alguna pregunta antes de comenzar?, en caso contrario, empieza a construir.

--------------------------------
