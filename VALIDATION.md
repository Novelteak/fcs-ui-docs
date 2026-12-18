# Validación de 0.17.0-alpha.1

## Compilación y contratos

npm run verify construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento entre frameworks, smoke SSR y 38 pruebas Node. Comparación de exports con el baseline real 0.16.0-alpha.1; sin APIs eliminadas. Contratos negativos conservados.

## Navegador

183 casos por framework en escritorio (1280 px) y móvil (390 px): 732 ejecuciones. Los 24 nuevos cubren Code Block (texto, línea vacía, startLine, copia/rechazo, disabled, numeración, ajuste y diferencias); Trace (apertura/cierre, control externo, error, disabled y enlace); Message Scroller (extremos, salto por ID, append y conservación de ancla al prepend); Questionnaire (tipos radio/checkbox/text, disabled, required, exclusividad, selección múltiple, anterior, omitir, envío inválido, FormData, reset y control externo); composición con CSS único y sin overflow global.

Cuatro auditorías axe-core 4.11.1 sin infracciones automáticas; comprobaciones incompletas publicadas en validation.json. No equivalen a certificación WCAG ni cobertura exhaustiva de navegadores, lectores o temas. Se conservan las fixtures previas SSR/hidratación; no se afirma una matriz SSR exhaustiva para estas familias ni aceptación con servicios Tenant.

Interacciones manuales de navegador: portapapeles real, atajo numérico del cuestionario, avance por teclado, selección múltiple, envío mediante FormData, reset y Trace mediante Enter. Los reportes indican el framework comprobado y su alcance.

## Fuentes, CSS y límites

Code Block, Trace, Message Scroller y Questionnaire oficiales de Spartan Helm/Brain y shadcn Base Nova públicos MIT. React incorpora @shadcn/react 0.3.1 exacto. Originales, registros, licencias y hashes archivados. Métodos, motores, props y clases originales conservados; imports y namespace adaptados. El display:contents estático del Provider Angular pasa al CSS central; contadores y geometría dinámica de spacers se conservan.

Tailwind/CLI 4.3.3 exactos; un central.css genera un ui.css. Cero Bootstrap y ningún CSS/SCSS por página. La extracción estática previa al linker para Scroll Area y Brain OTP sigue siendo requisito de consumidores Angular externos. El motor input-otp React mantiene su adaptación estática anterior.

Code Block presenta texto plano seguro y diferencias, sin resaltado de sintaxis instalado. Trace presenta estados, sin ejecutar procesos. Message Scroller no implementa chat ni transporte. Questionnaire usa formularios y validación oficiales; el consumidor respeta la cancelación del envío inválido y conserva nombres/valores repetidos en FormData. Los ejemplos no realizan guardado ni peticiones de red.

Medidas gzip y auditoría npm reales en validation.json. Presupuestos del catálogo completo: CSS 85000 B, Angular 465000 B, React 465000 B; no son tamaños aislados ni tiempos de carga. Publicación filtrada de documentación y ejemplos sintéticos. Sin fuentes/pilotos/snapshots/servicios Tenant, sin código Pro ni publicación npm. Cero escrituras de este trabajo en Tenant; comparación de HEAD, estado y hashes conservada.
