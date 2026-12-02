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
