# CECyTO Vial — versión con contenido documentado

## Archivos principales
- `public/index.html`: interfaz, portada, autenticación y módulos.
- `public/app.js`: navegación, autenticación, consultas y operaciones de Supabase.
- `public/styles.css`: diseño visual y tarjetas ilustradas.
- `public/reglamento-data.js`: 140 fichas diferenciadas, con fundamento, explicación y ejemplo.
- `public/catalogos.js`: 25 fichas de infracciones/conductas de riesgo y 24 fichas de seguridad vial.
- `public/imagenes/`: carpetas donde se agregan las fotografías JPG.
- `database/supabase.sql`: esquema existente de base de datos.

## Qué cambió en esta actualización
1. Se rehizo el contenido de las 140 fichas de Reglamento: ya no se repite el mismo texto genérico. Cada ficha tiene explicación propia, referencia documental y aplicación cotidiana.
2. Se corrigió la fecha que aparecía erróneamente en la banda de fuentes. El PDF de Reglamento compartido indica última reforma del 3 de febrero de 2023; no se afirma que sea una versión actualizada a noviembre de 2025.
3. Se añadió el enlace al texto de la Ley estatal publicado el 21 de mayo de 2024.
4. Se explica la diferencia entre fundamento legal, interpretación didáctica y recomendación preventiva.
5. Las 25 fichas de infracciones incluyen referencias cuando hay un fundamento claro; cuando no se puede afirmar una infracción concreta, se marca como factor de riesgo/orientación y se indica que debe verificarse.
6. Las 24 fichas de seguridad vial tienen contexto y recomendaciones específicas.
7. Se mantienen los espacios para 189 imágenes JPG.
8. Se conserva la conexión existente con Supabase; no se cambió el esquema de tablas en esta actualización.

## Fuentes y precisión jurídica
Lee `FUENTES_Y_CRITERIOS.md`. Las fichas del Reglamento se basan en el PDF aportado, que indica última reforma de 3 de febrero de 2023. Antes de utilizar una ficha para sostener una multa, un trámite o una obligación actual, consulta el texto jurídico vigente y la autoridad competente. No se inventan montos de sanciones.

## Instalación
1. Haz una copia de seguridad de tu proyecto y de los datos de Supabase.
2. Descomprime el ZIP.
3. Comprueba en `public/app.js` que `SUPABASE_URL` y `SUPABASE_ANON_KEY` correspondan a tu proyecto.
4. Abre `public/index.html` con Live Server.
5. No vuelvas a ejecutar el SQL por esta actualización de contenido e interfaz. No se necesita para mostrar los catálogos.

## Imágenes
Consulta `INSTRUCCIONES_IMAGENES.txt` para los 189 nombres exactos y sus carpetas.


## Ampliación del Reglamento vial
Las 140 fichas de Reglamento ahora incluyen:
- explicación ampliada en lenguaje sencillo;
- indicaciones para aplicarla paso a paso;
- ejemplo cotidiano;
- error frecuente que conviene evitar;
- texto relacionado extraído del PDF del Reglamento cuando el artículo pudo identificarse;
- nota de vigencia que recuerda que el PDF indica última reforma de 3 de febrero de 2023.

En la página, cada tarjeta tiene un apartado desplegable: **“Leer explicación completa, ejemplo y fundamento”**. El usuario puede abrirlo para estudiar con más detalle sin saturar la vista inicial.
