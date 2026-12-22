# Validación de 0.35.0-alpha.1

## Ejemplo interactivo

La paleta compone Command Dialog, Command Input, Command List, Command Group, Command Item, Command Empty y Kbd oficiales de Spartan Helm y shadcn. Abrir enfoca el buscador. Seleccionar o pulsar Escape cierra y devuelve el foco al botón. La consulta se limpia al abrir de nuevo. La vista, la densidad y la nota de trabajo se conservan en el ejemplo.

La búsqueda usa el mismo filtro en ambos frameworks. Coincide con el nombre y alias, ignora tildes y mayúsculas y exige que todos los términos aparezcan en el texto indexado. Angular pasa un booleano al filtro de Spartan Brain y React pasa una puntuación de 0 o 1 al filtro de cmdk. Los motores originales mantienen su navegación y selección. La acción Exportar informe se muestra deshabilitada. El consumidor valida que el comando siga habilitado y visible antes de cambiar el estado.

La hoja central hace prevalecer el estado data-hidden de Spartan sobre el display flex de Nova para que las opciones filtradas desaparezcan visualmente y del árbol accesible. El motor de filtro y teclado permanece intacto.

Las acciones cambian los indicadores locales de vista y densidad. Kbd muestra las teclas que maneja la lista. Al recargar se recupera el estado inicial de los datos de muestra.

## Pruebas y publicación

npm run verify compila los paquetes, comprueba tipos, instala consumidores desde tarballs y compara la API con 0.34.0-alpha.1. La regresión cubre el modal, foco, filtro, estado vacío, estado deshabilitado, flechas, Enter, Escape y conservación de la nota. validation.json registra la matriz de navegador y el alcance de axe. El estado cerrado y la paleta abierta con opciones no presentaron infracciones automáticas en escritorio y móvil. Con una búsqueda sin coincidencias, axe informa aria-required-children en el listbox vacío de ambos motores. Se conserva el estado vacío oficial, con mensaje visible y el foco en el buscador.

Tailwind y CLI siguen fijados en 4.3.3. packages/styles/central.css es la única fuente CSS y Pages carga assets/ui.css. Cero Bootstrap. Se publican documentación, ejemplos sintéticos y bundles. Las fuentes y pilotos de Tenant y los tarballs quedan fuera.
