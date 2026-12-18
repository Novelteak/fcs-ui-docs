# Validación de 0.15.0-alpha.1

## Compilación y contratos

npm run verify construye los cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR y 38 pruebas Node. Comparación contra el snapshot real 0.14.0-alpha.1, sin exports eliminados. Tipos negativos conservados.

## Navegador

143 casos por framework en escritorio (1280 px) y móvil (390 px): 572 ejecuciones. Los 18 casos nuevos por framework cubren Sidebar (estructura y adaptación, colapso/submenú, enlaces reales, filtro, disabled, atajo/Escape y foco), Autocomplete (filtrado, selección, teclado, vacío/texto libre, valor externo/reset, opción bloqueada y disabled), Input Group (tipos, complementos, botón no submit, guardado/reset y disabled) y Textarea (restricciones nativas, label/descripción, saltos de línea, guardar/reset, readonly y disabled).

Cuatro auditorías axe-core 4.11.1 y sus comprobaciones incompletas se registran en validation.json. No equivalen a certificación WCAG ni a cobertura exhaustiva de temas, lectores o navegadores. Se conservan las fixtures anteriores de SSR/hidratación; no se declara cobertura SSR exhaustiva del lote ni aceptación de Tenant con servicios reales.

## Fuentes, CSS y diferencias

Dos familias nuevas (Sidebar y Autocomplete); dos existentes con cobertura dedicada (Input Group y Textarea). Spartan Helm/Brain y shadcn Base Nova oficiales; Autocomplete React proviene de ReUI público MIT fijado. Originales, licencia y hashes archivados. Sin dependencias nuevas.

Tailwind y CLI 4.3.3 exactos; un central.css genera ui.css, cero Bootstrap y sin CSS/SCSS por página. Se activan las variantes Nova originales de ReUI y se enlazan los tokens Sidebar a los tokens centrales. Anchos configurables y geometría de portal/panel conservan el runtime original. La extracción estática antes del linker Angular para Scroll Area/Brain OTP sigue siendo requisito de consumidores externos.

Angular Sidebar ignora Ctrl/Cmd+B en campos editables, restaura cookie y usa breakpoint <=768px; React oficial procesa también el atajo en campos, usa defaultOpen/estado controlado y breakpoint <768px. La persistencia de cookie escrita por el motor se conserva. El filtro y los destinos son responsabilidad del consumidor. El menú móvil se cierra con selección o Escape en el ejemplo.

Angular AutocompleteSearch filtra en el consumidor; React ReUI/Base UI filtra en su motor. Ambos aceptan texto libre. React Input Group enfoca el input al pulsar su addon; Angular conserva un complemento presentacional. Las etiquetas están asociadas explícitamente. No se promete igualdad artificial de props o efectos entre motores.

Auditoría npm y medidas gzip reales en validation.json. Presupuestos del catálogo completo: CSS 70000 B, Angular 420000 B y React 420000 B; no representan tiempos de carga ni tamaños aislados.

## Alcance

La biblioteca editable permanece privada. Pages contiene documentación, ejemplos sintéticos y bundles. Sin fuentes, pilotos, snapshots, servicios ni dependencias Tenant; sin publicación npm ni código Pro. Cero escrituras de este lote en Tenant. La comparación del workspace se publica resumida, preservando cambios concurrentes.

Autocomplete Angular expone clearAriaLabel para nombrar su botón oficial de limpiar; no cambia eventos, métodos ni clases. El contenido de la vista previa usa un div dentro de su sección; el único main pertenece a la documentación. SidebarInset oficial sigue exportado para aplicaciones que lo requieran.
