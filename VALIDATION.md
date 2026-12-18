# Validación de 0.11.0-alpha.1

## Compilación y contratos

`npm run verify`: cuatro paquetes, Angular AOT/APF, tipos React, consumidores independientes desde tarballs, aislamiento de frameworks, smoke SSR y 38 pruebas Node correctas. Sin exports eliminados frente al snapshot real de 0.10.0-alpha.1; se mantienen los tipos negativos de ambos adaptadores.

## Navegador

80 casos por framework en escritorio de 1280 px y móvil de 390 px: 320 ejecuciones, cero fallos. Las doce pruebas nuevas por framework comprueban selección/reset, estado mixto y disabled de Checkbox; exclusividad y disabled de Radio Group; alternancia/reset y disabled de Switch; acción y checkbox de Menubar; página activa, registros y límites de Pagination; altura/desplazamiento y conservación de los 24 registros en Scroll Area.

Comprobación nativa adicional en ambos frameworks: Espacio en Checkbox y Switch, flecha abajo en Radio Group, Enter/Escape en Menubar con retorno a Archivo y PageDown sobre el viewport real de Scroll Area (scrollTop 194).

Cuatro auditorías axe-core 4.11.1 de composiciones cerradas y estables: cero infracciones automáticas. Quedan comprobaciones incompletas de contraste y, en React, nombres de controles conmutables; los nombres y estados visibles se revisaron manualmente. No es certificación WCAG ni cobertura exhaustiva de todos los estados, temas, navegadores o lectores de pantalla.

La fixture anterior de SSR/hidratación Angular y la regresión de hidratación React siguen disponibles. No se declara cobertura SSR exhaustiva de las seis familias nuevas.

## CSS, dependencias y tamaño

Tailwind y CLI exactamente 4.3.3. Un central.css genera ui.css; sin CSS/SCSS por página. La composición revisada tiene una sola hoja activa y cero reglas de style inyectadas. Los motores conservan sus variables dinámicas de geometría.

ngx-scrollbar 19.1.5 es dependencia oficial requerida por Scroll Area de Spartan, fijada en el workspace y declarada peer de Angular. Se extrae su CSS estructural antes del linker para evitar hoisting de estilos duplicados; los cinco defaults visuales de Helm se trasladan al CSS central. La adaptación no reescribe métodos ni eventos. Otros consumidores Angular deben aplicar esta extracción durante su build para conservar CSS único; el build estándar de ngx-scrollbar puede inyectar sus estilos originales. No se añaden dependencias a Tenant.

Gzip de consumidores de catálogo completo: CSS 49041 B, Angular 314426 B, React 309579 B. Presupuestos 54000, 355000 y 345000 B. No son tiempos de carga ni tamaños aislados de un componente. Assets con hash de contenido. Cero Bootstrap en lockfile; auditoría npm registrada con esta entrega.

## Procedencia y alcance

Spartan Brain/Helm/CDK y shadcn Base Nova/Base UI oficiales, con fuentes, licencias y hashes archivados. Aliases FcsHelmCheckbox/FcsHelmRadio/FcsHelmSwitch y CheckboxControl/SwitchControl evitan reemplazar las APIs nativas existentes. Pagination es una composición oficial de presentación: el consumidor controla datos y límites; no se inventa un motor de consulta.

Ejemplos sintéticos, sin persistencia ni servicios de Tenant. Código privado; sitio público solo con documentación, ejemplos de biblioteca, bundles y procedencia. Sin componentes Pro ni publicación npm.

## Límite de Tenant

Cero escrituras de este lote en Tenant y cero dependencias de sus fuentes en el build publicado. Se detectaron cambios concurrentes del estado de trabajo durante esta ejecución, con HEAD y número de archivos iguales. Se conservaron sin revertir ni incluirlos en los repositorios de biblioteca/documentación. No se afirma que todo el directorio permaneciera idéntico.
