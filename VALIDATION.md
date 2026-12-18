# Validación de 0.16.0-alpha.1

## Compilación y contratos

npm run verify construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR y 38 pruebas Node. Baseline real 0.15.0-alpha.1: sin exports eliminados; contratos negativos conservados.

## Navegador

159 casos por framework en escritorio (1280 px) y móvil (390 px): 636 ejecuciones. Los 16 casos nuevos por framework cubren Attachment (IDs/slots, abrir frente a quitar, estados/tamaños/orientación y shimmer, bloqueo/restauración, scroll móvil), Bubble (variantes, alineación/reacción, botón expandible y disabled), Message (slots/alineaciones, texto multilínea, bloqueo del borrador y reset), Marker (variantes, enlace y botón con disabled).

Cuatro auditorías axe-core 4.11.1 con sus comprobaciones incompletas publicadas en validation.json. No certifican WCAG ni cobertura exhaustiva de temas, lectores, movimiento o navegadores. Se mantienen las fixtures anteriores de SSR/hidratación; no se afirma cobertura SSR exhaustiva de estas cuatro familias ni aceptación con servicios reales de Tenant.

## Fuentes, CSS y alcance

Attachment, Bubble, Message y Marker provienen de Spartan Helm y shadcn Base Nova públicos MIT. Originales, licencias y hashes archivados. No se reescriben sus motores, métodos ni clases; namespace e imports adaptados. La semántica y el estado de botones, enlaces, formularios, reacciones y role=log se componen en los ejemplos consumidores.

Tailwind y CLI 4.3.3 exactos; un central.css genera ui.css. Cero Bootstrap, sin CSS/SCSS por página ni dependencias nuevas. Se incorporan shimmer/scroll-fade originales del preset Brain, con propiedades, keyframes y reduced-motion. La extracción estática antes del linker para Scroll Area/Brain OTP se conserva como requisito de consumidores Angular externos; geometría dinámica original en runtime.

Attachment presenta estados, no transfiere archivos. Bubble/Message presentan contenido, no ofrecen mensajería ni persistencia. Marker separator es una variante visual, no un rol ARIA inventado. El borrado/restauración y el envío de los ejemplos afectan solo arrays sintéticos locales. Sin fuentes, pilotos, snapshots, servicios ni dependencias Tenant; sin publicación npm ni código Pro.

Medidas gzip y auditoría npm reales en validation.json. Presupuestos del catálogo completo: CSS 74000 B, Angular 430000 B y React 430000 B; no representan tiempos de carga ni tamaños aislados. La comparación de Tenant se publica resumida, preservando cambios concurrentes. Cero escrituras de este lote en Tenant.
