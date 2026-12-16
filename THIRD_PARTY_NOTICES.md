# Atribuciones de terceros

Este laboratorio reutiliza código público bajo sus licencias originales. Las licencias completas se conservan con los originales; no se han adquirido ni copiado bloques Pro.

- **Spartan**, spartan-ng/spartan: Brain instalado desde npm, Helm copiado desde la revisión bbdfe3c28a5cf187c135bd41b27354355f739848. MIT, véase vendor/spartan/LICENSE.
- **shadcn/ui**, shadcn-ui/ui: componentes del registro público base-nova. MIT, copyright shadcn; véase vendor/shadcn/LICENSE. La evidencia registra hashes del snapshot del registro.
- **ReUI**, keenthemes/reui: cuatro módulos Data Grid de la revisión 34c839ca20c576c99b1eb16739509431f1e5e1aa. MIT, véase vendor/reui/LICENSE.
- Angular/CDK, React, Base UI, TanStack, Tailwind CSS, Lucide y herramientas de compilación conservan sus licencias incluidas en node_modules y sus respectivas distribuciones. Geist conserva la licencia de @fontsource-variable/geist.

Las adaptaciones de rutas y utilidades están registradas en evidence/adaptations.json. La presentación común es propia del laboratorio. No se declara afiliación ni certificación por estos proyectos.

## Ampliación 0.6.0-alpha.1

Spartan Helm tabs, accordion, tooltip y popover y recetas style-nova: MIT, commit bbdfe3c28a5cf187c135bd41b27354355f739848, originales en vendor/spartan. Se preservan avisos de los originales. El componente paginated tabs está archivado como fuente, pero no forma parte de esta entrega.

shadcn/ui Base Nova tabs, accordion, tooltip y popover: MIT, originales y registros congelados en vendor/shadcn; hashes en evidence/phase6/shadcn-sources.json y components-provenance.json.

@ng-icons/core y @ng-icons/lucide 32.2.0: MIT; iconos Lucide bajo licencia ISC. Licencias originales en node_modules/@ng-icons y lucide. No se incorporaron bloques ReUI Pro.

## Ampliación 0.7.0-alpha.1

Menús de acciones, combobox y selección múltiple: fuentes oficiales Spartan Helm y su Input Group/textarea, commit bbdfe3c28a5cf187c135bd41b27354355f739848 (MIT), sobre Brain 1.11.3 y CDK Menu 21.2.14. Originales archivados en vendor/spartan. Los namespaces y rutas se adaptan; el chip Angular añade removeAriaLabel para nombrar el botón interno oficial, sin reescribir la retirada de valores.

React utiliza los registros públicos shadcn Base Nova dropdown-menu, combobox e input-group (MIT), sobre Base UI 1.9.0. Se expone el Clear del registro y ChipRemove oficial de Base UI para componer botones con nombres accesibles. No se sustituyen los motores de selección, foco o menú.

Las recetas Nova y la utilidad no-scrollbar del preset Spartan se incorporan a la única fuente central.css. No se incorporan bloques Pro ni Bootstrap.

## Ampliación 0.8.0-alpha.1

Spartan Helm calendar, date-picker, command, sheet y sonner; select y dialog como dependencias oficiales. MIT, revisión bbdfe3c28a5cf187c135bd41b27354355f739848. Se conservan los motores Brain. Los cuatro defaults visuales del Toaster se trasladan al CSS central; su API de overrides sigue disponible.

shadcn/ui Base Nova calendar, command, sheet y toast: snapshots públicos MIT archivados en vendor/shadcn. React DayPicker 10.0.3, date-fns 4.4.0 y cmdk 1.1.1: MIT. Notificaciones React usa Toast de Base UI 1.9.0, composición que publica actualmente shadcn en lugar de Sonner. Se incluyen también las recetas Button Nova originales para los controles internos del calendario; los estilos de botones de documentación no se aplican a esos controles.

## Ampliación 0.9.0-alpha.1

Alert Dialog, Slider, Progress, Skeleton, Avatar y Separator: originales Spartan Helm (MIT), revisión bbdfe3c28a5cf187c135bd41b27354355f739848, y shadcn Base Nova público (MIT), archivados en vendor/spartan y vendor/shadcn. Se conservan los motores Brain/Base UI y no se añaden dependencias nuevas.

Adaptaciones explícitas: namespace Helm para Progress/Skeleton/Separator y aliases React ProgressBar/SkeletonBlock/LayoutSeparator para conservar APIs nativas anteriores; thumbLabels React reenvía getAriaLabel a los thumbs oficiales; recetas Slider en la capa CSS components para conservar la utilidad absolute original de Helm. No se reescriben los motores, eventos ni clases visuales. Los demás cambios son imports y namespaces documentados en la procedencia.
