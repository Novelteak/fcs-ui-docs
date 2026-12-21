# Validación de 0.27.0-alpha.1

## Compilación, API y procedencia

npm run verify: cuatro paquetes, Angular AOT/APF, tipos React, consumidores instalados desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente al baseline real 0.26.0-alpha.1; se conservan 32/2/642/440 exports de contratos/styles/Angular/React. Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3.

Se amplían variantes de Dropdown Menu y Context Menu ya exportadas, sin presentar familias nuevas ni modificar motores, adaptadores o recetas oficiales. Comparación de los 451 registros de procedencia, helpers y estilos con la entrega anterior: idénticos, excluyendo la fecha de generación. Se conservan licencias y hashes.

## Regresión renderizada

351 casos por framework en escritorio de 1280 px y móvil de 390 px: 1404 ejecuciones completas. Quince casos nuevos: radio inicial y alternativo; selección exclusiva sin cerrar; radio disabled; persistencia al reabrir; Escape y devolución de foco tras el cierre asíncrono; casillas iniciales y código obligatorio; alternancia independiente; persistencia de casillas; perfil externo; botón contextual accesible; estado compartido entre menús; copia guardada independiente; restablecimiento que conserva input text; clic derecho sobre Context Menu real; composición con CSS único sin overflow.

Primero se ejecutan los casos nuevos mediante testPrefix=P27: del harness privado. La publicación exige cuatro informes completos con testPrefix vacío, availableTests 351, tests 351 y cero fallos. Los informes enfocados no sustituyen la matriz completa. Se comprueban roles menuitemradio/menuitemcheckbox, aria-checked y disabled/aria-disabled de los motores reales. La prueba de foco espera a que finalice el cierre oficial, sin forzar el foco ni modificar handlers.

## Accesibilidad y entrada real

Cuatro auditorías axe-core 4.11.1 sobre la composición cerrada inicial, Angular/React en escritorio/móvil. Se publican infracciones y comprobaciones incompletas; no es certificación WCAG ni prueba de lectores. La matriz de cero infracciones solo cubre menús cerrados. En una revisión exploratoria del Context Menu React abierto aparecieron aria-hidden-focus en dos focus guards de Base UI y region en el portal del menú. Estos avisos quedan pendientes; no se modifican los motores oficiales para ocultarlos. No se presenta el menú abierto como libre de infracciones.

Revisión manual: clic derecho en el área contextual; selección de opciones; apertura desde botón con Enter; cierre con Escape y retorno de foco. En móvil emulado se usa el botón alternativo sin depender del clic derecho. Se comprueban las preferencias visibles, el input text real, una hoja CSS y ancho global de 390 px. La emulación no equivale a hardware táctil físico. Resultados específicos en validation.json.

## Contratos de interacción

Angular usa FCS_DROPDOWN_MENU_IMPORTS y FCS_CONTEXT_MENU_IMPORTS de Spartan/CDK. fcsDropdownMenuGroup agrupa radios enlazados mediante checked y triggered. Los indicadores son componentes oficiales. Context trigger y botón Dropdown comparten el mismo ng-template. keepOpen true conserva abierto el menú al seleccionar.

React usa DropdownMenuRadioGroup/RadioItem y CheckboxItem de shadcn/Base UI. El Context Menu utiliza sus propios RadioGroup/RadioItem/CheckboxItem; el botón alternativo usa Dropdown Menu con los mismos valores controlados. value/onValueChange y checked/onCheckedChange actualizan estado del consumidor. closeOnClick false conserva el menú abierto. No hay motor de menú, posicionamiento, teclado ni gestión de foco nuevos.

Nombre/fecha son opciones exclusivas; tamaño es disabled. Detalles y etiquetas se alternan independientemente; código obligatorio permanece checked/disabled. Cerrar y reabrir conserva el estado de la instancia; no hay persistencia tras recargar. Perfil externo selecciona fecha/false/true. Guardar toma una copia textual, incluida la nota; cambios posteriores no alteran esa copia. Restablecer vuelve a nombre/true/false y elimina la copia, conservando el borrador. No es un FormData ni una configuración conectada al Data Grid. Sin peticiones, servicios ni almacenamiento real.

## CSS, tamaños y límites

Una sola fuente packages/styles/central.css y una hoja generada assets/ui.css. No hay CSS/SCSS por página ni componente ni reglas inline propias. La geometría dinámica oficial se conserva. central.css no cambia en este lote; CSS gzip 77623 bytes. Consumidores Angular 451292 y React 532154 bytes gzip, dentro de presupuestos 500000 y 600000; CSS límite 85000. No son medidas de tiempos de carga. Cero Bootstrap.

Se conservan fixtures históricas SSR/hidratación sin afirmar cobertura exhaustiva de estas variantes. La limitación documentada de pestañas paginadas Angular ante triggers nativos disabled permanece sin cambios. No se publica npm ni componentes Pro.

## Frontera Tenant

Cero escrituras de esta entrega. Se comparan en solo lectura HEAD, estado Git y cantidad de archivos; se preserva trabajo preexistente y concurrente. El resultado queda en validation.json; no se certifica igualdad byte a byte. La publicación excluye fuentes, pilotos y snapshots Tenant. Sin servicios reales.
