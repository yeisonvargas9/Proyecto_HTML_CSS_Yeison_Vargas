# Proyecto_HTML_CSS_Yeison_Vargas
#  Patitas Felices - Plataforma de Adopción de Mascotas

¡Bienvenido a **Patitas Felices**! Este es un proyecto web enfocado en conectar animales rescatados (perros y gatos) con hogares responsables. La plataforma ofrece una interfaz limpia, moderna, totalmente responsiva y optimizada utilizando únicamente tecnologías web nativas (**HTML5** y **CSS3**), sin depender de librerías externas de JavaScript para sus interacciones principales.

---

##  Características Principales

* **Diseño Totalmente Responsivo:** Adaptado dinámicamente para visualizarse de forma óptima en computadoras de escritorio, tablets y dispositivos móviles (enfoque Mobile-First y Adaptativo).
* **Carrusel de Imágenes Autónomo:** Slider en la página de inicio que rota imágenes de manera automática usando únicamente animaciones de CSS (`@keyframes`).
* **Catálogo con Sistema de Tarjetas (Grid):** Visualización ordenada de las mascotas disponibles, organizada a través de CSS Grid Layout que se reestructura según el tamaño de la pantalla.
* **Componentes de Estado (Badges):** Etiquetas visuales dinámicas de color verde (`Disponible`) y rojo (`Adoptado`) que modifican la apariencia y accesibilidad de las tarjetas de catálogo.
* **Formulario de Contacto Inteligente:** Validación en tiempo real integrada completamente en CSS. Detecta errores de campos obligatorios y formato sin necesidad de scripts pesados.
* **Galería Tridimensional de Labores:** Rejilla fluida para mostrar las actividades, jornadas y fotografías del refugio de manera interactiva.

---

##  Estructura del Proyecto

El proyecto se organiza en una sola hoja de estilos unificada y modularizada internamente para un mantenimiento eficiente:

```text
Proyecto_HTML_CSS_Yeison_Vargas
│
├── css/
│   └── estilos.css          # Archivo CSS único y optimizado (Secciones: Inicio, Catálogo, Contacto, Galería)
│
├── img/
│   ├── mascotas.jpg         # Imagen principal del Banner de bienvenida
│   └── ...                  # Fotografías de los animales y actividades del refugio
│___pages/
    ├── adopt us.html        # Catálogo de Adopción (Filtros estéticos y tarjetas de mascotas)
    ├── gallery.html         # Galería de Labores (Misión y Visión, Tarjetas de fotos de actividades)
    ├── about.html           # Página de Contacto (Información institucional y Formulario de validación)
│
│
├── index.html               # Página de Inicio (Banner, Carrusel)
│
└── README.md                # Documentación del proyecto (Este archivo)


Autor y Créditos
Desarrollado con dedicación para promover el bienestar animal y la adopción responsable de mascotas.

Desarrollador: Yeison Vargas

Contacto: yeisonvargas927@gmail.com
