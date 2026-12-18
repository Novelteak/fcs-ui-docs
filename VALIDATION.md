# Validación de 0.20.0-alpha.1

## Compilación y contratos

`npm run verify` construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento entre frameworks, smoke SSR y 38 pruebas Node. Comparación con el baseline real 0.19.0-alpha.1: ninguna API eliminada. Angular añade FcsTabsPaginatedList (638 exports); React mantiene 440 exports y reutiliza las APIs oficiales existentes. Sin dependencias nuevas. Tailwind y CLI fijados en 4.3.3.

## Navegador

238 casos por framework en escritorio (1280 px) y móvil (390 px): 952 ejecuciones. Los 12 nuevos cubren treinta triggers y panel inicial; foco manual sin activación; selección por click y ARIA; activación automática; contrato disabled específico de cada motor; Home/End; borrador persistente y valor controlado; orientación vertical; treinta registros completos con scroll nativo y máscara; Shimmer estático/restaurado; ancho del contenedor y CSS único; adaptadores oficiales de overflow (paginador o scrollbar).

Las pruebas aceptan y verifican el comportamiento actual del original, incluidas sus limitaciones; pasar no significa que la limitación descrita abajo esté resuelta. Las regresiones iniciales identificaron una expectativa incorrecta sobre disabled en la lista paginada Angular y el orientation consumido sin reenvío al motor en el wrapper shadcn React. Se conserva el motor Angular y se documenta el límite; el generador React reenvía la prop orientation ya declarada al Root Base UI, que configura foco vertical y ARIA originales. No se reescriben motores.

Cuatro auditorías axe-core 4.11.1 sobre la composición del lote, Angular/React en escritorio y móvil. Sin infracciones automáticas; comprobaciones incompletas indicadas en validation.json. No equivale a certificación WCAG, a validación de todos los estados, navegadores, temas o lectores de pantalla.

Comprobaciones manuales: activación manual Angular con Enter; React con Space; End enfoca la última pestaña y desplaza el viewport horizontal React sin activar en manual. Movimiento reducido emulado en ambos frameworks: Shimmer sin animación ni imagen de fondo y texto conservado. En móvil la composición ocupa 326 px dentro de una página de 390 px, sin overflow global. Las fixtures históricas SSR/hidratación se conservan; no constituyen cobertura exhaustiva de las incorporaciones.

## Fuentes y CSS central

FcsTabsPaginatedList procede de Spartan Helm, commit bbdfe3c28a5cf187c135bd41b27354355f739848, libs/helm/tabs/src/lib/hlm-tabs-paginated-list.ts. Se incorporan el archivo original y su adaptación reproducible de namespace/imports al generador. Hereda BrnTabsPaginatedList 1.11.3; no se cambia su código ni sus clases visuales. FCS_TABS_IMPORTS publica el componente adicional. La fuente y los hashes están en provenance.json.

React compone Tabs, TabsList, TabsTrigger, TabsContent, ScrollArea y ScrollBar de las fuentes oficiales shadcn/Base Nova existentes, sobre Base UI 1.9.0. El adaptador Tabs reenvía orientation al Root: la fuente congelada consumía esa prop solo para data-orientation visual. Este ajuste mínimo se registra en provenance.json; no cambia el motor ni las recetas. No se presenta una API paginada equivalente inexistente. Los ejemplos solo gestionan selección, modo y borrador del consumidor.

Scroll Fade y Shimmer ya procedían de @spartan-ng/brain/hlm-tailwind-preset.css; este lote documenta y ejercita esas utilidades compartidas en ambos frameworks. Se conservan @property, keyframes, fallback @supports y prefers-reduced-motion originales. No se añaden wrappers, listeners de scroll ni animaciones propias.

Una sola fuente de diseño: packages/styles/central.css. Una sola hoja generada: assets/ui.css. Sin CSS/SCSS por página y cero Bootstrap. La geometría dinámica de los motores oficiales se conserva. El navegador comprueba una única hoja activa y ninguna regla activa inyectada.

## Diferencias y límites oficiales

La lista normal Spartan omite disabled al navegar. La lista paginada Brain 1.11.3 usa skipPredicate(() => false), pero sus triggers son botones nativos disabled: ArrowRight desde la sección 03 intenta enfocar 04, el navegador lo impide y el foco permanece en 03. Repetir ArrowRight no avanza porque el motor se sincroniza con el foco real. End o seleccionar otra sección con puntero permite continuar. Se conserva esta limitación del original; no se declara resuelta ni lista para cualquier escenario de producción.

Los botones de paginación Helm llevan aria-hidden y tabindex=-1 en la fuente oficial; el teclado navega con los triggers. Se conserva también la limitación documentada por Spartan relativa al padding y cálculo de extremos. React no incorpora esas flechas: usa scrollbar y navegación por teclado oficiales; un cambio programático de selección no promete desplazamiento automático. Base UI permite enfocar un tab aria-disabled pero bloquea su activación.

Scroll Fade depende de soporte de scroll timeline para el desvanecimiento dinámico; sin él conserva el fallback estático del preset. Shimmer es una muestra visual, sin petición de red ni progreso real. No se publica en npm ni se afirma aceptación con servicios Tenant.

## Entrega y frontera

Los presupuestos gzip se comprueban con cada build: CSS 85000 bytes, consumidor Angular 500000 y React 600000. Las métricas reales, exportaciones y resultados están en validation.json. La auditoría npm registra su alcance y resultado en la evidencia de esta versión.

La exportación pública contiene documentación y datos sintéticos de la biblioteca, licencias, procedencia y resultados filtrados. No contiene fuentes, pilotos, snapshots privados, tarballs ni servicios Tenant. Se compara Tenant en solo lectura al inicio y al final; cualquier cambio concurrente se conserva y se informa sin atribuirlo a esta entrega.

En esta ejecución el HEAD de Tenant se mantuvo, pero cambiaron estado, cantidad y hash de archivos durante el trabajo. La revisión detectó archivos nuevos de otra tarea fuera de esta biblioteca; se conservaron íntegros. Esta entrega realizó cero escrituras en Tenant. Los snapshots privados no se publican.
