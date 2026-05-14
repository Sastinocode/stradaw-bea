# El regalo secreto de Bea · Versión Pro

Versión más cuidada y visual del minijuego de regalo.

## Mejoras incluidas

- Pantalla inicial tipo portada.
- Intro narrativa en varias pantallas.
- HUD más trabajado.
- Caja de diálogo con efecto máquina de escribir.
- Panel de misiones mejorado.
- Modales para carta, caja, billetes y regalo final.
- Estética cozy/pixel más cuidada.
- Botón para abrir música de Monolink.
- Diseño responsive para móvil.

## Instalación

```bash
npm install
npm run dev
```

## Build para publicar

```bash
npm run build
```

La carpeta final para subir a Netlify es `dist`.

## Personalización rápida

Edita `src/App.jsx` y cambia el objeto `CONFIG` para modificar:

- nombres
- fechas
- destino
- artista
- URL de música

## Publicación

### Netlify
1. `npm install`
2. `npm run build`
3. Sube la carpeta `dist` a https://app.netlify.com/drop

### Vercel
1. Sube el proyecto a GitHub.
2. Importa el repo en Vercel.
3. Build command: `npm run build`
4. Output directory: `dist`


## Cambios de sorpresa ocultos

- La fecha de contraseña ya no aparece visible en el mapa ni como placeholder.
- Los pasajes aparecen como interrogación hasta que se pulsan.
- El concierto final aparece oculto como interrogación hasta completar la última prueba.
