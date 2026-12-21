# Mejoras Reina — guía para ponerla en GitHub Pages con datos compartidos

> ✅ **Conexión ya lista:** la página quedó apuntando a `https://mejoras-reina-default-rtdb.firebaseio.com/`. Solo falta subir los archivos a GitHub (Paso 4). Los pasos 1–3 quedan documentados por si algún día se reinicia la base.

Página de lista de niños y niñas para eventos familiares. Funciona abierta en cualquier teléfono o computadora; los datos se guardan en una base de datos gratuita de Firebase (Google) y se ven igual para Eykel y Daniel, aunque usen dispositivos diferentes.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la página (diseño, formulario, lista, botones y conexión a la base de datos). Es el único archivo de programa. |
| `database.rules.json` | Reglas de acceso recomendadas para la base de datos. |
| `.nojekyll` | Archivo vacío que ayuda a GitHub Pages a publicar el sitio tal cual. |

## Antes de empezar

- Una cuenta de Google gratis (para Firebase).
- Un repositorio en GitHub (puede ser **privado**; recomendado mientras se copian los códigos).
- Conexión a internet en ambos teléfonos al usar la página.

## Paso 1 — Crear la base de datos Firebase (gratis)

1. Entra a <https://console.firebase.google.com/> e inicia sesión con tu cuenta de Google.
2. **Agregar proyecto** (o Crear proyecto). Ponle por ejemplo `mejoras-reina`. Puedes desactivar Google Analytics si lo preguntan.
3. Dentro del proyecto, en el menú de la izquierda busca **Build → Realtime Database** (Base de datos en tiempo real).
4. **Crear base de datos**. Elige la ubicación más cercana (por ejemplo `us-central1`). Cuando pregunte el modo, elige **Modo de prueba** y luego corrige las reglas con el Paso 3.
5. En la pestaña **Datos** de la base de datos copia la URL de la barra: empieza con `https://...-default-rtdb.firebaseio.com/`.

## Paso 2 — Conectar la página con esa URL

1. Abre `index.html` con cualquier editor de texto.
2. Busca al inicio el bloque `const FIREBASE = { databaseURL: ... }`.
3. Reemplaza el marcador por tu URL real, por ejemplo:

```js
const FIREBASE = {
  databaseURL: "https://mejoras-reina-default-rtdb.firebaseio.com/"
};
```

Guarda el archivo.

## Paso 3 — Reglas de la base de datos

1. En Firebase abre la pestaña **Reglas** de Realtime Database.
2. Reemplaza el contenido por el de `database.rules.json` y pulsa **Publicar**.

Estas reglas permiten leer y escribir la lista; el código de acceso sigue siendo el filtro de la página familiar. Para una protección más fuerte en el futuro se puede activar Autenticación anónima; avísame si lo quieres.

## Paso 4 — Subir el proyecto a GitHub y activar Pages

1. Crea un repositorio nuevo en GitHub (privado recomendado) y sube estos archivos a la raíz: `index.html`, `database.rules.json`, `LEEME-GITHUB.md` y `.nojekyll`.
2. En el repositorio abre **Settings → Pages**.
3. En **Build and deployment**, fuente: **Deploy from a branch**; branch: `main` (o `master`), carpeta: `/ (root)`. Guarda.
4. Espera un par de minutos y abre la URL que GitHub muestra (algo como `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`).

## Paso 5 — Usar la página

1. Al abrir, elige **Eykel** o **Daniel** y escribe su código de 6 dígitos.
2. Agrega niños y niñas con el botón **＋ Agregar niño o niña**: nombre obligatorio; apellidos, edad y regalo son opcionales.
3. Al agregar, si el nombre, los apellidos y la edad ya existen, la página avisa que el niño o niña ya está en la lista; se puede cancelar o agregar igual a propósito.
4. Cada tarjeta permite **editar**, **duplicar**, **borrar** y marcar el regalo como **entregado**.
5. El buscador, los contadores, el botón de **imprimir** y la exportación a **CSV** quedan en la parte superior.
6. Los cambios que haga una persona aparecen en el otro dispositivo al recargar la página.
7. Filtra por **pendientes/entregados**, por **niños/niñas** y ordena por **edad** o **nombre**.
8. Al borrar una tarjeta sale la opción **Deshacer** durante unos segundos, por si se toca por error.
9. **Respaldar lista** descarga toda la información en un archivo JSON; **Restaurar respaldo** la vuelve a cargar.
10. Pestañas por evento (**Navidad**, **Día de Reyes**, **Cumpleaños**, **Otro**) y campo **¿Quién dará el regalo?**: Eykel, Daniel o Por definir.
11. **Imprimir** genera tarjetas recortables, **6 por hoja**, con nombre, apellidos, edad, regalo, quién lo da y un mensaje según el evento. Se imprime lo que esté visible en la pestaña y los filtros elegidos.

## Seguridad y privacidad (léelo)

- Los códigos están escritos dentro de `index.html`; quien pueda ver el código fuente del repositorio los verá. Por eso se recomienda un **repositorio privado** y no publicar la dirección del repo. El enlace de Pages es para uso de la familia.
- Firebase aloja los datos fuera de GitHub: aunque el repo se borre, mientras el proyecto de Firebase exista la lista sigue ahí.
- El guardado local (`localStorage`) solo es un respaldo de respaldo para ver la lista sin conexión; la información permanente y compartida es la de Firebase.

## Solución rápida de problemas

- **Aparece la franja amarilla “Modo local”**: la URL de Firebase no está pegada correctamente o no hay internet; los datos no se comparten hasta corregir el Paso 2.
- **No cargan registros**: revisa las reglas del Paso 3 y que la URL termine con `/`.
- **No se ve la página en la URL de Pages**: confirma que `index.html` está en la raíz del repositorio y que la rama elegida en Pages es la correcta.
