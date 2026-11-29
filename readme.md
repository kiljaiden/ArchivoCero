# 🕵️‍♂️ ARCHIVO CERO: Investigación Algebraica

**Archivo Cero** es una aplicación web educativa e interactiva (gamificada) desarrollada en un único archivo HTML/CSS/JS autocontenido. Su objetivo es reforzar el aprendizaje de los fundamentos del álgebra mediante una narrativa de investigación forense y resolución de casos, alineada con el **ODS 4: Educación de Calidad**.

---

## 🎯 Propósito Académico

* **Asignatura:** Matemática Básica
* **Actividad:** Producto Académico N° 03 (PA3)
* **Enfoque:** Aprendizaje basado en retos, retroalimentación formativa inmediata y visualización de progreso por competencias.

---

## ✨ Características Principales

* **🗺️ Mapa Interactivo de Despliegue:** Recorrido visual en SVG con desplazamiento dinámico del agente (`🕵️`) a través de 6 áreas temáticas y una Bóveda Núcleo final.
* **📚 6 Áreas y 30 Casos Progresivos:**
  1. **Área 01 – Recepción:** Ecuaciones lineales
  2. **Área 02 – Sensores:** Inecuaciones lineales
  3. **Área 03 – Balística:** Ecuaciones cuadráticas
  4. **Área 04 – Tolerancias:** Valor absoluto
  5. **Área 05 – Proporciones:** Expresiones racionales
  6. **Área 06 – Estructural:** Polinomios y factorización
* **🚨 Alerta de Intrusión (`SYSTEM BREACH`):** Ante una respuesta incorrecta, se activa una pantalla de diagnóstico que explica el error algebraico cometido y brinda una pista para corregirlo.
* **🎁 Sistema de Recompensas por Zona e Ítems Tácticos:**
  * Completar cada área otorga **+1 Vida (`♥`)**, **+200 puntos** e ítems gratuitos (`🎯 50/50`, `💡 Pista`, `🧊 Congelar tiempo`, `⏭ Omitir caso`).
  * Sistema de **rachas y multiplicadores de combo** (`x1.5`, `x2`, `x3`).
* **🏅 Logros e Informe de Dominio:** 12 insignias desbloqueables, estadísticas de precisión por área y modo de repaso de ejercicios fallados.
* **🔓 Bóveda Núcleo y Certificado Imprimible:** Validación final de 3 claves algebraicas que genera un certificado de culminación listo para imprimir o guardar en PDF.
* **♿ Accesibilidad y Personalización:** Controles para tamaño de fuente (`A−` / `A+`), alto contraste, reducción de animaciones, sonido sintetizado (Web Audio API) y temporizador opcional.

---

## 🚀 Instalación y Uso

Al estar construido como una aplicación **Single-File** sin dependencias externas:

1. **Clona o descarga este repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/archivo-cero-algebra.git
   ```
2. **Ejecuta el juego:**
   * Abre el archivo `index.html` directamente en cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
   * *Opcional:* Publícalo gratuitamente activando **GitHub Pages** en la configuración del repositorio (`Settings > Pages > Deploy from a branch`).

---

## 🎮 Controles y Atajos de Teclado

| Tecla | Acción |
| :--- | :--- |
| `1`, `2`, `3`, `4` | Seleccionar opción de respuesta en el caso activo |
| `Enter` | Avanzar al siguiente caso o purgar la alerta de fallo |
| `Esc` | Cerrar ventanas modales abiertas (Logros, Ajustes, Reglas) |

---

## 🛠️ Tecnologías Utilizadas

* **HTML5 Semántico & SVG** (Mapa interactivo y animaciones de trayectoria)
* **CSS3** (Variables CSS, Grid/Flexbox, diseño responsivo, estilos de impresión `@media print`)
* **JavaScript Vanilla (ES6+)** (Gestión de estado en `localStorage`, efectos de partículas en `<canvas>` y síntesis de audio con `Web Audio API`)

---

## 📄 Licencia

Proyecto desarrollado con fines educativos y académicos. Libre para uso, adaptación y mejora en entornos de enseñanza matemática.