# Validación de 0.13.0-alpha.1

## Compilación y contratos

`npm run verify` construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR y 38 pruebas Node. Sin exports eliminados frente al snapshot real de 0.12.0-alpha.1. Tipos negativos conservados. Los metadatos y tokens usan la versión real del workspace.

## Navegador

108 casos por framework en escritorio (1280 px) y móvil (390 px): 432 ejecuciones. Las dieciséis pruebas nuevas por framework cubren entrada/finalización, pegado, patrón, valor externo, reset y disabled de OTP; distribución, teclado/límites, bloqueo y borrador/orientación de Resizable; botones/límites y flechas/contenido del Carousel; geometría/nombre de Aspect Ratio; eventos/disabled y orientación de Button Group; elementos nativos y acción/descripción de Kbd.

Comprobaciones nativas adicionales: arrastre del separador en ambos frameworks; entrada OTP; Enter/Espacio sobre el botón acompañado por Kbd. El motor Angular se inicializa con el ciclo de render de TestBed antes de probar el carrusel. La configuración eventsThrottleTime=0 del ejemplo registra cada selección; el passthrough público conserva default 100 del wrapper oficial.

El handle Resizable Angular mantiene la implementación oficial y requiere que el consumidor vincule aria-valuenow/min/max/controls al layout. Los ejemplos y la documentación lo incluyen. Cuatro auditorías axe-core 4.11.1 y sus checks incompletos quedan registrados en validation.json. No es certificación WCAG ni cobertura exhaustiva de temas, estados, lectores o navegadores.

Se conservan las fixtures anteriores de SSR/hidratación. No se declara cobertura SSR exhaustiva de las seis familias nuevas ni aceptación con servicios reales.

## CSS y dependencias

Tailwind y CLI 4.3.3 exactos; un central.css genera ui.css. Cero Bootstrap. Los ejemplos no agregan CSS/SCSS por pantalla. Se conserva geometría dinámica original: proporción, ancho, flex, transformaciones, selección y cursores durante interacción.

React incorpora input-otp 1.5.0 con ocho reglas/defaults estáticos trasladados al CSS central y la rama de inyección vacía. Métodos, efectos previos al guard, eventos y fallback noscript permanecen originales. Con JavaScript habilitado no se agregan reglas estáticas de OTP. Original, licencia y hashes archivados. Angular extrae los defaults de Brain OTP antes del linker; otros consumidores Angular deben aplicar este paso junto con la extracción ya documentada de Scroll Area. No se publica un motor OTP alternativo.

input-otp 1.5.0, react-resizable-panels 4.27.5, embla-carousel/react/reactive-utils 8.6.0 y embla-carousel-angular 21.0.0 fijados. Angular no se actualiza a 22. Las licencias y diferencias de unidades de paneles están documentadas. Auditoría npm y medidas gzip reales en validation.json; presupuestos del catálogo completo: CSS 59000 B, Angular 385000 B, React 390000 B. No son tiempos de carga ni tamaños aislados. Assets con hash de contenido.

## Alcance y Tenant

Fuentes de biblioteca privadas. La web pública solo contiene documentación, ejemplos sintéticos, bundles y procedencia. Sin pilotos, fuentes, snapshots ni servicios de Tenant; sin componentes Pro ni publicación npm. Cero escrituras de este lote en Tenant. La comparación de su estado se publica resumida, preservando cualquier cambio concurrente y excluyéndolo de estos repositorios.
