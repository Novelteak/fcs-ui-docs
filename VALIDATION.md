# Validación de 0.10.0-alpha.1

## Compilación y contratos

`npm run verify` termina correctamente: cuatro paquetes, Angular AOT/APF, declaraciones React, consumidores independientes instalados desde tarballs, aislamiento de frameworks y 38 pruebas Node. Sin exports eliminados frente al snapshot real de 0.9.0-alpha.1. Se conservan los tipos negativos de ambos adaptadores.

## Navegador

68 casos por framework, Angular y React en escritorio (1280 px) y móvil (390 px): 272 ejecuciones, cero fallos. Las doce pruebas nuevas por framework comprueban menú contextual por clic derecho, disabled, submenú, checkbox, Escape y alternativa por botón; Hover Card con información complementaria; Collapsible con borrador y control externo; Toggle, grupos único/múltiple, reset/disabled y Breadcrumb con enlaces reales y página actual.

Hover Card de React se comprueba por hover en la suite y por Tab real en el navegador. La prueba inicial de foco programático tras usar el ratón se sustituyó por la comprobación del hover; no se alteró el motor. El botón de acciones se comprobó con Enter/Escape reales. Los atajos de menú contextual no se prometen como equivalentes entre sistemas; el botón ofrece el acceso por teclado y táctil.

Cuatro auditorías axe-core 4.11.1 de las composiciones cerradas y estables: cero infracciones automáticas. Permanecen comprobaciones incompletas de contraste. No es certificación WCAG ni una matriz exhaustiva de todos los estados abiertos, temas o lectores de pantalla.

La fixture anterior de SSR/hidratación Angular conserva ID, DOM e interacción. React conserva su smoke SSR y regresión de hidratación anterior. No se presenta como cobertura SSR exhaustiva de las seis familias nuevas.

## CSS, dependencias y tamaño

Tailwind y CLI exactamente 4.3.3. Un central.css genera ui.css. Sin CSS/SCSS por página ni reglas activas inyectadas en las composiciones revisadas. Los motores conservan variables dinámicas de geometría. Los assets mantienen hash de contenido en su URL.

Angular Router 21.2.27 se añade por RouterLink del Breadcrumb oficial; se configura Router y base URL en los consumidores. No se añaden dependencias a Tenant. npm audit: cero avisos al verificar esta entrega. Cero Bootstrap en el lockfile.

Gzip medido en consumidores de catálogo completo: CSS 44108 B, Angular 296199 B, React 298475 B. Presupuestos 48000, 320000 y 325000 B respectivamente. No son tiempos de carga ni medidas de un componente aislado.

## Procedencia y alcance

Spartan Brain/Helm/CDK y shadcn/Base UI oficiales. Las seis familias nuevas conservan métodos, eventos, props y clases originales; adaptación de imports y namespaces. BreadcrumbEntry React es alias del BreadcrumbItem oficial para conservar el tipo público anterior. Angular expone el alias link de RouterLink. Las APIs previas de navegación permanecen disponibles.

Ejemplos sintéticos, sin persistencia ni servicios de Tenant. Sin aceptación productiva, componentes Pro, publicación npm o validación en otros motores de navegador. Código privado; el sitio público contiene únicamente documentación, ejemplos sintéticos, bundles y procedencia.

## Límite de Tenant

Este lote no escribe en Tenant y la compilación publicada no depende de sus fuentes. Durante la ejecución se detectaron cambios concurrentes en ese directorio: el HEAD permaneció igual, pero variaron el estado de trabajo y el hash global. Se conservaron sin revertir ni incluirlos en los repositorios de biblioteca/documentación. No se afirma que el directorio completo permaneciera idéntico.
