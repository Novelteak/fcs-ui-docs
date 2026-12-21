# Validación de 0.29.0-alpha.1

## Paquetes, API y procedencia

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes instalados desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente al baseline real 0.28.0-alpha.1. Contratos/styles/Angular mantienen 32/2/642 exports; React pasa de 440 a 443 mediante SelectGroup, SelectLabel y SelectSeparator oficiales. Los nuevos exports se consumen desde el paquete instalado, no mediante imports internos o aliases de fuente.

Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3, npm audit sin vulnerabilidades conocidas. Los 451 registros de procedencia, hashes, helper de iconos y estilos coinciden con 0.28, excluyendo fecha de generación. Se conservan motores, adaptadores, recetas y licencias; no se incorporan componentes Pro.

## Regresión renderizada

377 casos por framework, escritorio de 1280 px y móvil de 390 px: 1508 ejecuciones en la matriz final. Catorce casos nuevos por framework: principal vacío con placeholder; cuatro opciones en dos grupos nombrados; selección simple con etiqueta e ID; opción disabled; limpiar ambos controles; selección múltiple inicial; añadir manteniendo selección previa; alternar solo una opción; Escape y persistencia al reabrir; preset con etiquetas antes de abrir; deshabilitar/rehabilitar conservando valores; validación y copia explícita incluyendo controles disabled; reset preservando nota; CSS único y lista dentro del viewport.

La publicación exige cuatro informes completos con testPrefix vacío, availableTests 377, tests 377 y cero fallos. Primero se ejecutan los catorce nuevos con testPrefix=P29:. La matriz enfocada no sustituye a la completa.

En el primer pase completo Angular móvil fallaron dos comprobaciones históricas de Tooltip de 0.28 durante la revisión interactiva simultánea. Se conserva el informe inicial y se repite el mismo código completo sin entrada nativa paralela. El resultado final y la repetición quedan registrados en validation.json. No se modifica la implementación ni se elimina ninguna prueba para esa repetición.

## Accesibilidad y diferencias entre motores

Cuatro auditorías axe-core 4.11.1 sobre la composición inicial con selectores cerrados: cero infracciones automáticas, Angular/React a 1280/390 px. Se publican comprobaciones incompletas. No certifica WCAG, lectores de pantalla, dispositivos físicos ni cero infracciones en listas abiertas.

Limitación observada en el motor Angular instalado: el listbox de FcsHelmSelectMultiple no expone aria-multiselectable, aunque mantiene opciones con aria-selected, alternancia independiente y array de valores mediante CVA. React sí expone aria-multiselectable true. Se documenta como pendiente de accesibilidad; no se equipara la semántica completa ni se parchea el motor o el DOM interno para ocultar la diferencia. Las pruebas funcionales no sustituyen esta comprobación semántica.

Los grupos de ambos motores tienen nombres enlazados mediante aria-labelledby. El separador Angular es role separator; el React oficial es decorativo con role presentation y data-slot select-separator. Las pruebas respetan esos contratos sin exigir un rol interactivo a un elemento decorativo.

Siguen pendientes los avisos exploratorios históricos de Context Menu React abierto: aria-hidden-focus en dos focus guards Base UI y region en el portal. La limitación documentada de pestañas paginadas Angular ante triggers nativos disabled tampoco se modifica.

## Revisión con entrada real

Angular escritorio: ArrowDown abrió el principal, End omitió Histórico disabled y Enter seleccionó Revisión. Angular móvil emulado: el múltiple añadió Recursos conservando Documentos, mantuvo abierto el panel y Escape lo cerró. Aplicar registró review / doc, res / Nota de revisión móvil.

React escritorio: Enter abrió el principal y seleccionó Revisión; el múltiple alternó Recursos conservando Documentos. React móvil emulado: listbox con aria-multiselectable true; deshabilitar activó disabled nativo en ambos triggers y rehabilitar permitió seguir editando. Ambos documentos mantuvieron una hoja CSS y ancho de documento 390 px. La emulación no equivale a hardware táctil físico.

Los dos ejemplos completos se revisan desde Código del ejemplo, con todas sus constantes y eventos incluidos. Sin servicios ni aceptación de flujos Tenant.

## Contratos de selección y formularios

Angular utiliza FcsHelmSelectImports con Select, SelectMultiple, Trigger, Value/Values/ValuesContent/Placeholder, Group/Label/Separator, Item y Portal oficiales Spartan. Dos FormControl, uno anulable con Validators.required y otro array no anulable, enlazan los ControlValueAccessor originales. Deshabilitar utiliza disable/enable de los controles y conserva sus valores. itemToString resuelve IDs en etiquetas.

React conserva SelectRoot de shadcn/Base UI y añade únicamente los exports oficiales Group/Label/Separator que faltaban en la API pública. value/onValueChange controlan el principal; multiple conserva un array de IDs. items resuelve las etiquetas antes de abrir; no hay motor de selección o búsqueda nuevo.

Operación contiene Documentos/doc y Recursos/res; Consulta contiene Revisión/review e Histórico/archive disabled. El principal inicia null, sin opción vacía ficticia. El múltiple inicia con doc. Seleccionar un item simple cierra; seleccionar un item múltiple alterna ese ID manteniendo el panel abierto. Escape o clic fuera cierran según el motor. Los valores se conservan al reabrir.

Aplicar exige principal, muestra role alert si falta y copia explícitamente principal, adicionales y nota, incluso con controles disabled. No representa FormData ni un envío real. Los adicionales son opcionales. Preset establece res y doc/review; limpiar establece null y array vacío. Ninguna acción altera una copia ya aplicada. Reset recupera principal null y adicionales doc, habilita los selectores y elimina copia/error. La nota se conserva. Sin almacenamiento entre recargas ni peticiones.

## CSS y tamaños

Una fuente packages/styles/central.css sin cambios en este lote; una hoja generada assets/ui.css. Sin CSS/SCSS por página o componente, con geometría dinámica oficial preservada. Cero Bootstrap. Gzip: CSS 77623, consumidor Angular 454475, React 534674 bytes. Dentro de presupuestos 85000/500000/600000; no mide tiempos de carga.

Se conservan fixtures históricas SSR/hidratación sin atribuir cobertura exhaustiva a estas variantes. Sin publicación npm. GitHub Pages solo incluye documentación, bundles y ejemplos sintéticos.

## Frontera Tenant

Cero escrituras de esta entrega. Comparación de solo lectura de HEAD, estado Git y cantidad de archivos, preservando cambios preexistentes/concurrentes. Resultado en validation.json; no certifica igualdad byte a byte. Se excluyen fuentes privadas, pilotos, snapshots y servicios Tenant de la publicación.
