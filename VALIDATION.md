# Validación de 0.30.0-alpha.1

## Compilación, API y procedencia

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes instalados desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Baseline real 0.29.0-alpha.1: sin APIs eliminadas ni añadidas; 32/2/642/443 exports de contratos/styles/Angular/React. Las variantes se consumen mediante las APIs públicas existentes, sin aliases a fuentes internas.

Se amplía la familia Avatar ya exportada: Image, Fallback, tamaños, Group, GroupCount y Badge originales Spartan y shadcn/Base UI. Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3; npm audit sin vulnerabilidades conocidas. Los 451 registros de procedencia, hashes, helper de iconos y estilos coinciden con 0.29, excluyendo fecha de generación. No se alteran motores, adaptadores o recetas ni se incorporan componentes Pro.

## Regresión renderizada

390 casos por framework en escritorio de 1280 px y móvil de 390 px: 1560 ejecuciones en la matriz completa. Trece casos nuevos por framework: Avatar nombrado y fallback inicial sin imagen; decodificación local válida de 80 px y ocultación real del fallback; fuente no válida con iniciales; recuperación tras error; volver a iniciales preservando nota; tamaños crecientes y aplicación de lg; grupo con tres nombres y contador +3 no interactivo; límite dos con contador +4; muestra de cuatro con contador +1 y lista real; aria-controls/expanded de la lista; marcador y texto de disponibilidad; reset conservando nota; input text real, hoja CSS única y ancho móvil.

Se ejecutan primero los trece nuevos con testPrefix=P30:. La publicación exige cuatro informes completos con testPrefix vacío, availableTests 390, tests 390 y cero fallos. Las pruebas enfocadas no sustituyen la matriz.

Las imágenes se cargan mediante data URI, sin disparar eventos load/error artificiales. Se comprueba naturalWidth 80 para la válida. La no válida usa bytes que no representan una imagen y muestra fallback. Angular oculta el fallback con visibility hidden conservando su rectángulo; React puede retirarlo del DOM. La comprobación de visibilidad considera display/visibility y geometría, sin exigir igualdad de wrappers ni modificar el motor.

La matriz se ejecuta sin entrada nativa paralela para evitar interferencia con las comprobaciones históricas de foco/Tooltip. La revisión manual se realiza antes de comenzar las suites completas. No se cambia ni elimina ninguna prueba histórica.

## Accesibilidad y revisión manual

Cuatro auditorías axe-core 4.11.1 de la composición inicial: todos los avatares muestran fallback, seis participantes con tres visibles y contador +3, lista completa oculta y disponibilidad activa. Angular/React en escritorio/móvil: cero infracciones automáticas. Se publican comprobaciones incompletas. No certifica WCAG, lectores de pantalla, hardware físico ni todos los estados posibles.

El Avatar principal utiliza role img con nombre accesible Perfil de ejemplo; la imagen interior con alt vacío y las iniciales son decorativas. Cada avatar del grupo conserva su nombre sintético. GroupCount y Badge son decorativos y no reciben foco; texto exterior comunica el total y el estado. La acción Ver participantes es un botón explícito con aria-expanded/controls y lista nativa completa, disponible sin hover.

React escritorio: Enter mostró los seis nombres; tamaño grande aplicó lg, el límite dos produjo +4 y la disponibilidad se alternó con texto No disponible. La fuente válida decodificó a 80 px; la no válida mostró UI. Restablecer conservó Nota de revisión React.

Angular móvil emulado: fuente válida de 80 px con fallback visibility hidden; la no válida volvió a iniciales. Enter aplicó tamaño pequeño y abrió la lista de cuatro participantes tras cambiar la muestra; contador +1. Restablecer conservó Nota de revisión Angular. Angular y React mantuvieron una hoja CSS y ancho de documento 390 px; el grupo React grande midió 136 px. La emulación no equivale a hardware táctil físico.

Se conservan límites históricos sin resolver: el múltiple Select Angular instalado omite aria-multiselectable; Context Menu React abierto mostró avisos aria-hidden-focus en dos focus guards y region en su portal; las pestañas paginadas Angular pueden bloquear navegación por flechas antes de triggers disabled. Este lote no modifica esos motores ni presenta esos estados como libres de infracciones.

## Contratos de Avatar y consumidor

Angular utiliza FCS_AVATAR_IMPORTS de Spartan Helm/Brain; React conserva Avatar/Image/Fallback/Group/GroupCount/Badge de shadcn/Base UI. Las variantes sm/default/lg y sus recetas son oficiales. El motor controla imagen y fallback con los eventos del navegador; no hay un componente de carga propio.

Tres fuentes de demostración: solo iniciales, SVG local válido e imagen local no válida. Cambiar fuente remonta únicamente ese Avatar mediante una clave estable por modo para comenzar un ciclo nuevo; no altera el input exterior. El texto Fuente seleccionada describe la opción solicitada, no afirma medir estados de red o latencia. Sin URLs externas, subida de fotografías ni servicios Tenant.

El grupo inicia con seis equipos sintéticos, tres visibles y +3. Cambiar límite a dos conserva seis y muestra +4. La muestra alternativa contiene cuatro, por lo que con límite tres muestra +1. Todos los nombres se conservan en una lista nativa oculta/visible enlazada al botón. GroupCount no es un botón ni abre un popup implícito.

El Badge original se muestra para Disponible y se retira para No disponible; un role status textual conserva el significado. No representa presencia conectada, permisos o autenticación. No se añaden colores o iconos propios. El tamaño aplicado se propaga al perfil, grupo y disponibilidad; la muestra comparativa conserva los tres tamaños.

Restablecer recupera iniciales, tamaño normal, seis participantes, límite tres, lista oculta y disponibilidad activa. La nota input text del consumidor permanece intacta. Sin guardado, persistencia entre recargas, temporizadores de tareas o peticiones de negocio.

## CSS y entrega

Una sola fuente packages/styles/central.css sin cambios en este lote; una hoja generada assets/ui.css. Sin CSS/SCSS por página o componente. La geometría dinámica de los motores se conserva. Tailwind compila utilidades existentes de composición dentro de la hoja global; no hay recetas visuales nuevas ni Bootstrap.

Gzip: CSS 77631, consumidor Angular 456688 y React 536478 bytes; dentro de presupuestos 85000/500000/600000. No mide tiempos de carga. Se conservan fixtures históricas SSR/hidratación sin atribuir cobertura exhaustiva a estas variantes. Sin publicación npm. Pages incluye documentación, bundles y ejemplos sintéticos completos; excluye fuentes privadas, pilotos y snapshots Tenant.

## Frontera Tenant

Cero escrituras de esta entrega. Comparación de solo lectura de HEAD, estado Git y cantidad de archivos, preservando cambios preexistentes/concurrentes. Resultado en validation.json; no certifica igualdad byte a byte. Sin aceptación de flujos con servicios Tenant.
