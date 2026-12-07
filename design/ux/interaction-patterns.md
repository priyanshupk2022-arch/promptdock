# Interaction Pattern Library

> **Status**: In Design
> **Author**: [user + ux-designer]
> **Last Updated**: 2026-12-07
> **Template**: Interaction Pattern Library

---

## Approved decisions

- Product is PromptDock, a browser prompt library, not a game.
- Input method is keyboard and mouse only.
- Pattern Catalog and Patterns are approved. Thirteen current behaviors are recorded.
- Density is terse. Wireframe descriptions and interaction bullets only.

---

## Overview

PromptDock’s pattern library records the browser app under keyboard and mouse. Thirteen patterns describe the current page. Six planned additions were specified under Gaps and are now implemented in `index.html`. No accessibility tier is committed. There is no gamepad target and no game engine.

---

## Pattern Catalog

- Sidebar navigation: Library
- Search: Library
- Create and edit prompt: Editor dialog
- Validation feedback: Editor dialog, Variable dialog
- Prompt cards: Library
- Favorites: Library
- Copy: Library
- Variable fill-in before copy: Variable dialog
- Delete confirmation: Delete dialog
- Empty states: Library
- Copy confirmation: Library
- First-visit sample prompts: Library
- Narrow-screen navigation: Library at 840px and below

## Standard controls

| Control | In PromptDock |
| --- | --- |
| Button | Used. New prompt, Save, Cancel, Copy, Edit, Delete, and the menu button. |
| Toggle | Used as the favorite star. There is no generic toggle. |
| Dropdown | Used as the category select inside Create and edit prompt. |
| Grid | Used by Prompt cards. |
| Modal and dialog | Used. Editor, variable fill-in, and delete. |
| Toast | Used. Copy confirmation. |
| Input field | Used in the editor and the variable dialog. |
| Scroll | Used by the card preview and the page. |
| Slider | Not used. |
| List | Not used. Cards are a grid. |
| Tooltip | Not used. |
| Progress bar | Not used. |
| Tab bar | Not used. Sidebar views are buttons. |

## Patterns

### Sidebar navigation

**Category**: Navigation
**Used In**: Library

**Description**:

```
PromptDock
Your Personal AI Prompt Library
[Prompts n] [Favorites n]
LIBRARY
 All prompts n
 Favorites n
CATEGORIES
 Coding n
 Research n
 Business n
 Writing n
 Other n
[New prompt]
```

**Specification**:
- The sidebar is 260px, sticky, and full height. All prompts starts selected.
- Counts cover the whole library. Search does not change them. A favorite in Coding counts in Prompts, Favorites, and Coding.
- The active button uses the accent style and `aria-current="page"`.
- Choosing a view sets the heading to All prompts, Favorites, or the category name, then redraws the cards. The choice is not stored. Reload returns to All prompts.
- New prompt closes the narrow drawer, then opens the editor. There is no Settings, Recent, or chip row.
- A keyboard user can Tab to each view button and New prompt, then press Enter or Space.

**Accessibility**: The active view sets `aria-current="page"`. View buttons and New prompt are in tab order. Enter or Space activates them.

**Implementation notes**: The sidebar is in `index.html`. The selected view is kept in memory only. Counts are derived from `promptdock-prompts`.

**When to Use**: The user switches among All prompts, Favorites, and the five categories.
**When NOT to Use**: The user is matching text. Search does that.
**Reference**: none

### Search

**Category**: Input
**Used In**: Library

**Description**:

```
[Open navigation] [Search title, content, or category] [New prompt]
```

**Specification**:
- One search field sits in the top bar. Placeholder is "Search title, content, or category". There is no search button and no clear button.
- Each input event filters the current view. The match is a case-insensitive substring of title, description, content, or category. The placeholder does not mention description. The code searches it.
- The line under the heading reads "1 prompt" or "N prompts" for the filtered count. Sidebar counts stay on the full library.
- A blank field, including spaces only, shows the current view unfiltered. The query is not stored. Reload clears it.
- A keyboard user can Tab to the field and type. No shortcut moves focus there.

