# Médico Online - Landing Page

Landing page estática de alta conversión para **Médico Online**, una plataforma integral de telemedicina y bienestar humano.

## 🚀 Tecnologías

- **Astro** - Framework moderno para sitios web estáticos
- **HTML5 Semántico** - Estructura accesible y SEO-friendly
- **CSS3** - Variables CSS, Grid, Flexbox, diseño responsive

## 📋 Requisitos Previos

- Node.js 18+ o 20+
- npm o yarn

## 🛠️ Instalación

```bash
# Instalar dependencias
npm install
```

## 💻 Desarrollo

```bash
# Iniciar servidor de desarrollo
npm run dev
```

El sitio estará disponible en `http://localhost:4321`

## 🏗️ Build

```bash
# Generar versión de producción
npm run build
```

Los archivos estáticos se generarán en la carpeta `docs/` (configurado para GitHub Pages).

## 👀 Preview

```bash
# Previsualizar el build de producción
npm run preview
```

## 📁 Estructura del Proyecto

```
/
├── public/           # Archivos estáticos
├── src/
│   ├── components/   # Componentes Astro reutilizables
│   │   ├── Hero.astro
│   │   ├── Features.astro
│   │   ├── Services.astro
│   │   ├── CTA.astro
│   │   └── Footer.astro
│   ├── layouts/      # Layouts de página
│   │   └── Layout.astro
│   └── pages/        # Páginas del sitio
│       └── index.astro
├── astro.config.mjs  # Configuración de Astro
└── package.json
```

## 🎨 Características

- ✅ Diseño responsive (mobile-first)
- ✅ Componentes reutilizables
- ✅ CSS con variables personalizadas
- ✅ Grid y Flexbox para layouts modernos
- ✅ HTML5 semántico (header, nav, main, section, footer)
- ✅ Optimizado para GitHub Pages
- ✅ SEO-friendly

## 🌐 Despliegue en GitHub Pages

El proyecto está configurado para desplegarse automáticamente en GitHub Pages:

1. El build genera archivos en `/docs`
2. Configurar GitHub Pages para servir desde `/docs` en la rama main
3. El sitio estará disponible en: `https://mbarriosRojas.github.io/perro-gatww/`

## 📝 Configuración

La configuración de Astro en `astro.config.mjs`:

```javascript
export default defineConfig({
  output: 'static',           // Generación estática
  outDir: 'docs',            // Output en /docs para GitHub Pages
  site: 'https://mbarriosRojas.github.io',
  base: '/perro-gatww'       // Base path del repositorio
});
```

## 🤝 Contribuir

Este es un proyecto de landing page estática. Para realizar cambios:

1. Edita los componentes en `src/components/`
2. Modifica los estilos en cada archivo `.astro`
3. Ejecuta `npm run build` para generar la versión de producción
4. Haz commit y push de los cambios

## 📄 Licencia

Este proyecto es privado y de uso exclusivo para Médico Online.
