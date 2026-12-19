# Catálogo Dotwall

Repositorio remoto de fondos de pantalla para la app **Dotwall** (*Monochrome dot-matrix wallpapers*).

## Cómo agregar un nuevo wallpaper

1. **Copia la imagen a la carpeta `wallpapers/`**
   - Si todavía no existe la carpeta `wallpapers/`, créala en la raíz de este catálogo.
   - Guarda la imagen en formato `.jpg` o `.png` (por ejemplo, `wallpapers/dot_09.jpg`), preferiblemente en resolución AMOLED vertical (como `1440x3200`).

2. **Agrega una entrada en `wallpapers.json`**
   - Abre `wallpapers.json` y añade un nuevo objeto dentro del arreglo JSON manteniendo exactamente los mismos campos:

   ```json
   {
     "name": "Nombre del Wallpaper",
     "author": "Dotwall",
     "url": "https://raw.githubusercontent.com/TU_USUARIO_GITHUB/dotwall-catalogo/main/wallpapers/dot_09.jpg",
     "dimensions": "1440x3200",
     "copyright": "Free for personal use",
     "collections": "Minimal"
   }
   ```

   - Asegúrate de que `TU_USUARIO_GITHUB` coincida con tu usuario real de GitHub (el mismo configurado en `frames_setup.xml` de la app).
   - Categorías actuales: `"Minimal"`, `"Geometría"`, `"Retro Tech"` (puedes separar varias categorías por coma si lo necesitas).
   - Verifica que el JSON sea válido (sin comas sobrantes después del último elemento).

3. **Haz commit y push a GitHub**
   ```bash
   git add wallpapers/dot_09.jpg wallpapers.json
   git commit -m "Agrega wallpaper dot_09"
   git push origin main
   ```

Una vez subido a la rama `main`, la app descargará el catálogo actualizado desde `raw.githubusercontent.com`.


## Actualización (flujo recomendado)
Los fondos HD están en `wallpapers_hd/` y se crean con `python generador/generar_fondos.py --variants N`.
Después ejecuta `python generador/actualizar_catalogo.py --usuario TU_USUARIO_GITHUB` para regenerar `wallpapers.json` automáticamente y sube los cambios a GitHub.
