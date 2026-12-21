# Validación de 0.24.0-alpha.1

## Compilación, API y dependencias

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente al baseline real 0.23.0-alpha.1. Se conservan 32/2/642/440 exports de contratos/styles/Angular/React. No hay dependencias nuevas; Tailwind y CLI fijados en 4.3.3.

Este lote amplía variantes de Accordion y Collapsible existentes. No añade familias, motores, handlers, recetas ni adaptadores. Los 451 registros de procedencia, helpers y estilos oficiales se comparan con la entrega anterior; se conservan fuentes vendor, hashes y licencias. Solo cambia la fecha de generación de la evidencia.

## Regresión renderizada

306 casos por framework en escritorio de 1280 px y móvil de 390 px: 1224 ejecuciones completas. Los 15 nuevos verifican apertura inicial única y disabled nativo, cierre de la sección anterior, plegar la activa, acciones externas, persistencia de input/textarea, aria-controls enlazado al panel, apertura múltiple independiente, expandir/plegar externo, borrador múltiple, bloqueo de foco y estado, restablecer con borrador persistente, formulario Collapsible, actualización externa con trigger disabled, snapshot local independiente y composición sin overflow con CSS único.

Se probó primero el lote nuevo con el filtro opcional testPrefix=P24: del harness privado. Ese filtro no cambia componentes ni se usa para la evidencia de publicación: los cuatro informes finales requieren testPrefix vacío, availableTests 306 y tests 306. Las pruebas enfocadas son adicionales, no sustituyen a la regresión completa.

La simulación Angular inicialmente esperaba data-slot collapsible-trigger. La composición con Button conserva data-slot button: se corrigió únicamente la selección del test para usar la cabecera con aria-controls dentro de la sección. React conserva data-slot collapsible-trigger y omite aria-controls mientras está cerrado: su selección original se conserva por framework. Los 15 casos enfocados pasaron inicialmente en React; la selección no se generaliza entre frameworks. No se modificó ningún componente para acomodar expectativas del test.

Disabled se comprueba con la propiedad nativa y la imposibilidad de recibir foco; no se despachan eventos sintéticos a un botón deshabilitado, pues eso eludiría la barrera del navegador.

## Accesibilidad y teclado real

Cuatro auditorías axe-core 4.11.1 de la composición Angular/React en escritorio/móvil, con Detalle único, General y Detalle múltiple y el formulario Collapsible abiertos. Informes con infracciones y comprobaciones incompletas en validation.json. No es certificación WCAG ni prueba con lectores de pantalla.

Entrada real del navegador: en Angular un click plegó General y Return lo abrió; ArrowDown movió el foco a Detalle, End enfocó Detalle saltando Bloqueado y Home volvió a General. En React click y Return plegaron/abrieron General; Tab desde su cabecera abierta entró en el input nativo. No se añade navegación roving propia ni se fuerza equivalencia entre motores. La declaración instalada Base UI marca orientation como obsoleta; se conserva el contrato original.

## Estados, bloqueo y montaje

Accordion Angular: type single/multiple y bindings isOpened/openedChange por item. React: multiple y value/onValueChange en root, con arrays incluso en modo único. El consumidor mantiene IDs seleccionados y borradores, sin reemplazar la lógica de cabeceras y foco oficial.

Brain rechaza abrir/cerrar un item disabled desde isOpened; por eso el consumidor bloquea también las acciones externas del acordeón durante el bloqueo global. El bloqueo no convierte inputs visibles en readonly ni borra datos.

Collapsible Angular usa expanded/expandedChange y ocultación original. React utiliza open/onOpenChange, composición de Trigger mediante render y keepMounted oficial. El control externo permanece disponible estando el trigger disabled, porque disabled no prohíbe actualizar el valor del consumidor. Los campos usan input text y textarea reales.

Guardar captura cinco valores en un snapshot sintético; editar después no altera lo guardado. Restablecer recupera aperturas iniciales, habilita secciones, cierra Collapsible, conserva borradores y limpia el snapshot. No representa persistencia de servidor ni envío real.

## CSS, tamaños y límites

Una fuente de diseño packages/styles/central.css y una hoja generada assets/ui.css. Sin CSS/SCSS por página ni estilos inline propios; se conserva la geometría dinámica de los motores. No hay cambios a central.css en este lote. Cero Bootstrap.

Presupuestos gzip CSS 85000, consumidor Angular 500000 y React 600000 bytes; no miden tiempos de carga. Se conservan las fixtures históricas SSR/hidratación, sin afirmar cobertura exhaustiva de este lote en todos los navegadores. Permanece la limitación de pestañas paginadas Angular ante triggers disabled, documentada en entregas anteriores y sin cambios.

## Frontera Tenant

Cero escrituras de esta entrega. Se comparan en solo lectura HEAD, estado Git y cantidad de archivos con el inicio, preservando trabajo preexistente. El resultado y cualquier concurrencia quedan en validation.json; no se certifica igualdad byte a byte del árbol Tenant. La publicación excluye fuentes, pilotos y snapshots Tenant. Sin servicios reales ni publicación npm.
