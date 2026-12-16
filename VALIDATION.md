# Validación de 0.8.0-alpha.1

## Compilación y contratos

`npm run verify` termina correctamente: cuatro paquetes, Angular AOT/APF, declaraciones React, instalación de tarballs en consumidores independientes, aislamiento entre frameworks y 38 pruebas Node. Sin exports eliminados frente al snapshot real de 0.7.0-alpha.1. Se conservan las pruebas de tipos negativos de ambos adaptadores.

## Navegador

44 casos Angular y 44 React, ejecutados en escritorio (999 px) y móvil (390 px): 176 ejecuciones, cero fallos. Incluyen selección y límites de calendario, fecha/rango y contención de ambos meses del popover, reset y disabled, búsqueda Command, opción bloqueada, modal/Escape/retorno de foco, borrador del Sheet y cancelar/guardar, avisos con acción y cierre. También se conserva la regresión de los componentes anteriores.

Cuatro auditorías axe-core 4.11.1 de la composición completa, ambos frameworks en escritorio/móvil: cero infracciones automáticas con los componentes estabilizados. Se registran resultados incompletos de contraste y dos referencias ARIA de Angular para revisión manual; no es certificación WCAG. Una primera captura durante la transición de entrada produjo contraste transitorio; la comprobación se repitió al estabilizarse el componente.

Fixture de SSR/hidratación Angular: mismo ID, DOM retenido e interacción correcta. React conserva el smoke SSR y la regresión de hidratación de la fixture anterior. No se presenta como prueba SSR exhaustiva de las cinco familias nuevas.

## CSS y dependencias

Tailwind y compilador exactamente 4.3.3. Una hoja ui.css; reglas estáticas de Angular centralizadas; cero reglas de estilo activas inyectadas en la documentación revisada. Los motores conservan variables dinámicas de geometría. Sin Bootstrap en el lockfile.

npm audit: cero avisos tras parches compatibles Angular 21.2.27, Babel 7.29.20 y esbuild 0.28.2. Los calendarios usan Date local; las diferencias de contrato del rango se documentan por framework.

Presupuestos gzip: CSS 43000 B, Angular 310000 B, React 305000 B. Medidos: CSS 40186 B, consumidor Angular 256436 B y React 279316 B. Estos consumidores incluyen el catálogo completo; no son medidas de carga ni de un componente aislado.

## Alcance

Ejemplos sintéticos, sin persistencia ni API. Tenant no se modifica. No se valida integración productiva, navegadores distintos al motor probado, lectores de pantalla ni componentes Pro. Los tarballs se prueban localmente, sin publicación npm.

El CSS estructural se ordena de forma estable. Dos builds consecutivos producen los mismos hashes de central.css y ui.css; el conjunto de reglas coincide con el de la validación visual.
