# Validación de 0.21.0-alpha.1

## Compilación y contratos

`npm run verify` construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento Angular/React, smoke SSR y 38 pruebas Node. Ninguna API eliminada frente al baseline real 0.20.0-alpha.1. Se añaden cuatro reexports Angular: provideFcsCalendarI18n, injectFcsCalendarI18n, FcsCalendarI18nService y el tipo FcsCalendarI18n. Sin dependencias nuevas; Tailwind y CLI permanecen fijados en 4.3.3.

## Navegador

256 casos por framework en escritorio (1280 px) y móvil (390 px): 1024 ejecuciones. Los 18 nuevos cubren semilla múltiple y fechas completas; flechas con foco real y añadir/quitar; mínimo y máximo por motor; fines de semana y feriado disabled; bloqueo y restauración; limpieza externa; idioma con selección persistente y semana iniciada en lunes; navegación por mes y límites; dos grillas de intervalo y extremos iniciales; intervalo entre meses y extremos invertidos; bloqueo en ambos meses; selectores reales de año con cambio y restauración; selección individual; reset de tres selecciones conservando idioma; cuatro grillas completas, ancho móvil y CSS único.

Las primeras comprobaciones detectaron incompatibilidad entre el prefijo adaptado y los selectores de las directivas Brain de cabecera. Se corrigió conservando el tag oficial hlm-select como alias y reutilizando las directivas originales. Las etiquetas se reenvían al botón real del Select Trigger. Los helpers de regresión usan sus nombres accesibles efectivos: el data-slot del botón es compartido con la directiva Button. La muestra de navegación permite años completos 2026/2027, para que cambiar de año no solicite un mes fuera de sus límites; múltiple e intervalo conservan diciembre 2026 a febrero 2027.

Cuatro auditorías axe-core 4.11.1 sobre la composición de este lote: Angular y React en escritorio y móvil. Los resultados finales, infracciones y comprobaciones incompletas se registran en validation.json. Una auditoría automática no certifica WCAG ni cubre todos los temas, estados, lectores o navegadores.

Se verifican además interacciones de teclado y cambios reales de los selectores desde el navegador. Se conservan las fixtures históricas SSR/hidratación; el smoke SSR no constituye una matriz exhaustiva para estos calendarios ni aceptación con servicios Tenant.

## Fuentes oficiales y adaptaciones

FcsCalendar, FcsCalendarMulti y FcsCalendarRange reutilizan Spartan Helm, commit bbdfe3c28a5cf187c135bd41b27354355f739848, y Brain 1.11.3. React utiliza Calendar oficial shadcn/Base Nova sobre DayPicker 10.0.3, con los locales es/enUS de react-day-picker/locale ya instalado, que extienden date-fns e incluyen traducciones ARIA. No se añade un motor de selección, parsing, intervalos o navegación.

Los cuatro reexports Angular son alias directos del proveedor, función de inyección, servicio y tipo i18n de Brain. El ejemplo proporciona la configuración localmente y llama use(); la misma API admite configuración global por el consumidor. El objeto de textos usa Intl.DateTimeFormat, sin un servicio de traducción nuevo. React configura locale por instancia. Las fechas se representan como año-mes-día civil local; no se serializan mediante toISOString ni se convierten a UTC.

La adaptación de namespace conserva hlm-select como alias adicional de FcsHelmSelect. Solo las cabeceras Calendar usan ese tag para que BrnCalendarMonthSelect y BrnCalendarYearSelect apliquen sus selectores oficiales. Los métodos y eventos de Brain permanecen intactos. Se añaden monthAriaLabel/yearAriaLabel a los tres calendarios, y ariaLabel opcional (default null) al Select Trigger, reenviado a su botón real. No se modifica el tipo de control ni su gestión de foco.

La auditoría inicial encontró contraste insuficiente en días adyacentes activos de Angular con opacity-50. La adaptación usa text-muted-foreground de la receta oficial Calendar de shadcn para esos días; se conservan los tokens centrales y las recetas restantes. No se inventan colores ni se ocultan fechas. El wrapper React CalendarDayButton declara un ref y un efecto para enfocar, pero la fuente congelada no pasaba ese ref al Button. El generador reenvía ref={ref}, conservando handlers, clases y efecto originales. Se prueba document.activeElement, no solo el atributo data-focused. React asigna nombres únicos a sus tres navegaciones mediante labels.labelNav de DayPicker; no altera su estructura ni motor. Los originales de vendor permanecen intactos; provenance.json registra fuentes, hashes y cada adaptación.

Una sola fuente de diseño: packages/styles/central.css. Una sola hoja generada: assets/ui.css. Sin CSS/SCSS de página, sin hojas activas inyectadas y cero Bootstrap. La geometría dinámica de motores oficiales sigue permitida.

## Diferencias y límites

Al llegar al máximo de selección múltiple, Brain 1.11.3 y DayPicker 10.0.3 reinician el array con la siguiente fecha. DayPicker usa aria-disabled y un guard para sus botones de navegación, manteniéndolos enfocables; Brain usa disabled nativo. Las pruebas verifican que hacer click en ambos extremos no sale del rango. Las expectativas iniciales sobre un máximo de una versión anterior de DayPicker y sobre disabled nativo se corrigieron contra la implementación instalada. El mínimo controla la deselección interactiva y no impide que el consumidor vacíe el estado externamente. El primer click de intervalo puede dejar endDate vacío en Brain; DayPicker permite un intervalo de longitud cero. Estas diferencias se conservan y se documentan, sin una falsa API equivalente.

Múltiple e individual bloquean fines de semana y 2026-12-25. El intervalo solo aplica sus límites externos, por lo que puede incluir fines de semana. Bloquear selección de fechas no promete bloquear la navegación: se conserva la separación de comportamiento oficial. Cambiar mes, año o idioma no guarda una fecha nueva por sí mismo. Brain rechaza un destino cuyo día enfocado queda bloqueado; la cabecera se restaura.

Se mantiene la limitación de la lista paginada Angular documentada en 0.20: el foco por flechas puede quedar antes de un botón nativo disabled. Este lote no la modifica. No hay publicación npm ni aceptación en Tenant con permisos, servicios o datos reales.

## Entrega y frontera

Presupuestos gzip: CSS 85000 bytes, consumidor Angular 500000 y React 600000. Métricas reales, API, auditoría npm y resultados filtrados en validation.json. La documentación pública contiene ejemplos sintéticos, licencias y procedencia; excluye fuentes, pilotos, snapshots y tarballs de Tenant. Tenant se compara en solo lectura al inicio y al final; cualquier cambio concurrente se conserva y se informa sin atribuirlo a esta entrega.

Durante esta ejecución cambiaron HEAD, estado y hash de Tenant por trabajo concurrente fuera de esta biblioteca. Se conservaron esos cambios íntegramente; esta entrega realizó cero escrituras en Tenant. Los snapshots privados no se publican.
