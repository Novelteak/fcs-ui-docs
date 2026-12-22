# Validación de 0.36.0-alpha.1

## Ejemplo interactivo

La composición combina Alert Dialog y Badge en ambos frameworks, Spartan Sonner en Angular y shadcn/Base UI Toast en React. El diálogo muestra la acción inversa al estado actual. Cancelar o Escape conserva el estado. Al cerrar el diálogo, el foco vuelve al botón de apertura.

Confirmar pausa o reanuda los avisos de muestra y presenta una notificación con Deshacer. Cada confirmación reemplaza la notificación anterior. Deshacer recupera el estado previo a esa confirmación. Cerrar o dejar expirar la notificación mantiene el cambio. La nota de trabajo permanece en el formulario.

Angular gestiona la notificación de este ejemplo por su ID en Sonner. React usa createToastManager local. Los datos de muestra se conservan en memoria hasta recargar.

## Pruebas y publicación

npm run verify compila y verifica los paquetes y los consumidores instalados desde tarballs. Compara la API con 0.35.0-alpha.1. Las pruebas de navegador cubren cancelación, Escape, foco, confirmación, reemplazo de la notificación, deshacer y conservación de la nota. validation.json registra resultados de regresión y alcance de axe.

Tailwind y su compilador siguen fijados en 4.3.3. packages/styles/central.css es la única fuente de estilos y Pages carga assets/ui.css. Cero Bootstrap. El sitio público incluye documentación, ejemplos sintéticos y bundles. Las fuentes y pilotos de Tenant y los tarballs quedan fuera.
