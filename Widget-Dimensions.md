294dp is the **biggest possible dimension** (4 cells) vertically and horizontally.

[Android Developers Documentation](https://developer.android.com/guide/practices/ui_guidelines/widget_design.html)

## Middle and Huge
**Horizontally**: 8dp (left padding) + 3dp (right padding)

**Vertically**: 8dp (top padding) + 8dp (bottom padding)

**Content item**: 37dp + 1dp (bottom padding)

**Middle total vertical (4 items)**: 16dp + 4*38dp = 168dp

**Huge total vertical (8 items)**: 16dp + 8*38dp = 320dp (!greater than max)

## Small
**Horizontally**: 10dp (left padding) + content + 5dp (right padding) + 30dp (refresh button) + 2*5dp (refresh button padding) = 55dp + content

**Vertically**: 30dp (refresh button) + 2*5dp (refresh button padding) + content = 40dp + content

**Content item (horizontal)**: 2*textview + 3dp (airtime padding left)

**Content item (vertical)**: 2*textview (11sp) + 5dp (padding bottom)