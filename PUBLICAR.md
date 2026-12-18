# Publicar Black Heart Festival

[Repositorio](https://github.com/RocioSDelgado/black-heart-festival-2015) · [Configuración de Pages](https://github.com/RocioSDelgado/black-heart-festival-2015/settings/pages)

1. Clona el repositorio con GitHub Desktop usando `https://github.com/RocioSDelgado/black-heart-festival-2015.git`.
2. Descomprime el ZIP en otra carpeta. Copia su contenido a la raíz del repositorio clonado, conservando la carpeta oculta `.git`. Revisa cualquier archivo que ya exista antes de reemplazarlo.
3. Revisa los cambios en GitHub Desktop. Confirma los archivos con **Commit** y súbelos con **Push origin** o **Publish branch**, según aparezca.
4. En **Settings → Pages**, selecciona **Deploy from a branch**, la rama donde subiste el proyecto y **/docs**. Guarda con **Save**.
5. Comprueba [la web](https://rociosdelgado.github.io/black-heart-festival-2015/) cuando termine el despliegue. Si GitHub muestra otra dirección, actualiza el enlace del README.

### Alternativa con Git

Desde la carpeta donde quieras clonar el proyecto, ejecuta los dos primeros comandos. Copia después el contenido del ZIP dentro de la carpeta clonada y revisa los cambios antes de confirmar.

```bash
git clone https://github.com/RocioSDelgado/black-heart-festival-2015.git
cd black-heart-festival-2015
git add README.md PUBLICAR.md docs originales .gitignore
git status
git commit -m "Black Heart Festival (2015) y adaptación web"
git push -u origin HEAD
```

## Archivos

| Ruta | Contenido |
| --- | --- |
| `docs/index.html` | Página de inicio y escenas en SVG |
| `docs/estilos.css` y `docs/navegacion.js` | Presentación y navegación |
| `docs/assets/` | Imágenes, vídeo MP4 y carátula |
| `originales/Black-Heart-2015.fla` | Archivo editable de Flash CS6 |
| `originales/Black-Heart-Festival.pptx` | Presentación del proyecto |

GitHub Pages sirve la carpeta `docs`. En un repositorio público, cualquiera podrá descargar los originales si los incluyes. Revisa los permisos de difusión de las fotografías, la música, el vídeo y las marcas antes de publicar.
