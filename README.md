# AHG GROUP S.A.S. — sitio web

Sitio estático hecho con [Astro](https://astro.build) y desplegado en Vercel.

- Textos y datos de contacto: `src/data/site.ts`
- Página principal: `src/pages/index.astro`

```bash
npm install
npm run dev     # http://localhost:4321
npm run build   # genera dist/
```

Cada push a `main` se despliega solo en Vercel.
