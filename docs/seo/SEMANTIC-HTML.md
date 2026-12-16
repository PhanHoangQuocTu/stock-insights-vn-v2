# Semantic HTML and accessibility contract

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

Use the element that describes the content or action, not the desired appearance. CSS tokens determine appearance. Semantic HTML helps users, assistive technology and machine interpretation; it is not a standalone ranking guarantee. Inspect actual server HTML and hydrated accessibility tree, not JSX names.

| Content / action | Required default |
|---|---|
| Global shell | header, nav (distinct labels), one visible main with id=main-content, footer; skip link targets main |
| Page title | exactly one meaningful h1 by project convention; logical h2/h3 nesting for sections, never heading tag for styling |
| Thematic section | section with meaningful heading/aria-labelledby; div for layout only |
| Self-contained content | article for independently meaningful news/guide item, not every card |
| Secondary complementary content | aside only when truly complementary |
| Navigation to route/anchor/external | real a href via localized Link; no click-only div, no button masquerading as link |
| Action/filter/modal/toggle | button type=button or submit for form; accessible name, pressed/expanded where relevant |
| Text | p for paragraph; strong/em when meaningful; no nested p or fake headings |
| Lists | ul/ol + li, breadcrumb nav with ol, aria-current=page |
| Financial key/value | dl/dt/dd; time datetime for timestamps, text units, signs and labels |
| Tabular comparisons | native table, caption (may visually hide), thead/tbody, th scope=row/col, td; accessible sort buttons and aria-sort |
| Chart / heatmap | figure + figcaption when self-contained; textual summary/table and keyboard-accessible alternatives; no color-only information |
| Form | form, connected label, fieldset/legend for groups, native inputs when appropriate, descriptions and errors via aria-describedby, aria-invalid |
| Pagination | labelled nav, anchors for URL navigation, buttons only for client actions; aria-current |
| Images | descriptive alt for informative image, alt="" decorative; explicit dimensions; next/image when appropriate |
| Loading / errors | status/aria-live polite for meaningful state change, role=alert for urgent errors; aria-busy scoped; no every-tick announcement |

Headings not skipped for visual size. Avoid nested interactive controls, multiple main landmarks, invalid table children, fake link onclick, excessive ARIA, hidden keyword text, inaccessible clickable cards, duplicate IDs. Use native behavior before custom ARIA; shadcn/Radix controls still require inspection of emitted HTML. Dialog focus trap/restore, keyboard Escape; reduced motion; WCAG 2.2 AA target where applicable. Text contrast 4.5:1 normal and 3:1 large; non-text contrast, focus, touch targets, reflow/zoom; signs/arrows plus color. Keep market table readable with scoped scroll region and mobile alternative; avoid duplicate exposed content and duplicate fetching. No role on native element unless required.

Acceptance per route: raw HTML includes landmarks/heading/links, DOM validator catches invalid nesting, role-based tests, keyboard/skip/focus/sort/filter, axe checks plus human review. Test en/vi, 320/375/390/768/1440 widths, 200% zoom, reduced motion, screen reader spot check. Automated scores alone are insufficient.

## P0 accessibility evidence extension

[font, design system and accessibility deep review](../migration/evidence/P0/font-design-system-accessibility-deep-review.md) records source-level semantic and existing-script limitations. Require actual skip-target focus transfer and next Tab position, scoped role/name and header associations (not counts alone), connected present descriptions/errors and first-invalid focus, selected-range chart text/data equivalent, localized meaningful status transitions without quote-tick noise, and keyboard/touch access to truncated content. FDA-05–FDA-07 specify negative controls; actual DOM, browser, axe and manual assistive-technology acceptance NOT RUN. No new SEO membership or rendering policy approved.
