# Instrucciones para agentes de IA (Codex, Claude y cualquier otro)

Este repo es **público** y se publica tal cual con GitHub Pages en `alexalvarezsaz-web.github.io`.
Todo lo que se suba aquí lo puede ver cualquiera.

## Cómo está montado

- Cada app vive en su carpeta (`cashflow/`, `dia-a-dia/`, `piso/`...) con un `index.html` autocontenido
  (HTML + CSS + JS en el mismo archivo), más iconos y `manifest.webmanifest` si es instalable.
- No hay build, ni npm, ni frameworks. Las librerías se cargan por CDN con la versión exacta.
- `index.html` de la raíz es el listado "Mis apps": al crear una app nueva, añade su enlace ahí.
- `shared/` tiene el código común:
  - `firebase-config.js`: configuración web de Firebase (pública a propósito; el acceso lo limitan las reglas de Firestore).
  - `claude-firebase.js`: sustituye al runtime de claude.ai (`window.claude.use`) con Firebase, así las apps funcionan en cualquier host.
    Se carga con `data-app="<nombre-app>"` y cada app guarda sus datos en `apps/<nombre-app>/` de Firestore.
- Para probar en local: `powershell -File serve.ps1` y abrir http://localhost:8080.

## Reglas

1. **Nunca subas datos personales.** Respeta `.gitignore`: `_datos/`, `firestore.rules`, `cracovia/pagina.html`
   y `dia-a-dia/semilla.js` se quedan solo en local. Nada de emails, contraseñas, tokens ni textos privados en el código.
2. Interfaz en **español o catalán**, según la app. Debe funcionar bien en el **móvil (iPhone)** y en modo claro/oscuro.
3. Cambios pequeños y centrados en una app. No toques `shared/` sin avisar: lo usan todas las apps.
4. Mensajes de commit con el formato `App: qué cambia para el usuario`
   (p. ej. `Cash Flow: el balance muestra las transferencias entre cuentas propias`).
5. Lo que llega a `main` se publica al momento. Para cambios grandes, mejor una rama y un pull request para revisarlo antes.

## Contexto compartido

Hay un repo privado aparte, `alexalvarezsaz-web/memoria-ia`, con el perfil, el estado de los proyectos
y los traspasos entre ChatGPT y Claude. Si tienes acceso, léelo antes de empezar un trabajo grande y deja
un traspaso en `traspasos/` al terminar.
