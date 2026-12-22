# Validación de 0.33.0-alpha.1

## Ejemplo interactivo

El ejemplo compone Item, Badge, Empty y Alert de Spartan Helm en Angular y de shadcn en React. Cada fila conserva su código al pasar de activa a archivada. La búsqueda usa un input de tipo search con etiqueta asociada. Ignora mayúsculas y espacios exteriores y busca dentro de la vista activa. Conserva la consulta al alternar la vista.

Empty distingue entre una búsqueda sin coincidencias y una lista vacía. La primera ofrece limpiar el filtro y la segunda lleva a la otra vista. Badge comunica el estado con texto. Alert muestra el último documento movido y ofrece Deshacer. La acción revierte solo ese movimiento y conserva los anteriores. Cuando desaparece el control activado, el foco vuelve al buscador.

El modelo compartido solo usa datos de muestra en memoria. Al recargar se recuperan los datos iniciales.

## Pruebas y publicación

npm run verify compila los paquetes, valida tipos y carga consumidores desde tarballs. El informe incluye 43 pruebas unitarias y compara las APIs públicas con 0.32.0-alpha.1. Las cinco pruebas nuevas por framework cubren búsqueda, vacío, archivo, restauración, deshacer, foco, semántica de la lista y ancho de la composición. validation.json publica el resultado de las suites y el alcance de axe.

Los ejemplos conservan los adaptadores y las recetas de los componentes oficiales. Tailwind y su compilador están fijados en 4.3.3. packages/styles/central.css es la única fuente CSS y GitHub Pages carga assets/ui.css. Cero Bootstrap. La exportación incluye documentación, código de ejemplos sintéticos y bundles. Las fuentes de Tenant, pilotos y tarballs quedan fuera de la publicación.