**Accessibility**: One text field in tab order. No access key. The filtered count is text under the heading.

**Implementation notes**: An input listener in `index.html` filters the in-memory list. The query is not written to `promptdock-prompts`.

**When to Use**: The user narrows the current view by text.
**When NOT to Use**: The user wants a stored view. The sidebar views do that.
**Reference**: none

### Create and edit prompt

**Category**: Modal
**Used In**: Editor dialog

**Description**:

```
New prompt | Edit prompt [x]
Title Required
[................]
Description
[................]
Category
[Coding v]
Content Required
[Write the prompt. Use {{variable_name}} for fill-in fields.]
[error banner]
 [Cancel] [Save prompt | Save changes]
```

**Specification**:
- New prompt is in the sidebar and in the top bar. The dialog title is "New prompt" and the submit button is "Save prompt". Fields start empty. Category is the current category view, or Coding when the view is All prompts or Favorites.
- Edit on a card opens the same dialog titled "Edit prompt" with "Save changes" and that prompt's title, description, content, and category. Favorite is unchanged.
- Title max length is 160. Description max length is 400. Description may be empty. Category is Coding, Research, Business, Writing, or Other. Content is a monospace field.
- Save trims title, description, and content, writes `promptdock-prompts`, closes the dialog, and redraws. A new prompt is not a favorite. Edited prompts sort to the top by `updatedAt`. There is no success toast.
- Cancel, the close icon, the backdrop, and Escape close without writing. Opening this dialog closes the variable dialog and the delete dialog. The page behind does not scroll.
- A keyboard user lands on Title. Escape closes the dialog. Tab is not trapped inside it.

**Accessibility**: Focus moves to Title on open. Escape closes without saving. Tab can leave the dialog.

**Implementation notes**: One dialog in `index.html`. Save trims the fields, sets `updatedAt`, and writes `promptdock-prompts`.

**When to Use**: The user adds a prompt or changes title, description, category, or content.
**When NOT to Use**: The user only wants a copy. Copy does that without opening this dialog.
**Reference**: none

### Validation feedback

**Category**: Feedback
**Used In**: Editor dialog, Variable dialog

**Description**:

```
[red banner] Title and content are required.
[red banner] Fill in every variable before copying.
```

**Specification**:
- The editor blocks save when trimmed title or trimmed content is empty. Both empty shows "Title and content are required." Title only shows "Title is required." Content only shows "Content is required."
- Focus moves to Title when title is empty, otherwise to Content. A category value outside the five options shows "Choose a category." The select only offers those five.
- The variable dialog shows "Fill in every variable before copying." when any trimmed field is empty. Focus stays where it is.
- The banner is a `role="alert"` block, hidden until it has text. The next successful check or a reopened dialog clears it. Max length is enforced by the fields, with no extra message.
- A keyboard user gets the focus move above. No other validation control exists.

**Accessibility**: The banner is `role="alert"`. Editor focus moves to Title or Content. The variable dialog does not move focus.

**Implementation notes**: Checks run in the save and variable-copy handlers in `index.html`. Nothing is written when a check fails.

**When to Use**: Save or variable copy is blocked for an empty required value.
**When NOT to Use**: The library list is empty. Empty states cover that.
**Reference**: none

### Prompt cards

**Category**: Data Display
**Used In**: Library

**Description**:

```
[Coding] [2 variables] [star]
Code review for a pull request
Structured review for bugs, security, and readability.
PROMPT
[scrollable prompt text]
[Copy] [Edit] [Delete]
```

**Specification**:
- Cards sit in a grid with a minimum of 320px, wrapping to one column when the space is narrower.
- Each card shows a category badge, the title, the prompt text in a scrolling preview capped at 148px, and Copy, Edit, and Delete. A non-empty description clamps to two lines. A prompt with variables shows a chip reading "1 variable" or "N variables". The badge and the chip are not buttons.
- Order is `updatedAt` descending. The heading names the view. The line under it counts the visible cards.
- Hover darkens the border and adds a shadow. The card body has no click action.
- A keyboard user can Tab to the star, Copy, Edit, and Delete. The card itself is not a control.

