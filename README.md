# 🚲 Rueda Libre | Alquiler de Bicicletas en Medellín

Sitio web informativo y de reservas para **Rueda Libre**, un servicio de alquiler de bicicletas y recorridos guiados enfocado en la movilidad sostenible en Medellín, Colombia.

---

## 📋 Descripción del Proyecto

El proyecto consiste en una plataforma web multipágina con diseño responsivo que permite a turistas y locales explorar el catálogo de bicicletas, consultar tarifas y recorridos guiados, y diligenciar una solicitud de reserva en línea.

### ✨ Características Principales

* **Página Principal (`index.html`):**
  * Carrusel interactivo de promociones mensuales (Martes 2x1, descuentos en E-bikes y recorrido gratis de cumpleaños).
  * Catálogo visual de la flota (Urbana Clásica, Urbana Plegable, Montaña Trail, Gravel Aventura, Eléctrica Urbana, Infantil y Tándem).
  * Galería horizontal de rutas destacadas por Medellín (*Parques*, *Sabores de Barrio* y *Palmas*).
  * Descripción de servicios, pasos para alquilar y botón flotante de contacto directo por WhatsApp.
* **Tarifas y Recorridos (`paginas/tarifas.html`):**
  * Tablas comparativas de precios por hora, medio día (4 h) y día completo (en COP).
  * Detalle de recorridos guiados (distancia, duración, nivel de dificultad y tarifa por persona).
  * Recomendaciones prácticas para los ciclistas.
* **Reservas y Horarios (`paginas/reservas.html`):**
  * Horarios de atención entre semana, fines de semana y festivos.
  * Formulario de reserva con selección de ruta, fecha, cantidad y tipo de bicicleta.

---

## 🗂️ Estructura de Archivos

```text
rueda-libre/
├── index.html                 # Página de inicio
├── css/
│   └── estilos.css            # Hoja de estilos global y variables de diseño
├── img/                       # Imágenes de bicicletas, rutas, logo e íconos
└── paginas/
    ├── tarifas.html           # Tabla de tarifas y recorridos guiados
    └── reservas.html          # Horarios y formulario de reserva
```

---

## 🎨 Identidad Visual y Tecnologías

* **HTML5:** Estructura semántica para encabezados, secciones, tablas y formularios.
* **CSS3:** Uso de variables globales (`:root`), Flexbox, CSS Grid y media queries para adaptar el diseño a dispositivos móviles y escritorio.
* **JavaScript:** Control de navegación en los carruseles de promociones y galería de rutas.

### Paleta de Colores

| Variable | Color | Uso principal |
| :--- | :--- | :--- |
| `--Verde-Ruta` | `#1E7A4F` | Botones principales, bordes y enlaces activos |
| `--Naranja-Pedal` | `#F39A2B` | Botones secundarios, etiquetas y destacados |
| `--Azul-Noche` | `#14213D` | Encabezado, pie de página y títulos |
| `--Crema` | `#FAF6EF` | Fondo general del sitio |
| `--Gris-Asfalto` | `#5B6470` | Textos descriptivos y párrafos |

---

## 🚀 Cómo ejecutar el proyecto

1. Clona o descarga este repositorio en tu computadora.
2. Abre la carpeta del proyecto en tu editor de código (por ejemplo, Visual Studio Code).
3. Abre el archivo `index.html` directamente en tu navegador web favorito o ejecútalo con la extensión **Live Server**.

---

## 📞 Contacto

* **Correo electrónico:** turuedalibre@gmail.com
* **Ubicación:** Medellín, Antioquia, Colombia

---
© 2026 Rueda Libre. Todos los derechos reservados.
