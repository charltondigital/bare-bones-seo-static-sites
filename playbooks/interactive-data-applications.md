# Interactive data applications

Optional engineering playbook for data explorers, rankings, calculators and interactive research on AI-maintained websites. This complements the SEO standards; it does not require ordinary static pages to become applications or introduce any particular framework.

## Design the interaction model first

- Keep the interface small and predictable. Prefer fewer controls and clearer labels over additional explanatory layers. Keep comparison choices in consistent positions; disable inapplicable controls and clear incompatible selections.
- Use progressive disclosure for technical detail, not for essential interactions or source links.
- Give every visible number and chart category an unambiguous label. Preserve meaningful sample sizes, limitations and access to underlying methodology.

## Load once, update locally

- Keep one authoritative, versioned dataset per reporting period. Do not embed stale fallback results or maintain duplicate copies of the same dataset in markup and scripts.
- Fetch only the data needed; cache validated datasets in memory for the current session. Derive alternative outcomes, filtered results, aggregates and rankings from the loaded data without refetching when possible.
- Maintain a single explicit application state and rendering path. On interaction, update only the affected components; avoid full-document navigation or reload for filters, outcome selection, sorting or pagination. When a new period needs data, fetch it asynchronously and keep the interface stable while it loads.
- Preserve scroll position, keyboard focus, compatible filter selections and unaffected content. Reset only incompatible state. Show a small loading or error state instead of flashing outdated results.
- Synchronize shareable query parameters using the History API. Restore valid state on direct entry and browser navigation; retain stable URLs and explicit historical dataset identifiers. Do not silently substitute a different reporting period.

## Keep implementation maintainable

- Use the existing site's architecture and the simplest adequate native implementation. Separate data, application logic, presentation and editorial content where practical; keep source files under version control.
- Remove superseded renderers, event listeners, styles, controls and datasets as part of each substantive revision. Do not build permanent layers of overrides on obsolete implementations.
- Preserve server-rendered editorial content and ordinary crawlable links. Interactive features should enhance the page rather than make all substantive content depend on JavaScript.

## Acceptance checks

Before claiming completion, test the actual deployed interface on desktop and mobile: initial loading, empty/error states, each control, outcome and period switching, disabled controls, shareable URLs, back/forward navigation, keyboard access, focus and scroll stability. Verify numerical results against the source and check that unaffected sections do not rerender or reload. Inspect the network for unnecessary requests. Syntax checks alone do not demonstrate working browser interactions; disclose any checks not performed.

These practices are informed by the Medical BOSS hospital patient experience explorer, where removing legacy rendering and replacing outcome-triggered page reloads with local data updates materially improved usability.
