Generate a UI-template for new CTA component from a user story

Criteria ( Write the criteria down first; do not change them after seeing the outputs):
1. accuracy
2. completeness
3. code-quality
4. cost per run


# Model Selection Note

**Date:** 2026-06-26
**Author:** MK - front-end engineer
**Project:** Case A
**Task:** Generate a UI-template for new component (CTA for example) from requirements
**Committed location:** https://github.com/Marinkamay/testK/

---

## Evaluation Criteria

| # | Criterion     | Why it matters for this task                                                                                        |
|---|---------------|---------------------------------------------------------------------------------------------------------------------|
| 1 | accuracy      | How precise outcome follow the input promt instruction and requirements                                             |
| 2 | completeness  | Readiness for usage and commit (how many manual or AI improvements are needed after first outcome to make it ready) |
| 3 | code-quality  | Is the outcome of the first run (code) good, medium or absollutely awfull)                                          |
| 4 | cost per run  | Number of used tokens                                                                                               |

---

## Prompt Used

"
Title:
Create new CTA variant: outlined black button with rounded corners

Background:
Content authors need an additional CTA in AEM for cases where filled buttons are not visible enough.
The new button must be implemented using Tailwind CSS  and follow accessibility best practices.

User Story:
As a content author,
I want a new CTA style in the button set,
So that I can use a black outlined rounded button in page sections requiring bigger visual weight.

Scope:
- Add one new CTA/button variant to the existing button variants set.
- Variant must be available to authors in AEM.

New Variant Definition:
- Variant key/name: `outlined_black_rounded`
- Visual style:
    - Black background for default state
    - 1px black border
    - Rounded corners (rounded, not pill)
    - White text for default state
- Layout behavior:
    - Width fits content
    - Works with short and long labels

Tailwind Requirements:
Use Tailwind utility classes (no custom CSS unless absolutely necessary).

- Interactive:
    - Hover
    - Active: same direction as hover behavior
    - Smooth transition allowed, but must not reduce readability
- Focus:
    - Clearly visible focus state using project focus pattern or equivalent AA-compliant ring

Accessibility Requirements:
1. Keyboard:
    - Fully reachable via keyboard tab order.
    - Visible focus indicator in all themes/backgrounds.
2. Contrast:
    - Default and hover/focus states must satisfy WCAG 2.1 AA contrast for text and non-text UI boundaries.
3. Semantics:
    - Use link semantics when CTA navigates; button semantics when CTA triggers in-place action.
4. Labeling:
    - Text label must be author-provided and meaningful.
    - No icon-only version in this story.

Authoring Requirements (AEM):
- Variant is selectable in the CTA/button style dropdown.
- Existing content using old variants remains unchanged.


Out of Scope:
- New iconography
- New animation systems

Acceptance Criteria:
1. A new CTA option `outlined_black_rounded` is available in authoring.
2. Rendered button appears with black background, black border, white text, and rounded corners.
3. Hover/active states are implemented with Tailwind classes and remain legible.
4. Focus state is clearly visible and keyboard accessible.
5. WCAG 2.1 AA contrast is met for default and interactive states.

Deliverable:
- final layout with tags and classes
- example where variant was added
- validation checklist results (keyboard, focus, contrast)
"

---

## Output Comparison

### Model A: Gemini 3.5 flash
> "a href="#"
class="inline-flex items-center justify-center px-6 py-3 border border-solid border-black bg-black text-white font-medium text-base rounded transition-colors duration-200 ease-in-out hover:bg-white hover:text-black hover:border-black active:bg-gray-100 active:text-black focus:outline-none focus-visible:ring-2 focus-visible:ring-black focus-visible:ring-offset-2"
role="button">
<span>Explore Services</span>
</a>
Option B: Button Element (<button>) — For In-Page Actions (Modals, Forms)
html


<button type="button"
class="inline-flex items-center justify-center px-6 py-3 border border-solid border-black bg-black text-white font-medium text-base rounded transition-colors duration-200 ease-in-out hover:bg-white hover:text-black hover:border-black active:bg-gray-100 active:text-black focus:outline-none focus-visible:ring-2 focus-visible:ring-black focus-visible:ring-offset-2">
<span>Submit Request</span>
</button>"

### Model B: Anthropic Claude Opus 4.6
> [Representative excerpt — 3–10 lines. Use blockquote. Do not paste the full response.]
"<!-- button.html -->
<sly data-sly-use.button="com.adobe.cq.wcm.core.components.models.Button"
data-sly-use.templates="core/wcm/components/commons/v1/templates.html">

    <!-- Resolve CSS class from Style System -->
    <sly data-sly-test.isOutlinedBlack="${button.cssClass == 'outlined-black-rounded'}"></sly>
    
    <!-- Render as Anchor/Link if link URL is present -->
    <a data-sly-test="${button.link}" 
       href="${button.link}" 
       class="${isOutlinedBlack ? 'inline-flex items-center justify-center px-6 py-2.5 border border-black bg-black text-sm font-semibold text-white rounded-md text-center transition-colors duration-200 ease-in-out hover:bg-white hover:text-black hover:border-black active:bg-neutral-100 focus:outline-none focus:ring-2 focus:ring-black focus:ring-offset-2 w-fit' : 'cmp-button'}"
       role="link">
        <span class="cmp-button__text">${button.text}</span>
    </a>

    <!-- Render as Action Button if no link is configured -->
    <button data-sly-test="${!button.link}" 
            type="button" 
            class="${isOutlinedBlack ? 'inline-flex items-center justify-center px-6 py-2.5 border border-black bg-black text-sm font-semibold text-white rounded-md text-center transition-colors duration-200 ease-in-out hover:bg-white hover:text-black hover:border-black active:bg-neutral-100 focus:outline-none focus:ring-2 focus:ring-black focus:ring-offset-2 w-fit' : 'cmp-button'}">
        <span class="cmp-button__text">${button.text}</span>
    </button>
</sly>"
---

## Scorecard

| Criterion                | Model A score (1–3) | Model A evidence                                              | Model B score (1–3) | Model B evidence                             |
|--------------------------|---------------------|---------------------------------------------------------------|---------------------|----------------------------------------------|
| accuracy                 | 2                   | bad accessability                                             | 3                   | fine                                         |
| completness              | 1                   | not compact and universal, need improvements and accessablity | 2                   | not compact and universal, need improvements |
| code-quality             | 3                   | can't complain                                                | 3                   |       can't complain                                           |
| cost per runcode-quality | 1                   | 0.064941 (input-6127/output-0.064941)                         | 2                   | 0.0505 total                                 |
| **Total**                | 7                   |                                                               | 10                  |                                              |

---

## Decision

**Selected model:** Anthropic Claude Opus 4.6

**Rationale:** Better result for the first run, require less modification.

---

## Active Constraint

**What could change this decision within 30 days:**
Change of budget or prices.

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-06-26 Initial commit |
