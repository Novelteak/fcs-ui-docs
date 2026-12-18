# Validación de 0.19.0-alpha.1

## Compilación y contratos

npm run verify construye cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento entre frameworks, smoke SSR y 38 pruebas Node. Comparación con exports del baseline real 0.18.0-alpha.1: ninguna API eliminada. Contratos negativos conservados. No se añaden dependencias; se utilizan CDK 21.2.14 y Base UI 1.9.0 ya instalados.

## Navegador

226 casos por framework en escritorio (1280 px) y móvil (390 px): 904 ejecuciones. Los 23 nuevos cubren HTML Typeset semántico; tabla con cuatro columnas y tres IDs; texto/código literales; append sin remontar nodos ni alterar el ritmo previo; exclusión de componentes; details nativo; enlace real; borde lógico RTL; scroll local; reset; jerarquía tipográfica; contexto y DOM de dirección; input/textarea y disabled; borradores persistentes; flechas LTR/RTL en pestañas con su contrato de disabled por framework; dirección en menús de portal; acciones y disabled; submenú RTL/LTR, Escape y retorno de foco; composición con CSS único y sin overflow global.

Cuatro auditorías axe-core 4.11.1 sin infracciones automáticas, con comprobaciones incompletas publicadas en validation.json. Escritorio auditado en LTR y móvil en RTL, con menús cerrados. No equivale a certificación WCAG, RTL del catálogo completo ni matriz exhaustiva de temas, navegadores o lectores.

Interacciones manuales de navegador: flechas en pestañas y submenú RTL, selección de formato y retorno de foco; input y textarea conservados al cambiar dirección; details con Enter; tabla de cuatro columnas y tres filas en móvil (326 px visibles, 641 px de contenido) sin desbordamiento de la página de 390 px. Los reportes precisan el framework y alcance. Se conservan las fixtures anteriores SSR/hidratación; el smoke SSR no cubre exhaustivamente estas incorporaciones.

## Fuentes y diseño central

Typeset CSS original MIT de shadcn/ui, commit b37b8de86abf8da35698ac8a0249118959330ed6, archivo apps/v4/app/(app)/(typeset)/typeset.css. Se incorpora íntegro en central.css, con su responsive, propiedades lógicas y exclusiones data-slot/data-not-typeset. No se crean presets por página ni otro archivo de diseño activo. font-heading utiliza el font-sans global existente.

Angular incorpora doce directivas y constantes oficiales de Spartan Helm, commit bbdfe3c28a5cf187c135bd41b27354355f739848; namespace e imports locales adaptados. Su array de imports se anota as const para AOT sin alterar el runtime. Las recetas Helm adicionales se muestran en LTR; Typeset comparte su CSS original entre ambos frameworks. React no inventa componentes Typography: utiliza HTML nativo bajo Typeset.

DirectionProvider/useDirection se reexportan sin cambios desde el registro oficial shadcn Base Nova y Base UI existente. Angular reexporta Dir como FcsDirection, Directionality y Direction de CDK. El atributo dir se configura en el DOM y en los menús que usan portal. No se añade un motor de dirección ni de navegación. Spartan salta la pestaña disabled; Base UI la deja enfocable con aria-disabled y bloquea su activación. Las pruebas conservan esta diferencia oficial.

Los defaults globales existentes a/h1/h2/h3/code,pre pasan a @layer base, conservando sus valores, para que las recetas oficiales de components/utilities tengan prioridad. Originales, registros, licencias, hashes y adaptaciones archivados.

## Alcance

Tailwind/CLI 4.3.3 exactos, un central.css que genera un ui.css, cero Bootstrap y ninguna dependencia nueva. Typeset estiliza HTML existente; no interpreta Markdown, no realiza innerHTML ni actúa como sanitizador. Los ejemplos usan interpolación segura y datos sintéticos. No se transforman las clases físicas de todo el catálogo ni se cambia globalmente la dirección del documento.

Se mantienen los requisitos de extracción estática antes del linker para Scroll Area/Brain OTP y la adaptación de input-otp React. Geometría dinámica y motores oficiales conservados. La publicación excluye fuentes, pilotos, snapshots, tarballs y servicios de Tenant. No hay publicación npm ni código Pro.

Tamaños gzip y auditoría npm reales en validation.json. Presupuestos agregados: CSS 85000 B, Angular 500000 B y React 600000 B; no representan tiempos de carga ni tamaños aislados. La comparación de Tenant conserva HEAD, estado y hashes para detectar cambios concurrentes: cero escrituras de este trabajo en Tenant.
