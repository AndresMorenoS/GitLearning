# Git & GitHub desde cero · Curso interactivo

Página web educativa, visual e interactiva en español para aprender **Git y GitHub** desde cero hasta un flujo de trabajo profesional en equipo. Todo el proyecto vive en **un único archivo HTML autocontenido**, sin dependencias externas ni backend, y funciona incluso sin conexión a internet.

## ✨ Características principales

- **Simulador de Git en vivo (`GitSim`):**
  - Terminal interactiva con historial (`↑`/`↓`), autocompletado (`Tab`) y encadenamiento de comandos (`&&`).
  - Visualización animada de archivos moviéndose entre **Working Directory → Staging Area → Repositorio local → GitHub (remoto)**.
  - **Árbol de commits SVG en tiempo real** con ramas, `HEAD`, `origin/*`, tags, merge commits y commits huérfanos.
  - Comandos simulados especiales como `edit` y `companero` para practicar rechazos de `push`, `fetch` y `pull`.
- **6 visualizadores interactivos:**
  1. Animación paso a paso de **Fast-Forward**, **Merge de 3 vías** y **Rebase**.
  2. Comparador visual de deshacer (`restore`, `restore --staged`, `reset --soft/--mixed/--hard`, `revert`).
  3. Árbol de decisión interactivo (*"¿Qué comando necesito?"*).
  4. Animación de **`fetch` vs `pull`**.
  5. Simulador de **resolución de conflictos** en editor visual o manual.
  6. Simulador completo de **Pull Request** (de `git clone` a `Code Review` y `Merge`).
- **Aprendizaje guiado y práctico:**
  - Analogías, diagramas SVG, bloques de comandos con explicación línea por línea, salida esperada y botón para copiar.
  - Sección de **errores comunes y rescates** y **quizzes interactivos** en cada módulo.
  - Seguimiento automático de progreso en `localStorage` y modo claro/oscuro.
- **Laboratorio libre:** Modo sandbox con 5 escenarios preconfigurados para experimentar sin miedo.
- **Cheat Sheet interactiva:** Más de 75 comandos con buscador instantáneo (atajo `/`) y filtros por categoría.

## 📚 Temario (8 módulos)

1. **Fundamentos:** Control de versiones, Git vs GitHub, instalación y configuración inicial.
2. **Los 3 estados y ciclo básico:** `init`, `status`, `add`, `commit`, `log` y buenos mensajes.
3. **Inspeccionar y deshacer:** `diff`, `.gitignore`, `restore`, `reset`, `revert` y `reflog`.
4. **Ramas y fusiones:** `branch`, `switch`, `merge` y resolución de conflictos.
5. **Trabajo remoto en GitHub:** `remote`, SSH vs HTTPS, `clone`, `push`, `fetch` y `pull`.
6. **Colaboración profesional:** GitHub Flow, Fork, Pull Requests, Code Review e Issues.
7. **Nivel intermedio:** `stash`, `rebase` (y rebase interactivo), `cherry-pick` y `tags`.
8. **Proyecto integrador:** Flujo completo guiado en 13 pasos (*Café Bogotá*) + Cheat Sheet.

## 🚀 Cómo usarlo

### En local
1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno.

### Publicarlo en línea con GitHub Pages
1. Sube el archivo principal como `index.html` a la raíz de tu repositorio.
2. Ve a **Settings → Pages** en GitHub.
3. En **Source**, selecciona *Deploy from a branch*, elige tu rama principal (`main`) y la carpeta `/ (root)`.
4. Guarda los cambios y en unos instantes tendrás el curso publicado como sitio web.

## 🛠️ Tecnologías

- HTML5
- CSS3 (variables CSS, tema claro/oscuro, diseño responsive)
- JavaScript puro (*Vanilla JS*), SVG animado y `localStorage`
