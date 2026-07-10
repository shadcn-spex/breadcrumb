# BREADCRUMB: Implementation Requirements

## Intent

This file states the implementation contract for the shadcn/ui `breadcrumb` component: exported parts, rendered elements, default attributes, class lists, dependencies, theme tokens, and composition constraints.
The generated reference implementation lives at `../../reference/typescript/breadcrumb.tsx`.

### BREADCRUMB-8

The module shall export exactly the seven parts below, each rendering the listed element with the listed `data-slot` attribute value:

| Export | Rendered element | `data-slot` |
| --- | --- | --- |
| `Breadcrumb` | `nav` | `breadcrumb` |
| `BreadcrumbList` | `ol` | `breadcrumb-list` |
| `BreadcrumbItem` | `li` | `breadcrumb-item` |
| `BreadcrumbLink` | `a`, or the child element under `asChild` (see [BREADCRUMB-11](#breadcrumb-11)) | `breadcrumb-link` |
| `BreadcrumbPage` | `span` | `breadcrumb-page` |
| `BreadcrumbSeparator` | `li` | `breadcrumb-separator` |
| `BreadcrumbEllipsis` | `span` | `breadcrumb-ellipsis` |

### BREADCRUMB-9

Each part shall set the default attributes below before spreading consumer props, so that a consumer-supplied prop of the same name shall override the default in the rendered DOM:

| Part | Default attributes |
| --- | --- |
| `Breadcrumb` | `aria-label="breadcrumb"` |
| `BreadcrumbPage` | `role="link"`, `aria-disabled="true"`, `aria-current="page"` |
| `BreadcrumbSeparator` | `role="presentation"`, `aria-hidden="true"` |
| `BreadcrumbEllipsis` | `role="presentation"`, `aria-hidden="true"` |

### BREADCRUMB-10

The component shall define no cva variant or size axes.
Each part except `Breadcrumb` shall apply exactly the base class list below, merged with the consumer `className` via `cn()` so that a conflicting consumer class shall replace the conflicting base class in the rendered class attribute:

| Part | Base classes |
| --- | --- |
| `Breadcrumb` | (none; `className` passes through props without a `cn()` merge) |
| `BreadcrumbList` | `flex flex-wrap items-center gap-1.5 text-sm break-words text-muted-foreground sm:gap-2.5` |
| `BreadcrumbItem` | `inline-flex items-center gap-1.5` |
| `BreadcrumbLink` | `transition-colors hover:text-foreground` |
| `BreadcrumbPage` | `font-normal text-foreground` |
| `BreadcrumbSeparator` | `[&>svg]:size-3.5` |
| `BreadcrumbEllipsis` | `flex size-9 items-center justify-center` |

### BREADCRUMB-11

Where `asChild` is true, the BreadcrumbLink shall render `Slot.Root` from `radix-ui`, merging `data-slot="breadcrumb-link"`, the base classes, and all remaining props onto its single child element.
Where `asChild` is absent or false, the BreadcrumbLink shall render a native `<a>` element.

### BREADCRUMB-12

Where BreadcrumbSeparator receives no children, it shall render the `ChevronRight` icon from `lucide-react`, sized by the `[&>svg]:size-3.5` base class.
The BreadcrumbEllipsis shall render the `MoreHorizontal` icon from `lucide-react` with class `size-4`, followed by a `<span className="sr-only">More</span>` element.

### BREADCRUMB-13

The package shall declare the npm dependency `radix-ui` and no registry dependencies.
The implementation shall additionally import only `react`, icons from `lucide-react`, and the `cn` helper from `@/lib/utils`, all provided by the shadcn base setup.

### BREADCRUMB-14

Consumers shall compose the parts under the nesting constraints below, so that the rendered `<ol>` contains only `<li>` children:

- `BreadcrumbList` shall be composed as a child of `Breadcrumb`.
- `BreadcrumbItem` and `BreadcrumbSeparator` shall be the only direct children of `BreadcrumbList`.
- `BreadcrumbLink`, `BreadcrumbPage`, and `BreadcrumbEllipsis` shall be composed inside a `BreadcrumbItem`.

### BREADCRUMB-15

The base classes shall consume only the semantic theme tokens below:

| Token | Consumed via | Part |
| --- | --- | --- |
| `--muted-foreground` | `text-muted-foreground` | `BreadcrumbList` |
| `--foreground` | `hover:text-foreground` | `BreadcrumbLink` |
| `--foreground` | `text-foreground` | `BreadcrumbPage` |
