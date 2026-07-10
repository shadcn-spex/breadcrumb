# BREADCRUMB: User-Visible Behavior

## Intent

This package pins the user-visible behavioral contract of the official shadcn/ui `breadcrumb` component (new-york-v4 style).
Upstream source: <https://ui.shadcn.com/r/styles/new-york-v4/breadcrumb.json>, part of shadcn/ui (<https://github.com/shadcn-ui/ui>), MIT License, Copyright (c) 2023 shadcn.
A breadcrumb displays the path to the current page as a trail of links, following the WAI-ARIA breadcrumb pattern [[1]].

### BREADCRUMB-1

Where a breadcrumb trail is rendered, the Breadcrumb root shall render a `<nav>` element exposed with `aria-label="breadcrumb"`.
Where crumbs are rendered inside the trail, the BreadcrumbList shall lay them out as an ordered list (`<ol>`) of `<li>` entries in a single horizontally wrapping row, at small text size in the muted foreground color.

### BREADCRUMB-2

Where a BreadcrumbLink has a target location (`href`), when the link is clicked, the browser shall navigate to that location.
While a pointer hovers a BreadcrumbLink, the link shall show the foreground text color instead of the inherited muted foreground color, with a color transition.

### BREADCRUMB-3

The BreadcrumbPage shall render the current page's crumb as static text exposed with `role="link"`, `aria-disabled="true"`, and `aria-current="page"`.
The BreadcrumbPage shall render in the foreground color at normal font weight, visually distinct from the muted ancestor links.
The BreadcrumbPage shall not appear in the Tab order.
When a BreadcrumbPage is clicked, the browser shall not navigate.

### BREADCRUMB-4

Where a BreadcrumbSeparator is rendered without children, it shall display a right-pointing chevron icon.
Where a BreadcrumbSeparator is rendered with children, it shall display those children in place of the default chevron icon.
The BreadcrumbSeparator shall be excluded from the accessibility tree via `role="presentation"` and `aria-hidden="true"`.

### BREADCRUMB-5

Where a trail is collapsed, the BreadcrumbEllipsis shall display a horizontal-ellipsis icon centered in a fixed square area, together with the visually hidden text "More".
The BreadcrumbEllipsis shall be excluded from the accessibility tree via `role="presentation"` and `aria-hidden="true"`.

### BREADCRUMB-6

The trail shall provide exactly the native-link keyboard behavior below, adding no key handling of its own.
When a key listed below is pressed under the listed state, the trail shall produce the outcome in the matching row.

| Key | While (state) | Outcome (shall) |
| --- | --- | --- |
| `Tab` | Focus is before the trail or on a BreadcrumbLink | Focus moves to the next BreadcrumbLink anchor; BreadcrumbSeparator, BreadcrumbEllipsis, and BreadcrumbPage are skipped. |
| `Shift+Tab` | Focus is after the trail or on a BreadcrumbLink | Focus moves to the previous BreadcrumbLink anchor; BreadcrumbSeparator, BreadcrumbEllipsis, and BreadcrumbPage are skipped. |
| `Tab` | Focus is on the last BreadcrumbLink | Focus leaves the trail to the next focusable element outside it. |
| `Enter` | Focus is on a BreadcrumbLink with a target location | The link activates and the browser navigates to its target location. |

### BREADCRUMB-7

Where `asChild` is set on a BreadcrumbLink, the link shall render the supplied child element in place of the `<a>` element, and the rendered child shall carry the link's attributes and styling (observable: no wrapping anchor; the single rendered element exposes `data-slot="breadcrumb-link"`).

## References

[1]: https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/ "WAI-ARIA Authoring Practices Guide: Breadcrumb Pattern"
