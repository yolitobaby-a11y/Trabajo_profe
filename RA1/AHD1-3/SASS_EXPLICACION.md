# SASS: Implementación y Configuración

## 1. Importancia de la implementación de SASS en CSS
SASS (Syntactically Awesome Style Sheets) es un preprocesador de CSS que añade características de los lenguajes de programación estructurados al diseño web. Su importancia radica en:
- **Mantenibilidad:** Permite dividir el código en múltiples archivos (partials) que se compilan en uno solo, evitando archivos CSS de miles de líneas.
- **Reutilización:** Mediante los Mixins, podemos encapsular bloques de código (como los media queries o el centrado flex) y reutilizarlos.
- **Escalabilidad:** Las variables permiten cambiar colores o tipografías de todo el sitio modificando una sola línea de código.
- **Legibilidad:** El anidamiento (nesting) de selectores hace que la estructura del CSS refleje fielmente la estructura HTML.

## 2. Instalación y Configuración de SASS
En este proyecto se asumió el uso de **Live Sass Compiler** (una extensión de VS Code) para facilitar el entorno de desarrollo.
1. Abre VS Code y ve a la sección de Extensiones.
2. Busca "Live Sass Compiler" (de Glenn Marks) e instálala.
3. Haz clic en el botón "Watch Sass" en la barra inferior de VS Code.
4. Automáticamente buscará el archivo `styles.scss` y lo compilará en la carpeta `/css/styles.css`.

*Alternativamente, usando Node.js:*
```bash
npm install -g sass
sass --watch scss/styles.scss css/styles.css
```

## 3. Uso de SassScript, Reglas y Directivas
- **Variables (`$var`):** Se utilizaron para definir la paleta de colores moderna (`$primary-color`, `$bg-color`).
- **Nesting:** Se usó en componentes como `.nav-links` y `.card` para escribir estilos en cascada sin repetir el selector padre.
- **Mixins (`@mixin` y `@include`):** Se crearon mixins para `glassmorphism`, gradientes de texto, y `respond-to` (para las Media Queries).
- **Partials (`_archivo.scss`) y `@import`:** El proyecto está altamente modularizado.

## 4. Depuración de Errores de Advertencia (Warnings)
Durante la compilación, si Sass encuentra variables no definidas o mixins faltantes, mostrará un *Warning* en la terminal.
Para evitar errores:
1. Asegurarse de importar `_variables.scss` y `_mixins.scss` **antes** que cualquier otro parcial en `styles.scss`.
2. Revisar la sintaxis de SASS (el uso correcto de punto y coma al final de las líneas).
