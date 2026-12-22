# Validación de 0.37.0-alpha.1

## Ejemplo interactivo

El explorador compone Resizable y Scroll Area oficiales. La lista y el detalle se desplazan de forma independiente. La lista contiene 24 registros y el detalle muestra la selección. Cada nota utiliza un textarea nativo y se guarda en memoria por ID durante la sesión del ejemplo.

El separador empieza al 45% para la lista y admite ajustes entre 30% y 70%. Cambiar la orientación coloca los paneles en fila o apilados. Bloquear desactiva el ajuste manual y Restablecer tamaños repone 45/55. Esas acciones conservan el registro y su nota.

Angular usa porcentajes numéricos de Spartan Brain y ngx-scrollbar. El consumidor vincula los rangos y el panel controlado a los atributos del separador. React usa unidades CSS para los tamaños de react-resizable-panels, porcentajes con setLayout y Scroll Area de Base UI. Cada motor conserva la semántica y el manejo de teclado que le corresponde.

## Pruebas y publicación

npm run verify compila los paquetes, prueba los consumidores instalados desde tarballs y compara las APIs con 0.36.0-alpha.1. Las pruebas de navegador cubren desplazamiento, selección, notas por ID, tamaño, orientación, bloqueo, restauración y CSS único. validation.json registra la regresión y el alcance de axe.

Tailwind y CLI siguen fijados en 4.3.3. packages/styles/central.css es la única fuente CSS y Pages carga assets/ui.css. El consumidor Angular conserva la extracción de CSS estructural de ngx-scrollbar en el build de esta biblioteca. Cero Bootstrap. La publicación incluye documentación, ejemplos sintéticos y sus bundles.
