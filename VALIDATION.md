# Validación de 0.9.0-alpha.1

## Compilación y contratos

`npm run verify` termina correctamente: cuatro paquetes, Angular AOT/APF, declaraciones React, instalación de tarballs en consumidores independientes, aislamiento de frameworks y 38 pruebas Node. Sin exports eliminados frente al snapshot real de 0.8.0-alpha.1. Se conservan las pruebas de tipos negativos de ambos adaptadores.

## Navegador

56 casos Angular y 56 React, ejecutados en escritorio (1280 px) y móvil (390 px): 224 ejecuciones, cero fallos. Las doce pruebas nuevas por framework comprueban confirmación/cancelación/Escape sin confirmar, foco, slider con flechas/Home/End, rango, reset/disabled, progreso determinado/indeterminado, skeleton con busy, imagen/fallback/restauración y orientación de separadores. Se conserva la regresión anterior. Angular comprueba además que el indicador quede en la pista y que la animación indeterminada sea la oficial.

Cuatro auditorías axe-core 4.11.1 de la composición, ambos frameworks en escritorio/móvil: cero infracciones automáticas. Permanecen comprobaciones incompletas de contraste y, en Angular, aria-prohibited-attr y aria-valid-attr-value. No es certificación WCAG, ni una auditoría exhaustiva de todos los estados abiertos.

La fixture previa de SSR/hidratación Angular conserva ID, DOM y funcionamiento; React conserva su smoke SSR y prueba de hidratación. No se presenta como una matriz SSR exhaustiva de las seis familias nuevas.

## CSS y dependencias

Tailwind y CLI exactamente 4.3.3. Un único central.css genera ui.css. Sin estilos por página y sin reglas activas de estilo inyectadas en las composiciones revisadas. Los motores oficiales conservan variables dinámicas de geometría.

Sin nuevas dependencias y sin Bootstrap en el lockfile. npm audit: cero avisos al verificar esta entrega. Las recetas Slider se ubican en @layer components para que la utilidad absolute del Helm original gobierne el indicador. La animación indeterminada se copia del preset oficial. Las URLs de los tres assets llevan hash de contenido para evitar usar JS/CSS de publicaciones anteriores en Pages.

Gzip medido en consumidores de catálogo completo: CSS 43001 B; Angular 265613 B; React 290459 B. Presupuestos: 46000, 310000 y 305000 B respectivamente. No son tiempos de carga ni medidas de un componente aislado.

## Adaptaciones y alcance

Spartan Brain/Helm y shadcn/Base UI oficiales. Aliases de Progress, Skeleton y Separator conservan sus APIs nativas anteriores. Slider React añade thumbLabels y lo reenvía a getAriaLabel oficial; no se reescriben el motor ni sus eventos. El contrato disabled de Slider Angular usa data-disabled y tabindex=-1.

Ejemplos sintéticos y acciones locales. Sin aceptación productiva de Tenant, APIs reales, otros motores de navegador, lectores de pantalla ni componentes Pro. Los paquetes siguen privados, con tarballs locales; no se publicaron en npm.
