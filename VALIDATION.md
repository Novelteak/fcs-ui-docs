# Validación de 0.32.0-alpha.1

## Componentes y comportamiento

La composición usa los Toggle Group de Spartan Helm/Brain y shadcn/Base UI y sus Button Group con separador oficial. Vista permite Lista o Cuadrícula y mantiene Mapa deshabilitado. En Angular se usa nullable=false. En React se usa el evento cancelable de Base UI para mantener una vista seleccionada. El grupo Detalles permite seleccionar o quitar Código, Estado y Fecha de forma independiente y quedarse vacío.

La orientación cambia los tres grupos y gira el separador. Angular conserva la navegación nativa con Tab y activación por Enter o Espacio. La adaptación de shadcn añade únicamente el reenvío de orientation al root de Base UI. Su motor mueve el foco por el eje del grupo y la selección cambia al activar el botón. El archivo original permanece en vendor y el ajuste se registra con sus hashes en provenance.json.

Bloquear conserva los valores y deshabilita los toggles y Aplicar. Aplicar captura una copia local que permanece al editar la selección. Restablecer recupera Lista, Código, orientación horizontal y estado habilitado, y limpia la copia aplicada. El input de nota conserva su valor. Los ejemplos usan datos sintéticos y estado local.

## Verificación

npm run verify cubre compilación AOT de Angular, tipos, consumidores instalados desde tarballs, aislamiento de frameworks, comprobación básica de SSR y 43 pruebas unitarias. Se conservan los exports de 0.31.0-alpha.1 en contratos, estilos, Angular y React. Los tamaños gzip y los presupuestos de CSS y bundles se registran en validation.json.

Pruebas del lote en escritorio y móvil sobre los paquetes instalados. Cubren selección única requerida, selección múltiple vacía, copia aplicada, bloqueo, orientación, separador, reset, semántica del input y CSS único. React agrega un caso para el eje de las flechas. Los resultados y el alcance de cada ejecución se incluyen en validation.json. Las auditorías axe se limitan al ejemplo inicial. Se mantienen las limitaciones históricas documentadas en la evidencia del catálogo.

## Publicación

Tailwind y CLI están fijados en 4.3.3. La única fuente de estilos es packages/styles/central.css. La documentación usa una hoja generada assets/ui.css y cero Bootstrap. Se publican ejemplos sintéticos, documentación y los bundles necesarios para ejecutarlos. Las fuentes privadas, tarballs, pilotos y snapshots de Tenant quedan fuera del artefacto público. Se verifican HEAD, estado Git y cantidad de archivos de Tenant en solo lectura.
