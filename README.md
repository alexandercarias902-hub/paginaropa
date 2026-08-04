# Ropausada - GitHub Pages (sin Firebase)

Esta versión mantiene el diseño de la tienda y usa **GitHub como almacenamiento del catálogo**.

## Cómo funciona

- Los clientes solo leen `products.json` y ven los productos desde cualquier dispositivo.
- El administrador entra a **Admin**.
- El administrador conecta el repositorio de GitHub con un **Fine-grained Personal Access Token**.
- Al agregar, editar o eliminar un producto, la página usa la API de GitHub para actualizar automáticamente `products.json`.
- Si se selecciona una foto, la página también la sube automáticamente a `productos/`.
- No se usa Firebase, Firestore, localStorage para el catálogo ni el botón de descargar `products.js`.

## Primera configuración

1. Sube `index.html` y `products.json` al repositorio de GitHub Pages.
2. En GitHub crea un **Fine-grained personal access token**.
3. Dale acceso **solo al repositorio de la tienda**.
4. En Repository permissions, activa:
   - **Contents: Read and write**
5. No pegues el token dentro de `index.html` ni lo publiques en el repositorio.
6. Entra a la tienda, pulsa **Admin** y escribe la contraseña actual.
7. En **Conexión con GitHub**, revisa usuario, repositorio y rama y pega el token.
8. Pulsa **Conectar GitHub**.

El token se mantiene solamente en memoria durante esa sesión del navegador; no se guarda en el repositorio.

## Importante sobre seguridad

GitHub Pages es un sitio estático. Para permitir que una página web escriba en un repositorio, esta versión usa un token que tú introduces manualmente en el panel de administrador. Usa un token **Fine-grained**, limitado únicamente a este repositorio y únicamente a `Contents: Read and write`.

No compartas ese token ni lo pongas en el código.

## Catálogo

El archivo público `products.json` es la fuente de los productos. Los clientes no necesitan iniciar sesión.

Categorías disponibles:
- Ropa para Mujer
- Ropa para Niños
- Ropa para Hombre
- Electrónica
- Accesorios
- Hogar y Textiles
- Ofertas y Promociones

## Nota sobre la publicación

Después de guardar un producto, GitHub Pages puede tardar un poco en publicar el commit. No es necesario descargar ni reemplazar `products.js`.
