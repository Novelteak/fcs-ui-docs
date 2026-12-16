# Atribuciones de terceros

Este laboratorio reutiliza código público bajo sus licencias originales. Las licencias completas se conservan con los originales; no se han adquirido ni copiado bloques Pro.

- **Spartan**, spartan-ng/spartan: Brain instalado desde npm, Helm copiado desde la revisión bbdfe3c28a5cf187c135bd41b27354355f739848. MIT, véase vendor/spartan/LICENSE.
- **shadcn/ui**, shadcn-ui/ui: componentes del registro público base-nova. MIT, copyright shadcn; véase vendor/shadcn/LICENSE. La evidencia registra hashes del snapshot del registro.
- **ReUI**, keenthemes/reui: cuatro módulos Data Grid de la revisión 34c839ca20c576c99b1eb16739509431f1e5e1aa. MIT, véase vendor/reui/LICENSE.
- Angular/CDK, React, Base UI, TanStack, Tailwind CSS, Lucide y herramientas de compilación conservan sus licencias incluidas en node_modules y sus respectivas distribuciones. Geist conserva la licencia de @fontsource-variable/geist.

Las adaptaciones de rutas y utilidades están registradas en evidence/adaptations.json. La presentación común es propia del laboratorio. No se declara afiliación ni certificación por estos proyectos.

## Pilotos de fase 4

ng-select (`@ng-select/ng-select` 23.0.0), proyecto ng-select/ng-select, licencia MIT. Se conserva el paquete oficial, con CSS constante trasladado a central.css durante el enlace. Las fuentes de aplicación de Planilla/Taller provienen del Tenant local del usuario; no se publican como componentes públicos ni se les atribuye licencia de ReUI.

## Ampliación 0.6.0-alpha.1

Spartan Helm tabs, accordion, tooltip y popover y recetas style-nova: MIT, commit bbdfe3c28a5cf187c135bd41b27354355f739848, originales en vendor/spartan. Se preservan avisos de los originales. El componente paginated tabs está archivado como fuente, pero no forma parte de esta entrega.

shadcn/ui Base Nova tabs, accordion, tooltip y popover: MIT, originales y registros congelados en vendor/shadcn; hashes en evidence/phase6/shadcn-sources.json y components-provenance.json.

@ng-icons/core y @ng-icons/lucide 32.2.0: MIT; iconos Lucide bajo licencia ISC. Licencias originales en node_modules/@ng-icons y lucide. No se incorporaron bloques ReUI Pro.

## Ampliación 0.7.0-alpha.1

Menús de acciones, combobox y selección múltiple: fuentes oficiales Spartan Helm y su Input Group/textarea, commit bbdfe3c28a5cf187c135bd41b27354355f739848 (MIT), sobre Brain 1.11.3 y CDK Menu 21.2.14. Originales archivados en vendor/spartan. Los namespaces y rutas se adaptan; el chip Angular añade removeAriaLabel para nombrar el botón interno oficial, sin reescribir la retirada de valores.

React utiliza los registros públicos shadcn Base Nova dropdown-menu, combobox e input-group (MIT), sobre Base UI 1.9.0. Se expone el Clear del registro y ChipRemove oficial de Base UI para componer botones con nombres accesibles. No se sustituyen los motores de selección, foco o menú.

Las recetas Nova y la utilidad no-scrollbar del preset Spartan se incorporan a la única fuente central.css. No se incorporan bloques Pro ni Bootstrap.
