# Validación de 0.23.0-alpha.1

## Compilación, API y dependencias

npm run verify completado: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR, contratos negativos y 38 pruebas Node. Sin APIs eliminadas frente a 0.22.0-alpha.1. Se conservan 32/2/642/440 exports de contratos/styles/Angular/React. Sin dependencias nuevas; Tailwind y CLI fijados en 4.3.3. Auditoría npm y métricas publicadas en validation.json.

Este lote amplía variantes de Slider ya exportado. No incorpora familias nuevas ni modifica fuentes vendor, motores, handlers, recetas o adaptadores de componentes. Se conservan hashes y licencias oficiales de Spartan Helm/Brain y shadcn/Base UI.

## Regresión renderizada

291 casos por framework, en escritorio de 1280 px y móvil de 390 px: 1164 ejecuciones. Los 15 casos nuevos comprueban nombres y límites, dos extremos, paso, Home/End, distancia mínima y orden tras flechas repetidas, valor externo, disabled y actualización externa estando bloqueado, orientación y geometría verticales, flecha arriba, origen invertido, snapshot local independiente del borrador, restablecer conservando nota, cuatro thumbs, hoja CSS única y ausencia de overflow global.

Las pruebas respetan el DOM de cada motor: Brain expone role slider explícito; Base UI utiliza inputs HTML type range con rol implícito. Sus límites se leen de min/max nativos. No se añaden roles ni controles falsos para hacer coincidir las pruebas. Las regresiones React se repitieron después de corregir esa selección del DOM en la simulación. El caso disabled verifica el input nativo deshabilitado, que no puede recibir foco ni cambiar interactivamente; no despacha manualmente un KeyboardEvent al input bloqueado, pues eso eludiría la barrera del navegador. No se modificaron los componentes.

## Accesibilidad y revisión manual

Cuatro auditorías axe-core 4.11.1 sobre la composición completa, Angular/React en escritorio/móvil. Se publican infracciones y comprobaciones incompletas; no es certificación WCAG ni prueba con lectores de pantalla.

Se verificó entrada real del navegador en móvil emulado 390x844: tras enfocar el extremo inferior, Right cambió [20,60] a [25,60]; arrastrarlo a la derecha cambió a [35,60], en Angular y React. Es arrastre de puntero bajo emulación móvil, no prueba de hardware táctil físico.

Modern Web Guidance se consultó para nombres, teclado y verificación técnica. Se mantienen los controles y recetas oficiales solicitados; no se usa una guía de diseño para reemplazarlos por otro slider ni escribir handlers propios.

## Contratos y diferencias oficiales

Intervalo: min 0, max 100, step 5, distancia mínima de dos pasos. Angular usa minStepsBetweenThumbs y preventStepOverThumb; React usa minStepsBetweenValues. No se afirma equivalencia de todas sus reglas de cruce. Los métodos de teclado, interacción y geometría dinámica son originales.

Vertical: valor inicial 40, paso 10 y altura de composición mediante utilidades centrales. Inversión horizontal: Brain expone inverted; React usa DirectionProvider direction rtl oficial y localizado. No se afirma una prop inverted compartida, ni equivalencia de RTL con inversión para todo caso vertical o todo el catálogo.

Guardar captura los tres valores y una nota en un snapshot local. Restablecer recupera valores iniciales, conserva la nota nativa input text y borra ese snapshot. Bloquear impide interacción, pero no evita actualizaciones externas del consumidor. No equivale a readonly, persistencia de servidor o envío a Tenant.

## CSS, tamaños y límites

Una sola fuente de diseño packages/styles/central.css y una sola hoja generada assets/ui.css. Sin CSS/SCSS por página ni estilos inline propios; se conserva el posicionamiento dinámico del motor oficial. Cero Bootstrap. No se modificó central.css en este lote: las utilidades ya existían.

Presupuestos gzip CSS 85000, consumidor Angular 500000 y React 600000 bytes. Los tamaños no miden tiempos de carga. Se conservan fixtures históricas SSR/hidratación, sin afirmar cobertura exhaustiva del nuevo lote en todos los navegadores. Permanece la limitación documentada de pestañas paginadas Angular ante botones nativos disabled; no se cambió ese motor.

La publicación contiene documentación y ejemplos sintéticos; excluye pilotos, fuentes y snapshots Tenant. Sin publicación npm ni aceptación con servicios reales.

## Frontera Tenant

Cero escrituras de esta entrega. Se compararon en solo lectura HEAD, estado Git y cantidad de archivos con el inicio, conservando los cambios preexistentes. El resultado y cualquier concurrencia quedan en validation.json. No se certifica igualdad byte a byte del árbol Tenant: no se realizó un hash integral en esta entrega.
