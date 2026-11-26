# Geometría CPA: simulador de área y perímetro

Sitio estático de dos capas (motor pedagógico + interfaz) listo para Netlify. No requiere compilación, Node ni base de datos.

## Contenido

| Archivo | Función |
| --- | --- |
| `index.html` | Aplicación completa: capa 1 (motor pedagógico) y capa 2 (interfaz en canvas) |
| `assets/js/lucide.min.js` | Iconos Lucide 0.454.0, incluidos localmente para no depender de un CDN |
| `netlify.toml` | Configuración de publicación, cabeceras de seguridad y caché |
| `assets/licencias/lucide-LICENSE.txt` | Licencia ISC de Lucide |

## Publicar en Netlify (arrastrar y soltar)

1. Entra a https://app.netlify.com e inicia sesión.
2. Ve a **Sites** → **Add new site** → **Deploy manually**.
3. Arrastra la carpeta `geometria-cpa-netlify` completa (o el archivo `.zip`) a la zona de carga.
4. Netlify publica en segundos y asigna una dirección del tipo `https://nombre-aleatorio.netlify.app`.
5. Opcional: en **Site configuration** → **Change site name**, usa un nombre como `geometria-cpa-ug`.

## Publicar con la línea de comandos (opcional)

```bash
npm install -g netlify-cli
netlify login
cd geometria-cpa-netlify
netlify deploy --prod --dir .
```

## Notas

- El progreso (aciertos, estrellas, errores del panel docente) se guarda en el `localStorage` del navegador de cada estudiante.
- La fuente Nunito se carga de Google Fonts; sin conexión se usa la fuente del sistema y el simulador sigue funcionando.
- Para actualizar el sitio, vuelve a arrastrar la carpeta en **Deploys** del mismo sitio.

Autor: Dr. John Fernando Granados Romero.
