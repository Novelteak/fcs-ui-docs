# Validación de 0.28.0-alpha.1

## Compilación y procedencia

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente al baseline real 0.27.0-alpha.1: 32/2/642/440 exports de contratos/styles/Angular/React. Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3; npm audit sin vulnerabilidades conocidas.

Variantes de Popover y Tooltip existentes. Sin cambios en motores, adaptadores, listeners, flechas, posicionamiento ni recetas visuales oficiales. Los 451 registros de procedencia, hashes, helper de iconos y estilos coinciden con 0.27, excluyendo la fecha de generación. No se incorporan componentes Pro ni familias nuevas.

## Regresión renderizada

363 casos por framework a 1280 px y 390 px: 1452 ejecuciones completas. Doce casos nuevos por framework: campos text/number nombrados con min/max/step/required; aplicación y normalización; referencia vacía con error enlazado; cantidad decimal, vacía o fuera de rango; cancelar recuperando último guardado; Escape conservando borrador y devolviendo foco; preset y restablecimiento conservando nota; corregir validación; cuatro Tooltip no interactivos con Escape; ayuda siempre disabled; desactivar/reactivar ayudas; composición con input real, CSS único y panel sin desbordamiento.

Se ejecutan primero los casos nuevos con testPrefix=P28:. Publicación condicionada a cuatro informes completos: testPrefix vacío, availableTests 363, tests 363 y cero fallos. Los informes enfocados no sustituyen la matriz. Angular omite aria-invalid en estado válido; se exige ausencia de true, sin inventar equivalencia de atributos con React. Las comprobaciones Tooltip distinguen nodos abiertos de los que conservan data-state closed durante su salida oficial.

## Accesibilidad y revisión manual

Cuatro auditorías axe-core 4.11.1 de la composición inicial con Popover y Tooltip cerrados, Angular/React en escritorio/móvil: cero infracciones automáticas. Se publican comprobaciones incompletas. No certifica WCAG, lectores de pantalla ni todos los navegadores, y no acredita cero infracciones en overlays abiertos.

React escritorio: apertura por Enter, edición de referencia y cantidad reales y envío por Enter desde el input number. Se observó REF-TECLADO y cantidad 7 aplicados. Tab desde el primer botón de ayuda enfocó el segundo y abrió su Tooltip complementario. Escape cerró la ayuda.

Angular móvil emulado: referencia vacía y Enter anunciaron el error; corregir referencia a REF-MOVIL y cantidad a 4 permitió aplicar con Enter. Angular escritorio: Tab abrió la ayuda de abajo con el motor oficial; editar y hacer clic en la nota exterior cerró el Popover, y reabrir conservó Borrador por fuera. Cancelar recuperó la última copia guardada. En móvil se mantiene la información esencial visible, sin depender de hover o de que el toque abra el Tooltip. La emulación no equivale a hardware táctil físico.

Se conserva como pendiente la observación exploratoria del lote 0.27 sobre Context Menu React abierto: aria-hidden-focus en dos focus guards de Base UI y region en el portal. No se modifican los motores oficiales para ocultar esos avisos. La limitación histórica de pestañas paginadas Angular ante triggers nativos disabled sigue documentada y sin cambios.

## Contratos de interacción

Angular conserva FCS_POPOVER_IMPORTS y FcsTooltip de Spartan Helm/Brain; state/stateChanged, Portal/Content, Header/Title/Description y trigger originales. React conserva Popover de shadcn/Base UI con open/onOpenChange y slots de título/descrición oficiales. Ambos motores manejan autofocus, Escape, clic fuera, restauración de foco y geometría. No hay focus trap propio.

El formulario de demostración usa input text para referencia y number para cantidad, con required/min/max/step reales. novalidate permite presentar errores explícitos mediante role alert, aria-invalid y aria-describedby. Aplicar guarda localmente una referencia recortada y una cantidad numérica entera entre 1 y 99; solo cierra si ambos campos pasan. Corregir y aplicar elimina el error. No representa un envío real ni validación de servidor.

Cancelar descarta el borrador y recupera el último guardado. Escape o clic fuera cierran conservando el borrador de la instancia. Preset externo establece REF-REVISION y 5; restablecer vuelve a REF-001 y 2. Ambos cierran y limpian errores, conservando la nota exterior. Sin persistencia entre recargas, peticiones ni servicios Tenant.

Tooltip usa position/showDelay/tooltipDisabled en Angular y side/delay/disabled en React. Se solicitan top/bottom/left/right; el lado final depende de las colisiones oficiales y espacio disponible. El contenido es complementario y no interactivo. Los nombres y texto esencial siguen visibles sin Tooltip. No se promete apertura por toque ni equivalencia de animaciones entre motores.

## CSS y entrega

Una sola fuente packages/styles/central.css, sin modificaciones en este lote. Una hoja assets/ui.css; sin CSS/SCSS por página o componente. Geometría dinámica oficial preservada; cero Bootstrap. Gzip: CSS 77623, consumidor Angular 452992 y React 533510 bytes, dentro de presupuestos 85000/500000/600000. No mide tiempos de carga.

Fixtures históricas SSR/hidratación conservadas sin afirmar cobertura exhaustiva de estas variantes. Sin publicación npm. GitHub Pages contiene documentación, bundles y ejemplos sintéticos, excluyendo fuentes privadas, pilotos y snapshots Tenant.

## Frontera Tenant

Cero escrituras de esta entrega. Comparación de solo lectura de HEAD, estado Git y cantidad de archivos, conservando cambios preexistentes o concurrentes. Resultado en validation.json; no se certifica igualdad byte a byte. Sin aceptación de flujos con servicios reales Tenant.
