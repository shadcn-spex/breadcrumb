# BREADCRUMB: Acceptance Tests

## Intent

This file states Given-When-Then acceptance items for the shadcn/ui `breadcrumb` package, mapped to GEARS (Given to Where/While, When to When, Then to shall).
Each item verifies the cited user or dev items against a rendered trail in a real DOM.

### BREADCRUMB-16

Verifies: [BREADCRUMB-1](../user/breadcrumb.md#breadcrumb-1), [BREADCRUMB-8](../dev/breadcrumb.md#breadcrumb-8)

Where a trail is rendered as `Breadcrumb > BreadcrumbList > (BreadcrumbItem > BreadcrumbLink, BreadcrumbSeparator, BreadcrumbItem > BreadcrumbPage)`, the DOM shall contain a `nav[aria-label="breadcrumb"][data-slot="breadcrumb"]` element containing an `ol[data-slot="breadcrumb-list"]` whose direct children are all `li` elements.
Where that trail is rendered, every part shall expose exactly the `data-slot` value listed in [BREADCRUMB-8](../dev/breadcrumb.md#breadcrumb-8) (`breadcrumb-item`, `breadcrumb-link`, `breadcrumb-separator`, `breadcrumb-page` on the respective elements).

### BREADCRUMB-17

Verifies: [BREADCRUMB-2](../user/breadcrumb.md#breadcrumb-2)

Where a BreadcrumbLink has `href="/docs"`, when the link is clicked, the browser location shall change to `/docs`.
Where a BreadcrumbLink is rendered inside a BreadcrumbList, while the pointer does not hover the link, the link's computed text color shall equal the `--muted-foreground` token value inherited from the list.
Where a BreadcrumbLink is rendered inside a BreadcrumbList, while the pointer hovers the link, the link's computed text color shall equal the `--foreground` token value.

### BREADCRUMB-18

Verifies: [BREADCRUMB-3](../user/breadcrumb.md#breadcrumb-3), [BREADCRUMB-9](../dev/breadcrumb.md#breadcrumb-9)

Where a BreadcrumbPage renders the current page's title, the rendered element shall be a `span` with `role="link"`, `aria-disabled="true"`, and `aria-current="page"`.
Where a trail contains BreadcrumbLinks and one BreadcrumbPage, when `Tab` is pressed repeatedly through the whole trail, the BreadcrumbPage shall never receive focus.
Where a BreadcrumbPage is rendered, when it is clicked, the browser location shall not change.

### BREADCRUMB-19

Verifies: [BREADCRUMB-4](../user/breadcrumb.md#breadcrumb-4), [BREADCRUMB-12](../dev/breadcrumb.md#breadcrumb-12)

Where a BreadcrumbSeparator is rendered without children, the separator `li` shall contain a chevron-right SVG icon sized by the `[&>svg]:size-3.5` class.
Where a BreadcrumbSeparator is rendered with a custom child (e.g., the text "/"), the separator shall display the custom child and shall not contain the default chevron icon.
Where a BreadcrumbSeparator is rendered, the `li` shall expose `role="presentation"` and `aria-hidden="true"`.

### BREADCRUMB-20

Verifies: [BREADCRUMB-5](../user/breadcrumb.md#breadcrumb-5), [BREADCRUMB-12](../dev/breadcrumb.md#breadcrumb-12)

Where a BreadcrumbEllipsis is rendered, the element shall contain a horizontal-ellipsis SVG icon and a visually hidden `span` with the text "More".
Where a BreadcrumbEllipsis is rendered, the element shall expose `role="presentation"` and `aria-hidden="true"` and shall measure a fixed square (`size-9`, 2.25rem by 2.25rem).

### BREADCRUMB-21

Verifies: [BREADCRUMB-6](../user/breadcrumb.md#breadcrumb-6)

Where a trail contains two BreadcrumbLinks with `href`, one BreadcrumbSeparator between them, a BreadcrumbEllipsis, and a final BreadcrumbPage, while focus is on an element before the trail, when `Tab` is pressed, focus shall land on the first BreadcrumbLink.
While focus is on the first BreadcrumbLink, when `Tab` is pressed, focus shall move to the second BreadcrumbLink, skipping the BreadcrumbSeparator.
While focus is on the second BreadcrumbLink, when `Shift+Tab` is pressed, focus shall return to the first BreadcrumbLink.
While focus is on the second (last) BreadcrumbLink, when `Tab` is pressed, focus shall leave the trail to the next focusable element outside it, without visiting the BreadcrumbEllipsis or the BreadcrumbPage.

### BREADCRUMB-22

Verifies: [BREADCRUMB-6](../user/breadcrumb.md#breadcrumb-6)

Where a BreadcrumbLink has `href="/components"`, while the link is focused, when `Enter` is pressed, the browser location shall change to `/components`.

### BREADCRUMB-23

Verifies: [BREADCRUMB-7](../user/breadcrumb.md#breadcrumb-7), [BREADCRUMB-11](../dev/breadcrumb.md#breadcrumb-11)

Where a BreadcrumbLink has `asChild` and a single custom child element (e.g., a framework router link rendering `<a data-testid="router-link">`), the rendered DOM shall contain exactly one element for the crumb: the child element carrying `data-slot="breadcrumb-link"` and the base classes `transition-colors hover:text-foreground`, with no additional wrapping `<a>`.

### BREADCRUMB-24

Verifies: [BREADCRUMB-9](../dev/breadcrumb.md#breadcrumb-9), [BREADCRUMB-10](../dev/breadcrumb.md#breadcrumb-10)

Where a BreadcrumbList has `className="gap-4"`, the rendered `ol` class attribute shall include `gap-4` and the non-conflicting base classes, and shall not include the conflicting base class `gap-1.5`.
Where a Breadcrumb has `aria-label="You are here"`, the rendered `nav` shall expose `aria-label="You are here"` in place of the default `breadcrumb`.
