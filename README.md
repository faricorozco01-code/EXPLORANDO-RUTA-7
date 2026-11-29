# Explorando la Ruta 7

Página web educativa creada por Juan y su familia. Es una sola página (`index.html`), sin registro, sin datos personales y sin publicidad.

## Cómo publicarla gratis en GitHub Pages (paso a paso)

1. Crea una cuenta gratis en https://github.com (si ya tienes, entra).
2. Toca **New repository** (nuevo repositorio). Nombre sugerido: `explorando-ruta-7`. Márcalo como **Public** y crea el repositorio.
3. Toca **uploading an existing file** (o **Add file > Upload files**) y sube `index.html` y la carpeta `fotos` con tus fotos. Toca **Commit changes**.
4. Ve a **Settings > Pages**. En **Source** elige **Deploy from a branch**, en **Branch** elige `main` y carpeta `/ (root)`, y toca **Save**.
5. Espera 1 a 3 minutos. GitHub te mostrará la dirección pública, parecida a `https://TU-USUARIO.github.io/explorando-ruta-7/`.
6. Abre esa dirección desde tu celular para comprobar que carga el mapa.
7. Envíame esa dirección real y creo el código QR (PNG) y la hoja PDF con varios QR, comprobando que el QR contiene exactamente esa URL.

## Fotos

- Sube tus fotos a la carpeta `fotos/` con estos nombres: `rio-chamiza.jpg`, `humedal-coihuin.jpg`, `piedra-azul.jpg`.
- Mientras no existan, la página muestra un recuadro que indica dónde agregar la foto.
- Lo ideal son fotos propias de la familia. Si usas fotos de otra persona o institución, cambia el texto `credito` con la fuente y confirma que su licencia permite usarlas.

## Cómo actualizar el contenido

- Abre `index.html` en GitHub y toca el lápiz (**Edit**).
- Para cambiar textos de los lugares, busca `var lugares=[` y edita `desc`, `dato` y `reto`.
- Para corregir una ubicación, cambia `lat` y `lng` (puedes copiar las coordenadas haciendo clic derecho sobre el punto en OpenStreetMap).
- Para cambiar las preguntas del reto, busca `var preguntas=[`.
- Toca **Commit changes**. La página se actualiza sola en unos minutos.

## Fuentes de la información

- Humedal marino de Coihuín: sitio WHSRN (whsrn.org), Cursach y Delgado (2021) sobre el humedal de Chamiza.
- Conchal Piedra Azul (sitio 10PM014): Gaete et al. (2001), publicaciones del Boletín de la Sociedad Chilena de Arqueología.
- Carretera Austral: Ministerio de Obras Públicas y medios chilenos (longitud, inicio de obras en 1976 y término en 2000).

## Actualizar la página que ya tienes (misma dirección, mismo QR)

1. Entra a tu repositorio en GitHub y toca **Add file > Upload files**.
2. Arrastra `index.html` y `galeria.json`. Si ya existen, GitHub los reemplaza.
3. Toca **Commit changes** y espera 1 a 3 minutos. La dirección y el código QR siguen siendo los mismos.

## Fotos de visitantes, con aprobación tuya

1. Entra a forms.google.com con tu cuenta de Google y crea un formulario en blanco.
2. Agrega una pregunta de tipo **Subir archivo** (solo imágenes, máximo 1 archivo). Agrega también: nombre o apodo (opcional), lugar donde tomó la foto, y una casilla obligatoria: "La foto es mía y no aparecen niños que no son de mi familia. Autorizo su publicación".
3. Toca **Enviar**, el ícono de enlace, y copia el enlace.
4. En `index.html` busca `var FORM_URL=''` y pega el enlace entre las comillas. Guarda el cambio en GitHub.
5. Las fotos llegan a tu Google Drive. Revísalas antes de publicar.

### Cómo publicar una foto aprobada
1. Descarga la foto y quítale los datos de ubicación (en Windows: clic derecho > Propiedades > Detalles > "Quitar propiedades e información personal").
2. En el repositorio, crea la carpeta `galeria` (Add file > Create new file, escribe `galeria/LEEME.txt`) y sube la foto ahí.
3. Edita `galeria.json` y agrega una línea por foto, por ejemplo:
   `[{"archivo":"foto1.jpg","titulo":"Atardecer en la Ruta 7","autor":"Ana"}]`
