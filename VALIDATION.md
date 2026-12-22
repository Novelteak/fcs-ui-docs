# Validación de 0.34.0-alpha.1

## Ejemplo interactivo

La ficha usa Card, Field, Native Select e Input Group de Spartan Helm y shadcn. Conserva input text, select y textarea nativos, con etiquetas asociadas. El asunto requiere tres caracteres después de quitar los espacios exteriores. Al enviar un borrador inválido, el foco vuelve al asunto y la descripción del campo referencia el error. El select muestra una opción deshabilitada. Las notas admiten saltos de línea y tienen un límite nativo de 160 caracteres con contador.

Guardar toma una copia independiente. Cargar ejemplo y Limpiar borrador cambian los campos editables. Recuperar copia repone los valores guardados. La copia y el borrador viven en memoria y se reinician al recargar.

## Pruebas y publicación

npm run verify compila los paquetes, valida tipos e instala consumidores desde tarballs. Compara las APIs con 0.33.0-alpha.1 y comprueba Tailwind 4.3.3, una hoja CSS sin Bootstrap y la ausencia de dependencias Tenant en el sitio de documentación. Las pruebas de la ficha cubren controles nativos, validación, foco, contador, copia independiente, recuperación y tamaño móvil. validation.json registra la regresión de ambos frameworks y el alcance de axe.

El CSS fuente permanece en packages/styles/central.css. El sitio público contiene documentación, código de ejemplos sintéticos y sus bundles. Los pilotos, fuentes de Tenant y tarballs quedan fuera del sitio.