**Accessibility**: The star, Copy, Edit, and Delete are the only tab stops. The category badge and the variable chip are text.

**Implementation notes**: The grid is rendered in `index.html`. Prompt text is escaped. Order is `updatedAt` descending.

**When to Use**: One or more prompts match the current view and query.
**When NOT to Use**: The filtered list has no rows. Empty states replace the grid.
**Reference**: none

### Favorites

**Category**: Input
**Used In**: Library

**Description**:

```
[star outline] Add to favorites
[star filled] Remove from favorites
Favorites n
```

**Specification**:
- The star on a card toggles `favorite` and writes `promptdock-prompts` immediately. It does not change `updatedAt`, so the card stays in place.
- Off is an outline star. On is a filled accent star with `aria-pressed="true"`. The label is "Add to favorites: {title}" or "Remove from favorites: {title}".
- The Favorites view lists only starred prompts. Sidebar Favorites count and the Favorites stat match that set. New prompts start unstarred. There is no toast.
- A keyboard user can press Enter or Space on the star.

**Accessibility**: The control is a button with `aria-pressed`. Its name includes the prompt title.

**Implementation notes**: The handler toggles `favorite` and writes `promptdock-prompts`. It does not change `updatedAt`.

**When to Use**: The user marks a prompt or opens the Favorites view.
**When NOT to Use**: The user is deleting a prompt. Delete confirmation does that.
**Reference**: none

### Copy

**Category**: Input
**Used In**: Library

**Description**:

```
[Copy]
```

**Specification**:
- Copy reads the saved content. A prompt with no `{{variable}}` tokens copies that text at once.
- A token is `{{name}}` with optional spaces inside the braces. The name starts with a letter or underscore and continues with letters, digits, or underscores. Other brace text stays literal and does not open the variable dialog.
- The browser clipboard is used on a secure page. Otherwise the page falls back to a temporary selection copy. Success shows the toast "Copied". Failure shows "Copy failed".
- Copy does not change the prompt or `updatedAt`.
- A keyboard user can press Enter or Space on Copy. With no variables, that copies immediately.

**Accessibility**: Copy is a button. With no variables, Enter or Space copies immediately.

**Implementation notes**: `index.html` uses `navigator.clipboard.writeText` and falls back to a temporary selection copy. The record is not modified.

**When to Use**: The user wants the prompt text on the clipboard.
**When NOT to Use**: The content has one or more variables. Variable fill-in runs first.
**Reference**: none

### Variable fill-in before copy

**Category**: Modal
**Used In**: Variable dialog

**Description**:

```
Fill in variables [x]
"{title}" uses N variables. Fill them in and the completed prompt is copied.
Project name {{project_name}}
[................]
 [Cancel] [Copy prompt]
```

**Specification**:
- Copy opens this dialog when the content has at least one valid token. The static intro is replaced with the title and the variable count.
- One text field appears per unique name, in first-seen order. The label turns underscores into spaces and capitalizes the first character, and shows the token beside it. Filled values are not saved.
- Copy prompt substitutes the trimmed values and then runs Copy. Cancel, the close icon, the backdrop, and Escape close without copying. Opening this dialog closes the editor and the delete dialog.
- An empty field shows the validation banner and does not copy.
- A keyboard user lands on the first field. Escape closes the dialog. Tab is not trapped inside it.

**Accessibility**: Focus moves to the first field. Escape closes without copying. Tab can leave the dialog. An empty field shows the alert banner.

**Implementation notes**: Fields are built from unique valid tokens in the content. Filled values are discarded after copy.

**When to Use**: Copy was clicked and the content contains variables.
**When NOT to Use**: The content has no variables. Copy writes it directly.
**Reference**: none

### Delete confirmation

**Category**: Modal
**Used In**: Delete dialog

