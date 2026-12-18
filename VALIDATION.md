# Validación de 0.12.0-alpha.1

## Compilación y contratos

`npm run verify`: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR y 38 pruebas Node. Comparación frente al snapshot real de 0.11.0-alpha.1: sin exports públicos eliminados. Se conservan los tipos negativos de ambos adaptadores.

## Navegador

92 casos por framework, en escritorio de 1280 px y móvil de 390 px: 368 ejecuciones. Las doce pruebas nuevas por framework comprueban cierre/restauración y variante de Alert; envío, controles nativos, tamaño, borrador y reset de Card; seis variantes y enlace de Badge; recuperación de resultados y búsqueda nativa con Empty; acciones, disabled, lista y enlace de Item; nombre accesible, bloqueo, aria-busy y ciclo de carga de Spinner.

La revisión de ejemplos conserva botones e inputs nativos y enlaces con href real. El separador oficial de Item se coloca fuera de la lista ARIA; no se reescribe su implementación. Los componentes de presentación no incorporan motores nuevos de consulta o persistencia.

Auditorías axe-core 4.11.1 en ambos frameworks y tamaños. Los resultados exactos, incluidos checks incompletos, quedan en validation.json. No es certificación WCAG ni cobertura exhaustiva de estados, temas, navegadores o lectores de pantalla. Se conservan las fixtures anteriores de SSR/hidratación; no se declara cobertura SSR exhaustiva de las seis familias nuevas.

## CSS, dependencias y tamaño

Tailwind y CLI exactamente 4.3.3. Un central.css genera ui.css; sin CSS/SCSS por página. Una sola hoja activa en las composiciones revisadas. Los motores conservan sus variables dinámicas de geometría; Scroll Area Angular mantiene la extracción de CSS documentada en 0.11.0.

Sin nuevas dependencias. El helper común de iconos conserva el role=status explícito y aria-label del Spinner SVG oficial; los demás iconos continúan ocultos como decoración. Se mantienen fuentes, licencias y hashes de Spartan y shadcn Base Nova. Cero Bootstrap en lockfile. Auditoría npm y tamaños reales registrados con esta entrega.

Presupuestos gzip para el catálogo completo: CSS 56000 B, Angular 355000 B, React 345000 B. No representan tiempos de carga ni tamaños de componentes aislados. Los assets conservan hash de contenido en su URL.

## Alcance

Aliases FcsHelmAlert/FcsHelmCard/FcsHelmBadge/FcsHelmSpinner y AlertBox/CardPanel/BadgeTag/LoadingSpinner evitan reemplazar las APIs anteriores. El consumidor controla visibilidad, formulario, búsqueda y carga de los ejemplos; no hay operaciones reales.

Código privado; sitio público solo con documentación, ejemplos sintéticos, bundles y procedencia. Sin componentes Pro ni publicación npm. Cero escrituras de este lote en Tenant y cero dependencias de sus fuentes en el build publicado. Los cambios concurrentes detectados en Tenant, si los hay, se preservan y se indican en validation.json; no se incluyen en estos repositorios.
