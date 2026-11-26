# Part 1 — Mobile-First Design Strategy
Mobile-First Design Strategy is a web development approach in which a website is initially designed and developed for smaller screens, such as mobile devices. Additional styles and features are then progressively added for larger screens, such as tablets and desktops, using CSS media queries.It improves performance, user experience, and supports progressive enhancement.
- Explanation (Roman Urdu)
Mobile-first ka matlab hai ke hum website design karte waqt sab se pehle mobile screen ko consider karte hain.
- Pehle mobile ke liye simple layout banate hain. Uske baad tablet aur desktop ke liye additional CSS styles add karte hain.

Example:
- Mobile: Products one column mein show hon.
- Tablet: Products two columns mein show hon.
- Desktop: Products three ya four columns mein show hon.

## Why Mobile-First Design?
A. Performance
Mobile-first design helps developers prioritize essential content and features for smaller devices.
Roman Urdu: Mobile users ke liye website ko lightweight aur efficient rakhne mein madad milti hai.

B. User Experience (UX)
It ensures that the website is easy to use and navigate on smaller screens.
Roman Urdu: Mobile par text, buttons aur navigation properly visible aur usable rehte hain.

C. Progressive Enhancement
Developers start with a basic mobile layout and progressively add styles and features for larger screens.
Roman Urdu: Pehle basic mobile design, phir tablet aur desktop ke liye extra styling.


# Part 2 — CSS Media Queries
1. Definition (English — Exam Ready)
CSS Media Queries are a CSS technique used to apply different styles to a webpage based on device or viewport characteristics, such as screen width.
- A breakpoint is a specified screen-width threshold at which a responsive layout changes its styles.
2. Explanation (Roman Urdu)
Media query browser ko batati hai ke agar screen ki width kisi specific condition ko meet karti hai, to us condition ke mutabiq CSS apply karo.

For example:
- Mobile screen par flex items vertical hon.
- Tablet aur larger screens par horizontal ho jayen.

## @media (min-width : 768){ 
    flex-direction: row;
}

Device category  |	Screen width  | CSS approach
Mobile   | 	Below 768px  |	Default styles
Tablet	 |   768px–1023px |	min-width: 768px
Desktop	 |   1024px–1439px |	min-width: 1024px
Large Screens   |	1440px and above  |	min-width: 1440px