**Description**:

```
Delete this prompt? [x]
"{title}" will be removed from your library. This cannot be undone.
 [Cancel] [Delete]
```

**Specification**:
- Delete on a card opens this dialog. The body uses that title and says the removal cannot be undone.
- Delete removes the prompt, writes `promptdock-prompts`, closes the dialog, and redraws. There is no undo and no toast.
- Cancel, the close icon, the backdrop, and Escape leave the prompt in place. Opening this dialog closes the editor and the variable dialog.
- A keyboard user lands on Delete. Escape cancels. Tab is not trapped inside the dialog.

**Accessibility**: Focus moves to Delete. Escape leaves the prompt in place. Tab can leave the dialog.

**Implementation notes**: Confirming delete removes the record and writes `promptdock-prompts`. There is no undo stack.

**When to Use**: The user clicked Delete on a card.
**When NOT to Use**: The user wants to unstar a prompt. The star does that.
**Reference**: none

### Empty states

**Category**: Feedback
**Used In**: Library

**Description**:

```
No matching prompts
Nothing matches "{query}". Try another word, or switch the sidebar view.

No favorites yet
Star a prompt and it will show up here.

No prompts in {category}
Add a prompt in this category, or choose another view.

No prompts yet
Create your first prompt to start the library.
```

**Specification**:
- A dashed panel replaces the grid when the filtered list is empty. The "0 prompts" line remains above it. The panel has no button.
- A non-empty query wins over the view messages. The query is shown in quotes.
- Favorites with an empty query says "No favorites yet". A category with an empty query says "No prompts in {category}". All prompts with an empty library says "No prompts yet".
- Deleting every prompt stores `[]`. The next load stays empty and does not restore the samples.
- A keyboard user finds no control in the panel. Sidebar buttons and New prompt remain available.

**Accessibility**: The empty panel has no tab stop. Sidebar views and New prompt remain available.

**Implementation notes**: `index.html` picks the message from the query, then the view. The panel renders no button.

**When to Use**: The current view and query produce no cards.
**When NOT to Use**: At least one card matches. Prompt cards show those.
**Reference**: none

### Copy confirmation

**Category**: Feedback
**Used In**: Library

**Description**:

```
[Copied]
```

**Specification**:
- A dark toast sits at the bottom center. Copy shows "Copied" or "Copy failed". A failed write to `promptdock-prompts` shows "Could not save".
- The toast has `role="status"` and `aria-live="polite"`. It ignores pointer input. A new message replaces the old one and restarts the timer. It hides after 1.8 seconds.
- Save, delete, and favorite do not show a success toast. Reduced-motion preference removes the toast transition.
- A keyboard user cannot focus or dismiss the toast.

**Accessibility**: The toast is `role="status"` and `aria-live="polite"`. It is not focusable and hides after 1.8 seconds.

**Implementation notes**: One toast node in `index.html`. Copy sets "Copied" or "Copy failed". A thrown write sets "Could not save".

**When to Use**: Copy finishes, or a write to `promptdock-prompts` throws.
**When NOT to Use**: A form field is invalid. Validation feedback covers that.
**Reference**: none

### First-visit sample prompts

**Category**: Data Display
**Used In**: Library

**Description**:

```
All prompts
7 prompts
[seven sample cards]
```

**Specification**:
- When `promptdock-prompts` is missing, the page writes seven prompts and shows them under All prompts. There is no welcome dialog and no dismiss control.
- The samples are Code review for a pull request (Coding, favorite, `project_name`, `tech_stack`, `language`), Explain this error (Coding, `language`, `project_name`, `error_message`), Research briefing (Research, favorite, `topic`, `audience`), Compare conflicting sources (Research, no variables), Meeting brief (Business, `project_name`, `audience`, `goal`), Edit for clarity (Writing, favorite, `draft`), and Plan the day (Other, no variables).
- A stored value is kept. Invalid JSON or a non-array becomes an empty library and does not reseed. A stored `[]` stays empty. A storage read that throws is treated like a missing key and seeds.
- Records without a string id, title, and content are dropped. An unknown category becomes Other.
- A keyboard user gets the same card controls as any later visit. No extra key is handled.

