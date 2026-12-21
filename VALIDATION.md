# Validación de 0.25.0-alpha.1

## Compilación, API y dependencias

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento entre frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente al baseline real 0.24.0-alpha.1; se conservan 32/2/642/440 exports de contratos/styles/Angular/React. Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3.

Se amplían variantes de Checkbox, Radio Group y Switch ya exportados. No se presentan como familias nuevas ni se modifican fuentes vendor, adaptadores, motores, handlers, estilos o recetas oficiales. Los 451 registros de procedencia, helpers y estilos se comparan con la entrega anterior; solo cambia la fecha de generación de la evidencia.

## Regresión renderizada

321 casos por framework en escritorio de 1280 px y móvil de 390 px: 1284 ejecuciones completas. Los 15 nuevos verifican estado mixto inicial, selección maestra total/vacía, sincronización individual, exclusión de elementos bloqueados, preset por ID, bloqueo global, selección exclusiva, opción radio disabled, booleano Switch, valores externos durante disabled, snapshot independiente del borrador, guardado de valores bloqueados, reset que conserva nota y composición con diez controles nombrados, input text real, fieldset/legend, CSS único y sin overflow global.

Los quince casos nuevos se ejecutan primero con el filtro privado testPrefix=P25:. La publicación exige cuatro informes completos con testPrefix vacío, availableTests 321 y tests 321. Los informes enfocados son adicionales y no sustituyen las regresiones completas. Los selectores reutilizan los controles reales nombrados de cada motor, sin presuponer igualdad de wrappers o data-slot.

Disabled se comprueba por los atributos originales y el estado del input nativo, sin despachar eventos sintéticos a controles bloqueados. Las actualizaciones externas se ejecutan mediante acciones del consumidor y se comprueba que no habiliten controles.

## Accesibilidad y entrada real

Cuatro auditorías axe-core 4.11.1 sobre la composición inicial completa: Angular/React en escritorio y móvil, maestra indeterminada con Alfa seleccionado y una opción permanentemente bloqueada por familia. Se publican infracciones y comprobaciones incompletas en validation.json. No certifica WCAG ni uso con lectores de pantalla.

Angular: Tab desde Guardar preferencias enfocó la maestra; Space seleccionó los tres IDs elegibles desde una selección vacía. Un click nativo cambió el modo a priority. En móvil emulado se completó la nota, bloquearon los controles, aplicó el preset externo y guardó beta,gamma / priority / false con la nota intacta.

React móvil: click sobre la maestra mixta seleccionó los elegibles y Space limpió el conjunto. Radio cambió a priority y Switch a false mediante clicks reales. Se completó la nota, bloqueó, aplicó el preset y guardó el snapshot, con input aún disabled y ancho de documento 390 px. Se espera a los textos actualizados para observar el render, sin sustituir los handlers originales.

La emulación móvil de 390x844 no equivale a hardware táctil físico. No se añade un gestor de foco ni lógica de teclado propia.

## Contratos del consumidor

La selección maestra deriva checked/indeterminate de IDs elegibles. El consumidor cambia el array; el checkbox mantiene su motor oficial. La selección de Alfa/Beta/Gamma no incluye la opción locked. Radio conserva un valor exclusivo y Switch un booleano independiente.

Angular utiliza FormControl no nullable con ReactiveFormsModule y los ControlValueAccessor oficiales de Brain/Helm. disable/enable/setValue se propagan a radio, switch e input text. React utiliza value/onValueChange y checked/onCheckedChange de las fuentes originales.

El preset cambia selección, radio y switch sin habilitar ni modificar la nota. Guardar captura explícitamente IDs, modo, avisos y nota, incluso estando disabled: getRawValue en los controles Angular y estado controlado en React. Esto no es una promesa de equivalencia con envío nativo FormData, validación requerida ni persistencia de servidor.

Restablecer habilita controles y recupera Alfa, standard y avisos activos; conserva la nota y borra el snapshot. Las tres opciones permanentemente bloqueadas siguen disabled. La nota puede conservar su estado de borrador; no se afirma un reset completo de dirty/touched de todo el formulario.

## CSS, tamaños y límites

Una sola fuente packages/styles/central.css y una hoja generada assets/ui.css. No hay CSS/SCSS por página ni estilos inline propios; se conserva la geometría del motor oficial. No se cambia central.css en este lote. Cero Bootstrap.

Presupuestos gzip CSS 85000, consumidor Angular 500000 y React 600000 bytes; no miden tiempos de carga. Se conservan fixtures históricas SSR/hidratación, sin declarar cobertura exhaustiva de estas variantes en todos los navegadores. Permanece la limitación documentada de pestañas paginadas Angular ante triggers nativos disabled, sin cambios.

## Frontera Tenant

Cero escrituras de esta entrega. Se comparan en solo lectura HEAD, estado Git y cantidad de archivos con el inicio, preservando trabajo preexistente. El resultado y cualquier concurrencia se registran en validation.json; no se certifica igualdad byte a byte del árbol. La publicación excluye fuentes, pilotos y snapshots Tenant. Sin servicios reales ni publicación npm.
