# Scratchpad - Médico Online Landing Page

## ✅ Completado (2026-03-06)

### Proyecto Astro creado
- Inicializado proyecto Astro con template minimal
- Configurado `astro.config.mjs` para GitHub Pages:
  - `output: 'static'` para generación estática
  - `outDir: 'docs'` para servir desde /docs
  - `site` y `base` configurados para mbarriosRojas/perro-gatww

### Componentes desarrollados
1. **Layout.astro** - Layout principal con CSS global y variables
2. **Hero.astro** - Sección hero con nav, CTA y estadísticas
3. **Features.astro** - Grid de características (6 features)
4. **Services.astro** - Planes de servicio (3 planes con pricing)
5. **CTA.astro** - Call-to-action con formulario de contacto
6. **Footer.astro** - Footer completo con links y redes sociales

### Características técnicas
- HTML5 semántico (header, nav, main, section, footer)
- CSS con variables custom properties
- Grid y Flexbox para layouts responsive
- Mobile-first responsive design
- Componentes Astro reutilizables
- SEO optimizado

### Estructura
```
src/
├── layouts/Layout.astro (variables CSS globales, estilos base)
├── components/ (Hero, Features, Services, CTA, Footer)
└── pages/index.astro (página principal que importa todos los componentes)
```

### Próximos pasos
- Build del proyecto
- Commit y push a repositorio
- Configurar GitHub Pages en el repositorio
