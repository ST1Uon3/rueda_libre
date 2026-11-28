# 🚲 Rueda Libre | Alquiler de Bicicletas en Medellín

Sitio web informativo y de reservas para **Rueda Libre**, un servicio de alquiler de bicicletas y recorridos guiados enfocado en la movilidad sostenible en Medellín, Colombia.

🌐 **Despliegue en vivo:** [https://st1uon3.github.io/rueda_libre/](https://st1uon3.github.io/rueda_libre/)

---

## 📑 Tabla de Contenidos

- [Descripción del Proyecto](#-descripción-del-proyecto)
- [Estructura de Archivos](#-estructura-de-archivos)
- [Identidad Visual y Tecnologías](#-identidad-visual-y-tecnologías)
- [Cómo Ejecutar el Proyecto](#-cómo-ejecutar-el-proyecto)
- [Bitácora de Desarrollo](#-bitácora-de-desarrollo)
  - [Semana 1: Fundamentos, Semántica y CSS](#semana-1-fundamentos-semántica-y-css)
  - [Semana 2: Diseño Responsivo y Bootstrap](#semana-2-diseño-responsivo-y-bootstrap)
  - [Sprints de Integración: Rueda Nocturna](#sprints-de-integración-rueda-nocturna)
- [Contacto](#-contacto)

---

## 📋 Descripción del Proyecto

El proyecto consiste en una plataforma web multipágina con diseño responsivo que permite a turistas y locales explorar el catálogo de bicicletas, consultar tarifas y recorridos guiados, acceder a la experiencia **Rueda Nocturna** y diligenciar una solicitud de reserva en línea.

### ✨ Características Principales

* **Página Principal (`index.html`):**
  * Carrusel interactivo de promociones mensuales (Martes 2x1, descuentos en E-bikes, recorrido gratis de cumpleaños y acceso a *Rueda Nocturna*).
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
* **Rueda Nocturna (`nocturna/index.html`):**
  * Landing page dedicada a recorridos nocturnos con modo oscuro, navegación cruzada y sección comparativa de planes (Individual, Pareja y Grupos).

---

## 🗂️ Estructura de Archivos

```text
rueda-libre/
├── index.html                 # Página de inicio
├── css/
│   └── estilos.css            # Hoja de estilos global y variables de diseño
├── img/                       # Imágenes de bicicletas, rutas, logo e íconos
├── paginas/
│   ├── tarifas.html           # Tabla de tarifas y recorridos guiados
│   └── reservas.html          # Horarios y formulario de reserva
└── nocturna/
    ├── index.html             # Landing page Rueda Nocturna
    ├── package.json           # Configuración de dependencias (Tailwind CSS)
    └── src/
        └── output.min.css     # Hoja de estilos compilada para Rueda Nocturna
```

---

## 🎨 Identidad Visual y Tecnologías

* **HTML5:** Estructura semántica para encabezados, secciones, artículos, tablas y formularios.
* **CSS3:** Uso de variables globales (`:root`), Flexbox, CSS Grid y media queries para adaptar el diseño a dispositivos móviles y escritorio.
* **Tailwind CSS & Bootstrap:** Utilidades de maquetación y componentes responsivos.
* **JavaScript:** Control de navegación en los carruseles de promociones y galería de rutas.

### Paleta de Colores

| Variable | Código Hex | Uso principal |
| :--- | :--- | :--- |
| `--Verde-Ruta` | `#1E7A4F` | Botones principales, bordes y enlaces activos |
| `--Naranja-Pedal` | `#F39A2B` | Botones secundarios, etiquetas y destacados |
| `--Azul-Noche` | `#14213D` | Encabezado, pie de página y títulos |
| `--Crema` | `#FAF6EF` | Fondo general del sitio |
| `--Gris-Asfalto` | `#5B6470` | Textos descriptivos y párrafos |

---

## 🚀 Cómo Ejecutar el Proyecto

1. Clona o descarga este repositorio en tu computadora.
2. Abre la carpeta del proyecto en tu editor de código (por ejemplo, Visual Studio Code).
3. Abre el archivo `index.html` directamente en tu navegador web favorito o ejecútalo con la extensión **Live Server**.

---

## 📓 Bitácora de Desarrollo

Registro cronológico de aprendizajes, decisiones técnicas y resolución de incidencias durante la construcción del sitio.

### Semana 1: Fundamentos, Semántica y CSS

#### Día 1 — Redes, HTTP y Rutas Relativas
* **1.4 Inspección de red y URL:**
  * **URL:** `http://127.0.0.1:5500/index.html` | **Host:** `127.0.0.1:5500` | **Puerto:** `5500` (o `80` por defecto en HTTP)
  * **Ruta:** `/index.html` | **Método:** `GET` | **Código de estado:** `304`
* **1.5 Código de estado 404:** Indica que el navegador logró comunicarse con el servidor, pero no encontró la página o el recurso solicitado.
* **1.6 Roles de las tecnologías web:**
  * **HTML:** Estructura del contenido.
  * **CSS:** Presentación y decoración visual.
  * **JavaScript:** Funcionalidad e interactividad del sitio web.
* **4.7 Navegación con rutas relativas:**
  * Desde `index.html` hacia subpáginas: `paginas/reservas.html` o `paginas/tarifas.html`.
  * Desde `paginas/` hacia la raíz: `../index.html`.

#### Día 2 — Semántica, Formularios y Correcciones
* **2.1 Estructura semántica de las páginas:**
  * **Inicio (`index.html`):** `header` (Rueda Libre), `nav` (menú raíz), `main` (`section` de bienvenida y `article` de rutas populares), `footer` (contacto y copyright).
  * **Tarifas (`paginas/tarifas.html`):** `header`, `nav` (rutas relativas `../`), `main` (`section` de precios y `article` por destino), `footer`.
  * **Reservas (`paginas/reservas.html`):** `header`, `nav` (rutas relativas `../`), `main` (`section` de formulario y `article` con pasos), `footer`.
* **2.6 Estructura del formulario de reservas:**
  * *"Tus datos"*: Campos de texto para nombres y apellidos.
  * *"Tu alquiler"*: Listas desplegables para selección de bicicleta y ruta.
  * *"Confirmación"*: Casilla de verificación (`checkbox`).
* **2.8.2 Errores detectados y corregidos:**
  * Se unificó a una única etiqueta `<h1>` por página.
  * Se corrigió el enlace roto hacia Reservas dentro de `paginas/tarifas.html` (de `paginas/tarifas.html` a `reservas.html`).
  * Se cambió el atributo de idioma del documento de `lang="en"` a `lang="es"`.
* **2.8.4 Paleta de colores definida:** Verde Ruta, Naranja Pedal, Azul Noche, Crema y Gris Asfalto.
* **2.8.7 Enlace de despliegue:** [GitHub Pages](https://st1uon3.github.io/rueda_libre/).

#### Día 3 — Modelo de Caja y Reflexión
* **3.9.7 Herencia en CSS:** Los párrafos heredaron la tipografía del contenedor padre, pero no las propiedades estructurales como bordes o espaciados.
* **3.10.2 Aplicación de clases:** Clases aplicadas correctamente sin conflictos de especificidad.
* **3.11.7 Modelo de caja (Box Model):** El ancho total calculado y definitivo del elemento evaluado fue de `708 px`.
* **3.12.7 Reflexión de la Semana 1:**
  > *"El primer día construí las bases de esta página: títulos, subtítulos y descripciones. El segundo día entré al mundo de los formularios y sus validaciones. Por último, conocí CSS y sus funciones de decoración; es una excelente herramienta, difícil de recordar al principio, pero vale la pena el esfuerzo. Como mejora personal, trabajaría la gestión bajo presión y la flexibilidad ante herramientas nuevas."*

---

### Semana 2: Diseño Responsivo y Bootstrap

#### Día 1 — Breakpoints, Grid y Flexbox
* **1.1.5 Comportamiento responsivo inicial:** Al reducir la pantalla, el encabezado y el menú se apilan verticalmente, mientras que el pie de página inicialmente generaba desbordamiento horizontal.
* **1.2.6 Pruebas en diferentes resoluciones:**
  * `1280 px`: Se visualizan 3 columnas completas.
  * `900 px`: Se visualiza 1 columna completa y 1/4 de la siguiente.
  * `500 px`: Comportamiento similar a `900 px`, ajustado a pantalla estrecha.
* **1.3.5 Elección entre CSS Grid y Flexbox:**
  * **CSS Grid:** Usado en *Portada* y *Galería* por requerir una organización macro y bidimensional.
  * **Flexbox:** Usado en *Reservas*, *Fila del formulario*, *Encabezado* y *Pie de página* por tratarse de alineaciones unidimensionales (una fila o una columna).
* **1.4.6 Problemas resueltos en maquetación:**
  1. Reglas CSS sin efecto por omitir el atributo `class` en la etiqueta HTML.
  2. Elementos alineados en fila en lugar de apilarse por usar `display: flex` en vez de `display: block`.

#### Día 2 — Comparativa con Bootstrap
* **2.5.5 CSS puro vs. Bootstrap:** En la sección de flota, CSS puro requirió 9 líneas de código externo, mientras que Bootstrap trasladó la estilización directamente a clases utilitarias en el HTML.
* **2.6.6 Utilidades y clases de Bootstrap utilizadas:**
  * `text-left`: Alinea el texto a la izquierda.
  * `text-muted`: Aplica un tono gris tenue al texto.
  * `d-flex`: Convierte el contenedor en Flexbox.
  * `justify-content-*`: Distribuye elementos en el eje principal (`-start`, `-center`, `-between`).
  * `bi bi-arrow-right`: Ícono de flecha derecha de Bootstrap Icons para llamados a la acción.

---


### Semana 3: sprints de Integración - Rueda Nocturna

**Alcance:** Integración de la landing page *Rueda Nocturna* (`nocturna/`) dentro del repositorio principal de *Rueda Libre* y despliegue en GitHub Pages.

#### Sprint 1: Integración y Navegación Cruzada (36 min / 40 min máx.)
* **Unificación visual (~12 min):** Alineación de colores (`#14213D`, `#1E7A4F`, `#F39A2B`, `#FAF6EF`, `#5B6470`, `#FACC15`), tipografías (`Montserrat` y `Open Sans`) y compilación de `nocturna/src/output.min.css`.
* **Navegación bidireccional (~16 min):**
  * `index.html` $\rightarrow$ `nocturna/index.html` (navbar y diapositiva `4/4` del carrusel).
  * `paginas/tarifas.html` y `paginas/reservas.html` $\rightarrow$ `../nocturna/index.html`.
  * `nocturna/index.html` $\rightarrow$ `../index.html` (logo y navbar) y `../paginas/reservas.html` (botón *"Reserva tu bici"*).
  * Contacto unificado (`turuedalibre@gmail.com`) en el pie de página de ambos proyectos.
* **Pruebas y rutas (~8 min):** Recompilación de estilos tras mover los archivos a la subcarpeta `nocturna/`.

#### Sprint 2: Limpieza de Repositorio y Resolución de Submódulo Git (90 min)
* **Unificación de identidad visual y estilos (25 min):** Coherencia tipográfica y cromática entre ambas vistas.
* **Configuración de navegación cruzada (20 min):** Verificación de enlaces relativos entre raíz, `paginas/` y `nocturna/`.
* **Compilación de Tailwind CSS (15 min):** Generación y carga de `nocturna/src/output.min.css` para producción.
* **Gestión de `.gitignore` y submódulo Git (30 min):**
  * Exclusión de `nocturna/node_modules/` en el `.gitignore` raíz.
  * Resolución del error en GitHub Actions (`exit code 128: No url found for submodule path 'nocturna' in .gitmodules`) respaldando los archivos, eliminando la referencia de submódulo roto y reincorporando `nocturna/` como directorio estándar.

#### Sprint 3: Sección "Planes Rueda Nocturna" (42 min / 45 min máx.)
* **Estructura Grid y altura uniforme (12 min):** Implementación de `#planes` con `grid grid-cols-1 items-stretch gap-6 lg:grid-cols-3 lg:gap-8` y tarjetas `<article>` con `flex h-full flex-col justify-between`.
* **Beneficios y destaque del plan Pareja (13 min):**
  * Listas estructuradas con `flex flex-col gap-3`.
  * Planes configurados: **Individual** (`$55.000` / persona), **Pareja** (`$99.000` / dos personas — destacado con etiqueta *"Más elegido"*, `border-2 border-amber-400` y `bg-slate-800/95`) y **Grupo 4 a 8** (`$45.000` / persona).
* **Box model, modo oscuro y contraste (10 min):** Estandarización de rellenos (`p-6` / `24px`), bordes y contraste accesible sobre fondos oscuros (`bg-slate-950`, `bg-slate-900`, `text-amber-400`, `text-slate-100`).
* **Verificación en DevTools (7 min):** Preparación e inspección en la pestaña *Computed* para confirmar igualdad de ancho y padding en vistas móvil y escritorio.

### Escritorio (PC)

![Inicio, promociones y flota en escritorio](img/captura1.png)

![Galería de rutas y servicios en escritorio](img/captura3.png)

### Celular (Mobile) y Modo Oscuro

![Menú y promoción Martes 2x1 en celular y modo oscuro](img/captura2.png)

![Formulario de reserva en vista celular](img/captura4.png)

---


## 📞 Contacto

* **Correo electrónico:** turuedalibre@gmail.com
* **Ubicación:** Medellín, Antioquia, Colombia

---
**Autor:** David Stiven Alvarez Mesa  
© 2026 Rueda Libre. Todos los derechos reservados.