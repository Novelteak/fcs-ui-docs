# Validación de 0.18.0-alpha.1

## Compilación y contratos

npm run verify construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento entre frameworks, smoke SSR y 38 pruebas Node. Comparación de exports con el baseline real 0.17.0-alpha.1; ninguna API eliminada. Contratos negativos conservados.

## Navegador

203 casos por framework en escritorio (1280 px) y móvil (390 px): 812 ejecuciones. Los 20 nuevos cubren barras, líneas, áreas y dispersión SVG; seis valores/puntos; etiquetas y foco; tabla alternativa con Mes/Plan/Real, captions e IDs; cambio de serie y período; actualización sintética; vacío/restauración; visibilidad de tablas; disabled/reset; tooltip por teclado en barras/líneas; paleta compartida; composición de cuatro gráficos; ajuste móvil y CSS único sin hojas activas inyectadas.

Cuatro auditorías axe-core 4.11.1 sin infracciones automáticas. Sus comprobaciones incompletas se publican en validation.json. No certifican WCAG ni una matriz exhaustiva de navegadores, lectores o temas. Se conservan las fixtures anteriores de SSR/hidratación; el smoke SSR no cubre exhaustivamente estos gráficos ni aceptación con servicios reales.

Interacciones manuales: tooltip con flechas, select nativo para serie/período, actualización, vacío y reset, además de resize entre 1280 y 390 px. En Recharts 3.8.0, el ejemplo de dispersión conserva tooltip por puntero; no se afirma tooltip por teclado para ese tipo. La tabla alternativa conserva todos los valores en ambos frameworks.

## Fuentes y CSS

Spartan Helm Chart MIT fijado en bbdfe3c28a5cf187c135bd41b27354355f739848, con TanStack Angular Charts y Charts 0.16.0 coincidentes con sus ejemplos oficiales. shadcn Base Nova Chart público MIT con Recharts 3.8.0 indicado por su registro. Originales, registros, licencias y hashes archivados. Métodos y motores sin reescritura; imports/namespace adaptados. Las variables visuales estáticas del host Helm pasan al CSS central.

Tailwind/CLI 4.3.3 exactos; un central.css genera un ui.css. Paleta Neutral del registro oficial, con --chart-1…5 y --color-plan/real globales. ChartConfig de los ejemplos contiene solo etiquetas, por lo que ChartStyle oficial retorna null: no añade otra hoja. La API original de colores/theme se conserva, pero activarla en runtime generaría el style opcional oficial y queda fuera del contrato de CSS único. La geometría SVG y el posicionamiento dinámico de tooltip/contenedores responsivos permanecen en los motores.

La extracción estática previa al linker de Scroll Area/Brain OTP sigue siendo requisito de consumidores Angular externos; input-otp React conserva su adaptación estática anterior.

## Alcance y tamaños

Las series son datos sintéticos, sin operaciones ni servicios Tenant. Las APIs de TanStack y Recharts son propias de cada framework; no se promete equivalencia exacta entre motores. Sin código Pro ni publicación npm. Solo documentación y ejemplos sintéticos pasan al repositorio público.

Medidas gzip y auditoría npm reales en validation.json. Presupuestos del catálogo completo: CSS 85000 B, Angular 500000 B, React 600000 B; no representan tamaños individuales ni tiempos de carga. La incorporación de Recharts aumenta el bundle agregado React; los consumidores conservan imports ESM y tree shaking. Snapshot de HEAD, estado, archivos y hash de Tenant comparado antes/después: cero escrituras de este trabajo.
