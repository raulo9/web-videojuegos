# Catálogo de Videojuegos

Catálogo web de videojuegos de estilo cyberpunk hecho con **HTML, CSS y JavaScript puro**. Permite crear una cuenta, iniciar sesión y gestionar el catálogo: añadir juegos con su carátula, editarlos y borrarlos.

**🔗 Web en directo: [raulo9.github.io/web-videojuegos](https://raulo9.github.io/web-videojuegos/)**

Proyecto de la asignatura de **Diseño de Interfaces Web** (2.º DAW).

## Páginas

| Página | Qué hay |
|---|---|
| **[Catálogo](https://raulo9.github.io/web-videojuegos/)** (`index.html`) | Tarjetas con la carátula, plataforma, género y año de cada juego, con botones para editarlo o eliminarlo. |
| **[Nuevo juego](https://raulo9.github.io/web-videojuegos/nuevo.html)** (`nuevo.html`) | Formulario para añadir un videojuego con su carátula. |
| **Editar** (`editar.html?id=…`) | El mismo formulario relleno con los datos del juego elegido. Si no se sube una carátula nueva, se mantiene la actual. |
| **[Crear usuario](https://raulo9.github.io/web-videojuegos/register.html)** (`register.html`) | Registro con nombre, correo y contraseña. No deja repetir un correo. |
| **[Iniciar sesión](https://raulo9.github.io/web-videojuegos/login.html)** (`login.html`) | Acceso con correo y contraseña. Con la sesión iniciada, la cabecera saluda al usuario y muestra «Cerrar sesión». |

## Lo técnico

- **De PHP y MySQL a JavaScript:** la primera versión guardaba los datos en MySQL y los leía con PHP. Como GitHub Pages no ejecuta PHP, la pasé a JavaScript y ahora todo se guarda en el `localStorage` del navegador. En los comentarios de `js/app.js` indico a qué parte del PHP original equivale cada función (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `$_SESSION`…).
- **CRUD completo:** crear, leer, editar y borrar juegos. Los ids nuevos se calculan como el id más alto + 1, igual que hacía el `AUTO_INCREMENT` de MySQL.
- **Contraseñas:** se guardan convertidas en hash SHA-256 con la Web Crypto API (`crypto.subtle`), nunca en texto normal.
- **Carátulas:** la imagen que sube el usuario se reduce con un `canvas` a 600 px de ancho como máximo y se guarda en JPG para que quepa en el `localStorage`.
- **Seguridad básica:** todo lo que escribe el usuario se escapa antes de mostrarlo, para que no se pueda inyectar HTML.
- **Un solo script** para todas las páginas: cada HTML indica cuál es en `<body data-pagina="…">` y solo se ejecuta su parte.
- **Responsive:** en móvil y tablet hay un menú hamburguesa que se cierra con Escape, al pulsar fuera o al pasar a pantalla de ordenador, con `aria-expanded` para lectores de pantalla.

## Estructura

```
├── index.html          Catálogo
├── nuevo.html          Añadir juego
├── editar.html         Editar juego
├── register.html       Crear usuario
├── login.html          Iniciar sesión
├── estilos/estilos.css Hoja de estilos común
├── js/app.js           Toda la lógica: datos, sesión, formularios y menú
└── imagenes/           Carátulas de los juegos de ejemplo
```

## Verlo en local

No hace falta instalar nada: abre `index.html` en el navegador o usa la extensión Live Server de VS Code.

> Los datos se guardan solo en tu navegador. Cada persona ve su propio catálogo, y si borras los datos del navegador vuelven a aparecer los seis juegos de ejemplo.

## Aviso

- Las carátulas y los nombres de los juegos pertenecen a sus respectivas compañías.
- **Proyecto de clase sin ánimo de lucro**, hecho con fines educativos.

## Autor

**Raúl Oliva García** · [LinkedIn](https://www.linkedin.com/in/raul-oliva-garc%C3%ADa/) · [Portfolio](https://raulo9.github.io/) · [GitHub](https://github.com/raulo9)
