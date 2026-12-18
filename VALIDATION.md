# Validación de 0.14.0-alpha.1

## Compilación y contratos

npm run verify construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR y 38 pruebas Node. Sin exports eliminados frente al snapshot real de 0.13.0-alpha.1. Tipos negativos conservados. Metadatos y tokens usan la versión real del workspace.

## Navegador

125 casos por framework en escritorio (1280 px) y móvil (390 px): 500 ejecuciones. Los 17 casos nuevos por framework verifican Navigation Menu (enlaces, disabled, Escape/foco), Drawer (borrador input/textarea, cancelación, guardar, Escape/foco), Field (controles nativos, error y descripción, validación/reset), Label (asociación, foco y checkbox), Native Select (optgroup, disabled, valor externo/reset y tamaño), Table (seis columnas, tres filas, caption/footer, selección por ID, acción y desplazamiento móvil sin ocultar columnas).

Comprobaciones nativas adicionales de apertura por Enter y edición/guardado del panel en ambos frameworks. Cuatro auditorías axe-core 4.11.1 sin infracciones automáticas; checks incompletos registrados en validation.json. No es certificación WCAG ni cobertura exhaustiva de temas, estados, lectores o navegadores. Se conservan fixtures anteriores de SSR/hidratación; no se declara cobertura SSR exhaustiva de estas seis familias ni aceptación con servicios reales.

## CSS, dependencias y contratos distintos

Tailwind y CLI 4.3.3 exactos. Un central.css genera ui.css; cero Bootstrap y sin CSS/SCSS por pantalla. Las fuentes oficiales no reescriben métodos ni lógica de estas seis familias; se adaptan namespace/imports. Field/Native Select Angular y React usan aliases para conservar las APIs anteriores. Angular Native Select no expone name/required; React sí acepta props nativas. Navigation Menu React conserva aria-disabled y el foco itinerante oficial de Base UI; Angular usa disabled nativo. Table no implementa ordenación/paginación; esa capacidad permanece en Data Grid. Textarea incorpora su receta Nova oficial al CSS central.

No hay dependencias nuevas. Se mantiene la extracción de CSS estructural antes del linker Angular para Scroll Area y Brain OTP; otros consumidores Angular deben aplicar ese paso. React conserva el motor input-otp con reglas/defaults estáticos extraídos al CSS central, lógica original y fallback noscript. La geometría dinámica original sigue en runtime.

Auditoría npm y medidas gzip reales en validation.json. Presupuestos del catálogo completo: CSS 62000 B, Angular 395000 B y React 395000 B. No son tiempos de carga ni tamaños aislados. Assets con hash de contenido.

## Alcance y Tenant

Fuentes de biblioteca privadas. La web pública solo contiene documentación, ejemplos sintéticos, bundles y procedencia. Sin pilotos, fuentes, snapshots ni servicios de Tenant; sin componentes Pro ni publicación npm. Cero escrituras de este lote en Tenant. La comparación de su estado se publica resumida, preservando cualquier cambio concurrente y excluyéndolo de estos repositorios.
