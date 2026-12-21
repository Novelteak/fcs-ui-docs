# Validación de 0.26.0-alpha.1

## Compilación, API y dependencias

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente al baseline real 0.25.0-alpha.1; se conservan 32/2/642/440 exports de contratos/styles/Angular/React. Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3.

Se amplían variantes de Progress, Skeleton y Spinner existentes, sin presentar familias nuevas ni modificar motores, adapters, handlers, estilos o recetas oficiales. Los 451 registros de procedencia, helpers y estilos se comparan con la entrega anterior; las fuentes y hashes permanecen iguales. El modelo compartido de datos sintéticos se adjunta a los dos ejemplos públicos.

## Regresión renderizada

336 casos por framework en escritorio de 1280 px y móvil de 390 px: 1344 ejecuciones completas. Los 15 nuevos comprueban Progress nombrado con min 0/max 8/value 2; avance por unidades y límite que completa; null sin aria-valuenow conservando conteo; volver al valor retenido; completar desde indeterminado; tres Skeleton decorativos y aria-busy; ocho elementos ordenados al finalizar; cancelación sin contenido ficticiamente completado; Spinner nombrado con role status y desmontaje; error/retry con nota persistente; cancelación indeterminada/retry; reinicio preservando input text; disponibilidad nativa de acciones por estado; composición con una hoja CSS y sin overflow global.

Se ejecutan primero los quince casos nuevos mediante testPrefix=P26: del harness privado. La publicación requiere cuatro informes completos con testPrefix vacío, availableTests 336 y tests 336. Los informes enfocados no sustituyen la matriz completa. Se usan los roles reales de Progress y Spinner, sin asumir igualdad de wrappers entre frameworks.

## Accesibilidad y entrada real

Cuatro auditorías axe-core 4.11.1 sobre la composición inicial completa: running, 2 de 8, tres Skeleton dentro de aria-hidden true y Spinner nombrado. Angular/React en escritorio/móvil. Se publican infracciones y comprobaciones incompletas; no es certificación WCAG ni prueba de lectores de pantalla.

Angular: desde error se enfocó la nota, Shift+Tab dos veces enfocó Reintentar carga y Return reinició a cero. Tras pasar a indeterminado y completar, se observaron ocho elementos, aria-busy false y nota intacta.

React móvil emulado 390x844: se canceló una preparación indeterminada; desde la nota Shift+Tab dos veces alcanzó Reintentar carga y Return reinició a cero. Completar mostró los ocho elementos, retiró actividad/placeholder y conservó la nota. Una hoja CSS y ancho de documento 390 px. La emulación no equivale a hardware táctil físico.

No se añaden handlers de teclado, animaciones ni gestor de foco. Las bibliotecas conservan sus recetas de movimiento originales; no se afirma equivalencia exhaustiva de animaciones ni de preferencias de movimiento entre motores.

## Contratos y alcance de los estados

Progress Angular usa FCS_PROGRESS_IMPORTS, value/max y label generado por Brain. React usa ProgressBar con ProgressLabel/ProgressValue oficiales de shadcn/Base UI. El número 2 con máximo 8 representa el 25 por ciento; no se cambia el valor ARIA a una escala distinta. null omite aria-valuenow y mantiene en el consumidor el último conteo para poder volver al estado conocido.

running/done/error/cancelled son estados del consumidor, no nuevas props de Progress ni un motor de tareas. El avance es manual, determinista y limitado a ocho. Alcanzar ocho o pulsar Completar retira Skeleton/Spinner, pone busy false y revela la lista nativa completa. Los placeholders son decorativos; el progreso y el Spinner tienen nombre accesible y el estado textual se conserva fuera del contenido busy.

Error o cancelación retienen el conteo conocido y el borrador, ponen busy false y retiran actividad y placeholders. Reintentar parte de cero; reiniciar recupera running con 2 de 8. Ambas acciones conservan la nota. La cancelación es un cambio local: no equivale a AbortController, cancelar un job de backend o revertir operaciones reales. Sin temporizadores, peticiones, reintentos automáticos ni servicios Tenant.

## CSS, tamaños y límites

Una sola fuente packages/styles/central.css y una hoja generada assets/ui.css. No hay CSS/SCSS por página ni estilos inline propios; la geometría dinámica de los motores se conserva. No se modifica central.css en este lote. Cero Bootstrap.

Presupuestos gzip CSS 85000, consumidor Angular 500000 y React 600000 bytes; no miden tiempos de carga. Se conservan las fixtures históricas SSR/hidratación sin afirmar cobertura exhaustiva de este lote en todos los navegadores. La limitación documentada de pestañas paginadas Angular ante triggers nativos disabled permanece sin cambios.

## Frontera Tenant

Cero escrituras de esta entrega. Se comparan en solo lectura HEAD, estado Git y cantidad de archivos con el inicio; se preserva el trabajo preexistente. El resultado y cualquier concurrencia quedan en validation.json; no se certifica igualdad byte a byte. La publicación excluye fuentes, pilotos y snapshots Tenant. Sin servicios reales ni publicación npm.
