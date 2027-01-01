---
name: jeff-skill-angular-ui-patterns
description: My standard look and UI patterns for Angular + Tailwind apps, with exact markup and signal state — page header with the user's name, data table, filter, popups, user profile popup, entry form, info lines, collapsible section, first-time setup, landing page and privacy policy. Use when building, changing or reviewing any screen, list, table, popup, modal, dialog, profile, settings, form, tag editor, collapsible section, landing page or privacy policy in an Angular app.
---

# Angular UI Patterns

One plain look for every signed-in screen: black text on white, gray double borders, colored words for actions. When a screen needs one of these patterns, copy it exactly; don't invent a variant or add a component library. Change only the labels, names, starting state and content, plus any option the pattern's reference file allows.

If the repo's `CLAUDE.md` sets a different look, follow that and use only the patterns it doesn't cover.

## Patterns (read on demand)

| Read                                                                   | When                                                                                                                       |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| [references/theme-tokens.md](references/theme-tokens.md)               | Once per app, before the first pattern: the colors and the forms plugin they all need                                      |
| [references/page-shell.md](references/page-shell.md)                   | The page frame: title, the user's name that opens their profile, footer, loading spinner, switching between several        |
| [references/data-table.md](references/data-table.md)                   | Showing a list of records: table, row actions, filter, load more, empty and loading text                                   |
| [references/popups.md](references/popups.md)                           | Any popup, modal or dialog: the shared box, form fields and saving, tags, picking from a list                              |
| [references/user-popup.md](references/user-popup.md)                   | The user profile: email, display name, settings, codes, members, lists the user manages; also any `label: value edit` line |
| [references/entry-form.md](references/entry-form.md)                   | Fields and the Save button on a page, reaching a limit, and plain `label: value` info lines                                |
| [references/collapsible-section.md](references/collapsible-section.md) | A section opens and closes: collapsible, foldable, expandable, accordion, show/hide                                        |
| [references/first-time-setup.md](references/first-time-setup.md)       | A signed-in user has nothing yet: get started, create or join a group                                                      |
| [references/public-pages.md](references/public-pages.md)               | The landing page and the sign-in failed message                                                                            |
| [references/privacy-policy.md](references/privacy-policy.md)           | The privacy policy page                                                                                                    |

## Rules for every pattern

The landing page has its own look; its reference file says what differs.

- **Actions are colored words**, a `<span>` (or the whole table cell) with `cursor-pointer` and `(click)`: `text-link` to open, edit, add or save, `text-destructive` to delete, close or cancel. Real buttons are only the collapsible heading and a page form's `Save`.
- An unavailable action stays in place as `text-faint-foreground` with no `cursor-pointer`, and its handler returns early.
- Delete and close are a capital `X`, never `×` or an icon. Use `-`, not `—`. No icons except the collapsible's chevron.
- **Every delete or removal asks first**: `confirm('Are you sure you want to delete <name>?')`, naming the thing as the user sees it. Always the word "delete".
- **Messages** are one line on `bg-error pl-1`, next to what failed: `mt-4 text-sm` on a page, `mt-2 text-xs` in the user popup, `mb-2` above the actions in an edit popup. Clear the message when the user tries again. No toasts.
- **Spacing**: `mt-4` between blocks on a page, `mt-3` between lines in a popup, `<hr class="my-4 border-line" />` between sections.
- No cards, shadows, rounded containers, colored buttons or hover effects.
- No ARIA, roles, `tabindex`, keyboard or focus code unless the user asks for accessibility.
- After a failed save, keep what the user typed. Don't reload data to cover an edge case; show the message.
