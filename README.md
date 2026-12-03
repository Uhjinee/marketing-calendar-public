# marketing-calendar-public
Public marketing events viewer

## Solution filters

The calendar initially shows all solutions with "전체 보기" (View all) active.
The three solution pills remain unselected until an individual filter is chosen.
Clicking Copilot, Cloud & AI, or Security leaves All mode and selects that
category. Further category clicks add or remove individual selections.
Selecting all three does not switch back to All mode; each still toggles
independently. Removing the last selectable category or using the separate
"전체 보기" reset control restores All mode. Selected pills use the original
category fills and white text, with stronger borders and bold labels.
Label space is reserved so selections do not change button widths.
Unselected pills retain a
subtle category-colored background, without checkmarks or glow.
Both View all and solution toggle states are exposed through `aria-pressed`.
The helper text explains that multiple solutions can be selected to filter webinars.

Multi-Solution (All CSAs) events are always included regardless of the category
selection, even though Multi-Solution is not a selectable solution pill.
A non-interactive purple-dot legend identifies these shared events above the
calendar. The short filter hint stays near the buttons; selection counts remain
available to assistive technology without adding visual clutter.
Search scope is explained once below the search field.

## Highlight registration guidance

The sidebar keeps highlights, on-demand content, and shortcuts in that order.

Discovery catalog highlights are recognized by the HTTPS
`events.microsoft.com/flow/microsoft/microsoftds/catalog/page/unauthsession`
URL path, not their editable title or query parameters. For these highlights,
the first nonempty line of `description` remains the sidebar introduction.
Subsequent nonempty lines become registration guidance in a native modal dialog,
opened by the upper-right lightbulb "Discovery 등록 방법" button or the sidebar's
"Discovery 등록 방법 보기" button. The dialog title also names Discovery Sessions
to connect the guidance to its highlight. Escape, the close button, or clicking the backdrop closes
the dialog and restores focus to its opener; keyboard focus stays inside while open.
The utility button is hidden when no eligible guides exist. The original title,
metadata, description text, and registration URL are retained.

No JSON or Admin schema changes are required: edit the existing description
with the introduction on its first line and registration details on following
lines. A single-line description or a different URL path keeps the original
sidebar presentation instead of guessing where to split. If Microsoft changes
the catalog endpoint, update the Viewer matcher. Other highlights are unchanged.
