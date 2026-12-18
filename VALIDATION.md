# Validación de 0.22.0-alpha.1

## Compilación y contratos

`npm run verify` construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento entre frameworks, smoke SSR y 38 pruebas Node. Ninguna API eliminada frente al baseline real 0.21.0-alpha.1. Contratos/styles/Angular/React conservan 32/2/642/440 exports: este lote amplía variantes y composiciones oficiales existentes, sin presentar familias nuevas. Sin dependencias nuevas. Tailwind y CLI permanecen fijados en 4.3.3.

## Regresión renderizada

276 casos por framework en escritorio (1280 px) y móvil (390 px): 1104 ejecuciones. Los 20 nuevos cubren cuatro bordes de Sheet y cuatro direcciones de Drawer; geometría visible dentro del viewport; tipos reales input text/textarea; cancelar, guardar y persistir borradores; Escape y retorno de foco; disparadores disabled; ficha principal persistente; Alert Dialog hijo con nombre y rol; cancelar hijo conservando padre y foco; confirmar sin cerrar padre; cierre por Escape en orden hijo/padre; composición con dos select nativos y una sola hoja activa.

La simulación enfoca el disparador antes de hacer click: HTMLElement.click() por sí solo no reproduce el enfoque de un click nativo y produciría una expectativa incorrecta al comprobar restoreFocus de CDK. Las interacciones manuales confirman el mismo retorno en el navegador real. Se espera el final de las animaciones oficiales antes de verificar desmontaje y foco.

## Revisión manual y accesibilidad

Cuatro auditorías axe-core 4.11.1 de las composiciones cerradas Angular/React en escritorio y móvil. Los resultados finales y comprobaciones incompletas se publican en validation.json. No se presentan como auditorías exhaustivas de todos los diálogos abiertos ni como certificación WCAG.

Los estados abiertos se verifican con pruebas renderizadas y revisión manual. Angular: el hijo tiene role alertdialog, enfoca Volver a la ficha y Escape cierra solo el hijo; tras la animación el foco vuelve a Revisar guardado y el padre permanece. React móvil: Tab desde el último botón vuelve al primero dentro del hijo; cancelar devuelve el foco al disparador y mantiene el input del padre.

Backdrop del Sheet móvil: ambos frameworks cierran sin guardar y conservan el borrador al reabrir. Panel derecho observado con viewport 390 px, borde izquierdo 97.5 y derecho 390. Drawer inferior móvil: arrastrar el handle oficial cierra el panel en ambos frameworks; se espera su desmontaje tras la animación. Esto no certifica todas las direcciones de gesto, snapPoints, dispositivos o lectores.

## Fuentes y diseño central

Sheet, Drawer, Dialog y Alert Dialog proceden de las fuentes oficiales Spartan Helm/Brain y shadcn/Base UI ya instaladas. Se conservan vendor, generador, licencias y hashes. No hay cambios en métodos o clases de esos componentes en este lote: los estados, valores y snapshots de guardado son del consumidor del ejemplo.

Angular usa FCS_SHEET_IMPORTS, FCS_DRAWER_IMPORTS, FcsHelmDialogImports y FCS_ALERT_DIALOG_IMPORTS; los aliases de Dialog son los de Helm oficiales. side vive en Sheet y direction en Drawer. React usa side en SheetContent y swipeDirection en Drawer; top/bottom se corresponden con up/down. Se utiliza showSwipeHandle, sin escribir listeners de gestos propios.

El Alert Dialog se compone dentro del diálogo principal. Confirmar guarda localmente y cierra solo el hijo; cancelar no guarda. Cerrar la ficha sincroniza el estado del hijo. Escape, overlays, foco, scroll y restauración pertenecen al motor oficial de cada framework. Se conservan input text, textarea y select HTML reales.

Una sola fuente de diseño: packages/styles/central.css. Una sola hoja generada: assets/ui.css. Sin CSS/SCSS por página, estilos inline propios ni Bootstrap. Se conserva la geometría dinámica de los motores. Las clases de composición usan las utilidades centrales existentes, sin recetas visuales nuevas.

## Límites y entrega

No se fuerza una API común de gestos o snapPoints, ni se certifica una matriz de drawers anidados. Se mantienen las limitaciones anteriores documentadas, incluida la lista paginada Angular ante un trigger nativo disabled. Se conservan las fixtures históricas SSR/hidratación; el smoke SSR no equivale a validación exhaustiva de modales abiertos o hidratación de cada variante.

Presupuestos gzip: CSS 85000 bytes, consumidor Angular 500000 y React 600000. Las métricas, API, auditoría npm, pruebas y alcance se registran en validation.json. No mide tiempos de carga ni declara aceptación de Tenant.

La publicación contiene documentación, ejemplos sintéticos y runtime de la biblioteca. Excluye fuentes, pilotos, snapshots y tarballs de Tenant. Se compara Tenant en solo lectura al inicio y al final; cualquier cambio concurrente se conserva. No se publica en npm ni se modifica Tenant o sus dependencias.

## Frontera de Tenant

Cero escrituras de esta entrega en Tenant. HEAD, estado Git y cantidad de archivos coinciden con el inventario inicial; se conserva el trabajo preexistente. No se pudo repetir el hash integral: el sistema devolvió EPERM al leer una imagen existente, incluso en la comprobación elevada. No se cambiaron permisos ni archivos para resolverlo.
