# LaIA • Vendedor Estrella (Encuesta + Dashboard)

**Páginas**
- `/` Landing con enlaces
- `/encuesta` Encuesta
- `/dashboard` Dashboard

## Desarrollo local
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Despliegue recomendado
- Netlify: conecta repositorio o usa Deploy to Netlify. Este proyecto incluye `netlify.toml` y soporte SPA.
- Vercel: framework Vite detectado automáticamente. Activa **"Output Directory: dist"** si te lo pide.
- GitHub Pages: `npm run build` y publica la carpeta `dist` con GitHub Actions.
