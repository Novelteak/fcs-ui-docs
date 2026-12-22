# Validación de 0.31.0-alpha.1

## Compilación, API y procedencia

npm run verify: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes instalados desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 43 pruebas Node. Baseline real 0.30.0-alpha.1: sin APIs eliminadas; dos exports añadidos a contracts/Angular/React (paginationPages y PaginationPage); 34/2/644/445 exports de contratos/styles/Angular/React.

Se completan variantes oficiales de Pagination, Numbered Pagination, Table y Select ya exportadas. Angular conserva el componente completo Numbered Pagination de Spartan. React conserva los slots de shadcn/Base UI. Sin dependencias nuevas; Tailwind y CLI exactos 4.3.3; npm audit sin vulnerabilidades conocidas. Los 451 registros de procedencia oficiales se conservan y se agrega un registro específico del helper puro.

paginationPages se extrae de createPageArray y calculatePageNumber existentes en Spartan, atribuidos a ngx-pagination. La prueba compara literalmente el algoritmo derivado con la adaptación y el archivo original congelado en vendor, después de renombrar función y tipo. La evidencia distingue hash original, adaptación y derivado. No hay imports de frameworks. contracts, Angular y React incluyen licencias MIT completas de Spartan y ngx-pagination; también se conservan en THIRD_PARTY_NOTICES.md. No se incorporan componentes Pro.

## Regresión renderizada

405 casos por framework en escritorio de 1280 px y móvil de 390 px: 1620 ejecuciones en cuatro suites completas. Quince casos nuevos por framework: tabla con cuatro columnas y cinco filas iniciales; ventana central con dos elipsis; anterior/siguiente sin cambiar hash; inicio y límites; última página parcial; tamaño 10 conservando página 8; tamaño 20 ajustando a página 4; vacío con colspan 4; restauración de datos; nota e ID consultado persistentes; reset del consumidor; selector oficial con 5/10/20; atajos de extremos/centro; caption/scopes/footer y foco de tabla; CSS único, columnas y desplazamiento horizontal móvil.

Primero se ejecutan los quince nuevos con testPrefix=P31:. La publicación exige cuatro informes completos con testPrefix vacío, availableTests 405, tests 405 y cero fallos. Las pruebas enfocadas no sustituyen la matriz. Ninguna prueba histórica se elimina o debilita. La matriz se ejecuta sin entrada nativa paralela para evitar interferencia con comprobaciones históricas de foco/Tooltip.

Cinco pruebas Node nuevas: ventana central, inicio/final, conjuntos cortos/vacíos, invariantes de todas las páginas normalizadas para varios tamaños/totales e identidad del algoritmo frente a las dos fuentes. Se conserva el valor lógico página 1 en vacío, con rango 0–0.

## Accesibilidad y revisión manual

Cuatro auditorías axe-core 4.11.1 de la composición inicial: página 8 de 15, tabla de cinco registros, ventana 1/elipsis/8/elipsis/15 y selector cerrado. Angular/React en escritorio/móvil: cero infracciones automáticas. Se publican comprobaciones incompletas. No certifica WCAG, lectores de pantalla, hardware físico ni todos los estados posibles. No atribuye a estas auditorías la apertura del Select.

Angular usa el nombre accesible asociado por label del selector original; no se exige un aria-label adicional. Su elipsis tiene icono oculto y texto sr-only original More pages; React oculta decorativamente la elipsis completa. Ninguna es interactiva. Las tablas tienen caption, encabezados scope col/row y footer. La tabla y los contenedores horizontales son enfocables.

Angular escritorio: Enter nativo avanzó de página 8 a 9. Desde página 14, Enter sobre Siguiente abrió la 15 y el componente original devolvió el foco a su botón activo al retirar Siguiente. React: Enter avanzó; el Select original abrió 5/10/20 y tamaño 20 ajustó a página 4. En el extremo, el enlace siguiente conserva aria-disabled true y tabindex -1.

En móvil se revisan las cuatro columnas con desplazamiento horizontal contenido; la nota y el ID consultado permanecen al cambiar página/tamaño. Las elipsis de Angular requieren un contenedor de composición relative para contener la posición absoluta de su texto sr-only; es una utilidad Tailwind en el ejemplo, sin tocar el componente ni agregar CSS. Resultado detallado en manualInteractions de validation.json. La emulación no equivale a hardware táctil físico.

Se conservan límites históricos sin resolver: el múltiple Select Angular instalado omite aria-multiselectable; Context Menu React abierto mostró avisos aria-hidden-focus en dos focus guards y region en su portal; las pestañas paginadas Angular pueden bloquear navegación por flechas antes de triggers disabled. Este lote no modifica esos motores ni presenta esos estados como libres de infracciones.

## Contratos de Pagination y consumidor

Angular: FCS_PAGINATION_IMPORTS y FcsNumberedPagination de Spartan Helm/Brain. currentPage/currentPageChange, itemsPerPage/itemsPerPageChange, totalItems, maxSize y pageSizes originales. Retira anterior/siguiente en los extremos y conserva keepPaginationFocus. React: Pagination/Content/Item/Link/Previous/Next/Ellipsis, Table y Select originales. Sus enlaces conservan tag a pero role button del Button Base UI; la muestra intercepta el href para estado local, evita cambio de hash y bloquea activación en extremos con aria-disabled/tabIndex/guard. No se simula equivalencia de APIs inexistente.

paginationPages(currentPage, itemsPerPage, totalItems, paginationRange) devuelve (number | '...')[]. Precondiciones del helper extraído: página entera >=1 normalizada al rango, tamaño entero positivo, total entero >=0 y ventana impar >=5. El consumidor valida y normaliza antes de invocarlo. No se presenta como validador de entrada no confiable. Los wrappers mantienen sus componentes y motores originales.

73 registros sintéticos con IDs estables; inicio página 8/tamaño 5/rango 36–40. Cambiar tamaño conserva la página si existe y si no la ajusta a la última. Con 10 filas conserva 8/8 y tres registros finales; con 20 ajusta a 4/4 y trece. Vaciar lleva a 1/1, rango 0–0 y celda colspan 4; restaurar datos conserva página 1. Reset recupera 73 registros, tamaño 5 y página 8, preservando nota input text e ID consultado. Consultar muestra un ID local; no abre un detalle de negocio ni guarda en servidor. Sin persistencia entre recargas ni peticiones Tenant.

## CSS y entrega

Una sola fuente packages/styles/central.css sin cambios en este lote; una hoja generada assets/ui.css. Sin CSS/SCSS por página o componente. Tailwind genera utilidades de composición en la hoja global. La geometría dinámica de motores se conserva. Cero Bootstrap y cero recetas visuales nuevas.

Métricas gzip y presupuestos exactos en validation.json: CSS <=85000, Angular <=500000 y React <=600000 bytes. No mide tiempos de carga. Fixtures históricas SSR/hidratación conservadas; sin afirmar cobertura exhaustiva de las nuevas composiciones. Sin publicación npm. Pages incluye documentación, bundles y ejemplos completos con modelo y helper compartidos; excluye fuentes privadas, pilotos y snapshots Tenant.

## Frontera Tenant

Cero escrituras de esta entrega. Comparación de solo lectura de HEAD, estado Git y cantidad de archivos, preservando cambios preexistentes/concurrentes. Resultado en validation.json; no certifica igualdad byte a byte. Sin aceptación de flujos con servicios Tenant.
