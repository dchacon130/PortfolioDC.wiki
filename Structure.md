Project Structure
Portfolio-DC/
├── public/ # Archivos estáticos (imágenes, fuentes, etc.)
│ ├── images/ # Imágenes del proyecto (logo, screenshots, etc.)
│ ├── fonts/ # Fuentes personalizadas (si las usas)
│ └── favicon.ico # Icono de la pestaña del navegador
│
├── src/ # Código fuente del proyecto
│ ├── components/ # Componentes reutilizables (navbar, footer, etc.)
│ │ ├── Header.astro # Componente del encabezado
│ │ ├── Footer.astro # Componente del pie de página
│ │ └── ProjectCard.astro # Componente para tarjetas de proyectos
│ │
│ ├── layouts/ # Plantillas de diseño (estructuras de página)
│ │ └── BaseLayout.astro # Diseño base para todas las páginas
│ │
│ ├── pages/ # Páginas del sitio web
│ │ ├── index.astro # Página de inicio (Home)
│ │ ├── about.astro # Página "Sobre mí"
│ │ ├── projects.astro # Página de proyectos
│ │ └── contact.astro # Página de contacto
│ │
│ ├── styles/ # Estilos globales y específicos
│ │ ├── global.css # Estilos globales (si no usas Tailwind)
│ │ └── variables.css # Variables de CSS (colores, fuentes, etc.)
│ │
│ └── utils/ # Utilidades y funciones auxiliares
│ └── helpers.js # Funciones de JavaScript reutilizables
│
├── astro.config.mjs # Configuración de Astro
├── package.json # Dependencias y scripts del proyecto
├── README.md # Documentación del proyecto
└── tailwind.config.js # Configuración de Tailwind CSS (si lo usas)