# Porfolio Profesional — Pablo Imlauer

Porfolio web personal desarrollado con una estética **Brutalist Aerospace Tech**, enfocado en presentar proyectos reales de ingeniería de software, arquitectura de sistemas y experiencia técnica de punta a punta.

## Características Principales

- **Sistema de Diseño Dual (Light / Dark):** Variables CSS estructuradas para modo claro (*Anodized Titanium*) y modo oscuro (*Obsidian Aerospace*), con persistencia en `localStorage` y sincronización en vivo con la escena 3D.
- **Cubo de Rubik 3×3×3 Interactivo (Three.js):** Escena WebGL construida a medida con geometría biselada (`RoundedBoxGeometry`), rotación orbital, giro mecánico de capas por clic, modo autónomo, mezcla (`MEZCLAR`) y resolución algorítmica (`RESOLVER ⚡`).
- **Matriz de Stack Filtrable:** Visualización categorizada de lenguajes, frameworks, motores de bases de datos y herramientas (`Frontend`, `Backend & Ops`, `Datos`).
- **Casos de Estudio y Lightbox Interactivo:** Fichas técnicas de arquitectura con detección automática de capturas y demos en video en tiempo de compilación (`fs.existsSync` sobre `public/proyectos/`) y visor a pantalla completa con navegación por flechas (`←` / `→` y teclado).
- **Contacto Directo Resiliente:** Copiado instantáneo de email al portapapeles, accesos directos a redes profesionales y formulario híbrido compatible con Formspree/Web3Forms o cliente de correo nativo (`mailto:`).

## Stack Tecnológico

- **Framework:** [Astro 6](https://astro.build/)
- **Estilos:** [Tailwind CSS v4](https://tailwindcss.com/) + CSS Custom Properties
- **Gráficos 3D:** [Three.js](https://threejs.org/) + TypeScript
- **Tipografías:** `Space Grotesk`, `IBM Plex Sans`, `JetBrains Mono`

## Estructura del Proyecto

```text
porfolio-dev/
├── public/
│   ├── CV-Pablo-Imlauer.pdf        # CV técnico descargable (Desarrollo de Software)
│   └── proyectos/                  # Capturas y demos reales detectadas automáticamente en el build
│       ├── invitaciones-1.png
│       ├── invitaciones-2.png
│       ├── invitaciones-3.png
│       ├── invitaciones-4.png
│       ├── invitaciones-5.png
│       ├── invitaciones-6.png
│       ├── pos-despensa-1.png
│       ├── pos-despensa-2.png
│       ├── pos-despensa-3.png
│       ├── pos-despensa-4.png
│       ├── worksing-admin.mp4
│       └── worksing-tablet.mp4
├── src/
│   ├── components/
│   │   ├── header.astro            # Navegación indexada sticky y selector de tema LED
│   │   ├── Hero.astro              # Presentación principal asimétrica 7/5
│   │   ├── HeroVisual3D.astro      # Motor 3D del Cubo de Rubik 3x3x3 en Three.js
│   │   ├── About.astro             # Perfil técnico y matriz interactiva de tecnologías
│   │   ├── Projects.astro          # Casos de estudio, módulos secundarios y Lightbox
│   │   ├── Experience.astro        # Línea de tiempo cronológica de experiencia y formación
│   │   ├── Contact.astro           # Canales directos, formulario y pie de página
│   │   └── icons/                  # Iconografía SVG vectorial adaptable al tema
│   ├── layouts/
│   │   └── Layout.astro            # Shell HTML, metadatos SEO y rieles estructurales
│   ├── pages/
│   │   └── index.astro             # Punto de entrada principal (100% Español)
│   └── styles/
│       └── global.css              # Tokens de color, grillas técnicas y utilidades brutalistas
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Instalación y Desarrollo Local

Ejecutar los siguientes comandos desde el directorio `porfolio-dev`:

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo en http://localhost:4321
npm run dev

# Generar compilación estática de producción en ./dist
npm run build

# Previsualizar la compilación de producción localmente
npm run preview
```

## Guía de Mantenimiento

- **Agregar capturas o videos de proyectos:** Colocar las imágenes o archivos `.mp4` en `public/proyectos/` respetando los nombres configurados en `src/components/Projects.astro`. Al compilar o recargar el servidor, la pestaña multimedia se activa automáticamente como vista principal del proyecto.
- **Activar envío directo en el formulario de contacto:** Definir el endpoint de Formspree o Web3Forms en la constante `FORM_ACTION_ENDPOINT` dentro de `src/components/Contact.astro`. Si permanece vacío, el formulario opera automáticamente mediante `mailto:`.

## Autor

**Pablo Imlauer** — Desarrollador de Software Full Stack  
- LinkedIn: [linkedin.com/in/imlauerpablo](https://www.linkedin.com/in/imlauerpablo)  
- GitHub: [github.com/RionakAsume](https://github.com/RionakAsume)  
- Email: [imlauerpablo@gmail.com](mailto:imlauerpablo@gmail.com)
