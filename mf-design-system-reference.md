# MF Design System Reference

This document is the implementation-facing reference for the current `Friendly Web` token export. It is now aligned to `mf-tokens.zip` in the project root instead of older screenshot-based notes.

## Sync Status

- Last verified in repo: `2026-04-29`
- Source export archive: `mf-tokens.zip`
- Export timestamp inside archive: `2026-04-29`
- Reference status: this markdown file reflects the April 29 export
- Implementation status: [`styles/friendly-web-tokens.css`](./styles/friendly-web-tokens.css) still reflects an older token translation and should not be treated as the canonical source for current token names or values

## Source Of Truth

- Token archive: `mf-tokens.zip`
- Export timestamp inside archive: `2026-04-29`
- Token sets in export order:
  - `Color Primitives`
  - `Color/Light`
  - `Color/Dark`
  - `Components`
  - `Responsive/Mobile`
  - `Responsive/Tablet`
  - `Responsive/Desktop`
  - `Typography Primitives`
  - `Typography`
  - `Size`
- Figma file: [Friendly Web - Styles](https://www.figma.com/design/BtJC1PDCbfuIc7oexgjcOc/Friendly-Web?node-id=2951-6521&t=vRbZm3kuUpqqIOi6-1)

## How To Use This Doc

- Treat `mf-tokens.zip` and the Figma file as the source of truth.
- Prefer semantic tokens before primitive tokens.
- Component tokens override semantic tokens when both apply.
- Prefer component tokens before inventing one-off component values.
- Do not rely on older names from prior docs when a different exported token name exists now.
- If a value is shown here as a token reference, preserve that indirection in implementation when possible.

## Implementation Decision Hierarchy

When implementing UI in this repo:

1. Use an existing component variant if one exists in Figma or code.
2. Else compose from approved primitives and documented tokens.
3. Else reuse an existing repo pattern.
4. Else stop and report the mismatch.

Never:

- create new component variants
- introduce new tokens
- derive implementation values directly from raw Figma primitives when a system mapping exists
- invent new APIs or props just to match a one-off design detail

## Figma Interpretation Rules

Figma expresses visual intent, not literal implementation structure.

Do not implement literally:

- arbitrary spacing values
- raw hex values
- frame nesting
- layer naming
- one-off shadows or radii

Always map Figma output to:

- component tokens first
- semantic tokens second
- approved primitives only when no higher-level token applies

## Invention Policy

The agent must not:

- create new component variants
- define new tokens
- introduce new props or APIs to support one-off styling
- create custom responsive role names that duplicate exported responsive aliases

If no exact mapping exists:

- use the closest valid system pattern
- document the mismatch explicitly
- do not invent a new system concept to close the gap

## Required Implementation Process

1. Identify the component type and nearest valid variant.
2. Map visual properties to component tokens, semantic tokens, or approved primitives.
3. Identify which Figma details should be ignored because they are not system-backed.
4. Implement using the closest valid system-compliant pattern.
5. Validate before finalizing.

## Mismatch Handling

If a design does not map cleanly:

1. Select the nearest valid system pattern.
2. Do not invent a new structure, token, variant, or API.
3. Document the difference between the design and the system-backed implementation.
4. Continue with the system-compliant implementation unless the mismatch blocks usability or correctness.

## Validation Checklist

Before finalizing implementation, confirm:

- no hardcoded values are used where a documented token exists
- component tokens are used before semantic tokens when both apply
- semantic tokens are used before primitives when both apply
- no new variants, tokens, or one-off APIs were introduced
- typography uses role tokens and responsive aliases instead of hardcoded breakpoint-specific sizes
- implementation follows existing repo patterns where available

If any item fails, revise once before final output.

## Anti-Patterns

Do not:

- recreate Figma structure literally
- introduce slight variations of existing components
- hardcode spacing or typography values when tokens exist
- create single-use wrapper components just to preserve a one-off frame structure
- derive tokens from raw values instead of mapping to an existing system token

## Decision Examples

### Example: Button From Figma

Figma shows:

- `18px` horizontal padding
- a custom shadow

Correct implementation:

- use the nearest spacing token such as `space-16` or `space-20` based on the existing button pattern
- ignore the shadow unless and until shadow tokens are exported

Why:

- spacing must align to the documented scale
- elevation is not yet tokenized in the export

### Example: Heading At Desktop

Figma shows:

- a larger desktop heading size
- a smaller mobile heading size

Correct implementation:

- use the matching role token such as `Heading.size-base` or `Heading.size-large`
- do not hardcode separate mobile and desktop font-size values

Why:

- responsive aliases already encode the breakpoint behavior
- role tokens are the semantic entry point for implementation

### Example: Card Surface

Figma shows:

- a card with a subtle background and rounded corners
- a radius that looks visually close to `6px`

Correct implementation:

- use `bg-subtle` or the nearest documented surface token
- use `radius-large` for the card unless the component reference shows a specific override

Why:

- cards are currently treated as compositions, not a fully tokenized component family
- implementation should stay on the documented radius scale instead of copying visual approximation

## What Changed In This Sync

- Initial MF export aligned to April 29, 2026.
- Token sets organized without "Mode 1" suffix for simplified reference.
- Color semantics now reflect both `Light` and `Dark` modes.
- Responsive guidance organized by `Mobile`, `Tablet`, and `Desktop` sets.
- All token sets prepared for Musician's Friend Friendly Web design system.

## Current Repo Drift

The April 29 export and the checked-in CSS token file are not in the same state right now. The CSS file should be regenerated from the current `mf-tokens.zip` export to maintain consistency.
