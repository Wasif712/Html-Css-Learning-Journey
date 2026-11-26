# Art Direction
Art Direction is a responsive image technique that allows developers to display different image crops or entirely different visuals based on device or viewport sizes.
- Explanation (Roman Urdu)
Suppose aapki website par aik hero image hai.
- Mobile par portrait image dikhani hai.
- Desktop par wide landscape image dikhani hai.
Yahan hum sirf aik image ko chhota ya bara nahi kar rahe, balkay device ke mutabiq image ka crop ya visual hi change kar rahe hain.

# HTML <picture> Element
The HTML <picture> element is used to provide multiple image sources so that the browser can select an appropriate image based on specified media conditions.

<picture>
    <source
        media="(min-width: 768px)"
        srcset="wide-hero.jpg">

    <img
        src="portrait-hero.jpg"
        alt="Hero Image">
</picture>

## Element / Attribute	     Purpose
<picture>	                 Container for multiple image sources
<source>	                 Defines an alternative image source
media	                     Specifies the condition for using a source
min-width: 768px	         Applies when viewport is 768px or wider
srcset	                     Provides the image file to use
<img>	                     Provides the default/fallback image
alt	                         Provides alternative text

Browser pehle <source> ki media condition check karta hai. Agar condition match ho jaye to wide image select kar sakta hai. Agar condition match na ho to <img> wali portrait image use hoti hai.

Important Concept: The <picture> element does not simply resize the same image. It allows the browser to select a different image source depending on the media condition.

Remember for exams:
- Desktop: wide-hero.jpg
- Mobile: portrait-hero.jpg
- Breakpoint: 768px
- HTML element: <picture>

Difference Between <img>, srcset and <picture>
Feature	Main purpose
<img>	Displays an image
srcset	Offers multiple image resolutions
sizes	Describes expected image display width
<picture>	Allows different image sources based on conditions

University exam tip: srcset and sizes are primarily used for responsive resolution, whereas <picture> is used for art direction.

Part 4 — Complete Lab Practical
Task: Create a Responsive Hero Section
Requirements:
1. Create an HTML document.
2. Add the viewport meta tag.
3. Use the <picture> element.
4. Display a wide image on screens 768px and above.
5. Display a portrait image on smaller screens.
6. Add alternative text using alt.