**Accessibility**: Sample cards use the same star, Copy, Edit, and Delete controls as any later visit.

**Implementation notes**: `index.html` writes seven prompts only when `promptdock-prompts` is missing or the read throws. A stored `[]` is kept.

**When to Use**: This browser has no `promptdock-prompts` key yet.
**When NOT to Use**: The key already exists, including an empty array.
**Reference**: none

### Narrow-screen navigation

**Category**: Overlay
**Used In**: Library at 840px and below

**Description**:

```
[menu] [Search........] [New]
+---------------- drawer -----------+
| sidebar controls |
+-----------------------------------+
[dim overlay under the top bar]
```

**Specification**:
- At 840px and below, the menu button is shown and the sidebar slides in from the left, starting under the top bar. The top-bar label shortens from "New prompt" to "New". Sidebar New prompt keeps its full label.
- The menu button toggles the drawer and the dim overlay. `aria-expanded` switches, and the label switches between "Open navigation" and "Close navigation". A view choice or sidebar New prompt closes the drawer. The overlay click closes it.
- Top-bar New does not close the drawer. Above 840px the menu button is hidden and the sidebar stays on screen.
- Escape closes the drawer only when no dialog is open. Dialog Escape order is delete, then variables, then editor. A closed drawer stays in tab order because it is only moved off screen.
- A keyboard user can Tab to the menu button and press Enter or Space. Escape closes an open drawer when no dialog is open.

**Accessibility**: The menu button exposes `aria-expanded` and switches between "Open navigation" and "Close navigation". Escape closes the drawer only when no dialog is open. A closed drawer stays in tab order.

**Implementation notes**: At `max-width: 840px` the same sidebar is translated off screen. The top bar shortens "New prompt" to "New".

**When to Use**: The window is 840px wide or narrower.
**When NOT to Use**: The window is wider. The sidebar is already on screen.
**Reference**: none

---

## Animation Standards

| Surface | Motion | Duration | Reduced motion |
| --- | --- | --- | --- |
| Toast | Opacity and an 8px rise | 0.18s ease | Transition removed |
| Narrow sidebar | Slides in from the left | 0.2s ease | Transition removed |
| Hover on nav, cards, stars, and buttons | Color, border, or shadow changes | None. The change is instant. | Unchanged |

`prefers-reduced-motion: reduce` sets `transition: none` on every element. Dialogs do not animate. The page has no other motion.

## Sound Standards

| Event | Sound |
| --- | --- |
| Copy, save, delete, favorite, navigation, validation, and toast | None. The page plays no audio. |

## Gaps & Patterns Needed

### Recent prompts

- A sidebar view named Recent.
- Recent is the five prompts with the latest `updatedAt`.
- Copy and favorite do not change `updatedAt`.

### Settings

- A sidebar destination named Settings.
- It explains that prompts stay in this browser under `promptdock-prompts`.
- It has no toggles and no delete-all action, because no setting was specified.

### Category filter chips

- Chips in the main workspace for All, Coding, Research, Business, Writing, and Other.
- The chips and the sidebar set the same view.

### Empty-state actions

- Each empty panel has one button.
- No matches offers Clear search.
- No favorites offers All prompts.
- An empty library, an empty category, and an empty Recent view offer New prompt.

### Last edited on cards

- Each card shows a last-edited line from `updatedAt`.
- The line is relative through yesterday, then a short date.

### Variable insertion help

- The editor shows a static hint for `{{name}}`.
- It does not insert tokens with a button.
- Copy still opens the variable dialog when tokens are present.

## Open Questions

- No accessibility tier is committed. The review dimension stays NOT ASSESSED. The user chose to redesign the page anyway.
- No GDD exists. GDD alignment stays NOT ASSESSED. The user chose to redesign the page anyway.
- No engine is configured.
