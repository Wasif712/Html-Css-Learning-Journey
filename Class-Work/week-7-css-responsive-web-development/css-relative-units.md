# CSS Relative Units
CSS relative units are measurement units whose values depend on another reference, such as the parent element's font size, the root element's font size, or the viewport dimensions.
Relative units ka matlab hai ke size hamesha fixed nahi hota. Woh kisi doosri cheez ke size ke mutabiq change ho sakta hai, jaise parent element, root font size, ya screen ki width aur height.

rem, em, %, vw, vh, and clamp() : These units help developers create flexible typography, spacing, and dimensions for responsive websites.

## rem — Root EM
The rem unit is a relative CSS unit based on the font size of the root HTML element.
By default, browsers commonly use a root font size of 16px.
Calculation:
- 1rem = 16px
- 2rem = 32px
- 1.5rem = 24px
- 0.5rem = 8px
rem HTML ke root font size ko reference banata hai. Agar root size 16px hai to 2rem ka matlab 32px hoga.

## em — Parent-Based Relative Unit
The em unit is a relative CSS unit generally based on the computed font size of the element's parent when used for properties such as font-size.
.parent {
    font-size: 20px;
}
.child {
    font-size: 1.5em;
}
Calculation: 20 × 1.5 = 30px.

Roman Urdu: Agar parent ka font size 20px hai aur child ka font size 1.5em hai, to child ka font size 30px hoga.
Important: For properties other than font-size, em is generally calculated using the element's own computed font size. This is an additional clarification.

# Difference Between rem and em
## rem                                   	    em
Based on root font size	For                     font-size, based on parent font size
More predictable across components	            Can scale according to nesting
Useful for consistent typography and spacing	Useful for component-relative sizing

Exam tip: rem = Root. em = Parent context (when setting font-size).

## Percentage %
The percentage unit represents a value relative to a reference size, often the containing element's corresponding dimension.
.container {
    width: 800px;
}
.box {
    width: 50%;
}
Calculation: 50% of 800px = 400px.
Roman Urdu: Agar parent container ki width 800px hai aur child ki width 50% hai to child 400px wide hoga.

##  — Viewport Width
The vw unit represents a percentage of the viewport's width.
- 1vw = 1% of viewport width.
- 100vw = 100% of viewport width.
Example:
.hero {
    width: 100vw;
}
If viewport width is 1200px, then 100vw = 1200px.

## vh — Viewport Height
The vh unit represents a percentage of the viewport's height.
- 1vh = 1% of viewport height.
- 100vh = 100% of viewport height.
Example:
.hero {
    height: 100vh;
}
If viewport height is 800px, then 100vh = 800px.
Roman Urdu: vw screen ki width ko follow karta hai aur vh screen ki height ko. Full-screen hero section banane ke liye 100vh use kar sakte hain.

## clamp() — Fluid Text Sizing
Important exam concept
The CSS clamp() function sets a responsive value within a defined minimum and maximum range, using a preferred value between them.
Syntax:
clamp(minimum, preferred, maximum)
Example:
h1 {
    font-size: clamp(24px, 5vw, 48px);
}

Understand the three values:
- 24px = Minimum font size.
- 5vw = Preferred responsive font size.
- 48px = Maximum font size.
The browser calculates the preferred value but keeps the final size within the minimum and maximum limits.

Agar screen choti hai to heading 24px se choti nahi hogi. Screen barhne par font size bhi barh sakta hai, lekin 48px se zyada nahi hoga.
Your lecturer specifically recommends clamp(min, preferred, max) for fluid text sizing.


## Task: Create a responsive heading and layout using relative units.
Lab test explanation:
- 100vh makes the hero section at least the viewport height.
- 80% makes the box width relative to its containing block.
- 1rem and 2rem control spacing based on the root font size.
- clamp() makes the heading responsive within limits.

