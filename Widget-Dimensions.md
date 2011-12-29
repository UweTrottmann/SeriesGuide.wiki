294dp is the **biggest possible dimension** (4 cells) vertically and horizontally.

**Widget margin** for 13 and below: 5dp (because we have about 3dp shadow)

[Android Developers Documentation](https://developer.android.com/guide/practices/ui_guidelines/widget_design.html)

## Middle and Huge
**Horizontally**: 8dp (left padding) + 3dp (right padding) + 30dp (buttons) + 2*5dp (buttons padding)

**Vertically**: 8dp (top padding) + 8dp (bottom padding) + 30dp (buttons) + 2*5dp (buttons padding)

**Content item**: 37dp + 1dp (bottom padding)

**Middle total vertical (4 items)**: 16dp + 3*38dp = 135dp (goal: 146dp)

**Huge total vertical (8 items)**: 16dp + 7*38dp = 282dp (goal: 294dp)

## Small
**Horizontally**: same as middle/huge

**Vertically**: 30dp (refresh button) + 2*5dp (refresh button padding) + content = 40dp + content

**Content item**: same as middle/huge

**Small Total vertical**: 1*38dp = 38dp (goal: 64dp, because 72dp results in 2 lines on Galaxy Nexus)