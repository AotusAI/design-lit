---
name: Lit and web components design rules
description: Lit and web components design edit rules. Use when editing Lit and web components source from Design Mode or for design changes in that stack.
trigger: manual
---
# Lit and web components: Design Mode edit rules

Lit. Click to source uses search. Templates are html`...` tagged literals in render(); styles are static styles = css`...` (shadow DOM, so global CSS does not reach inside).
Change styles in the element's static styles, or CSS custom properties and ::part() from outside. Keep ${} bindings, @event and .property bindings intact.
