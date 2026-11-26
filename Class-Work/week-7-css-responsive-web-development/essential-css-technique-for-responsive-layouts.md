# Responsive Layouts
A responsive layout is a web page structure that automatically adjusts its arrangement and dimensions according to the available screen size.
- Responsive layout ka matlab hai ke website ka layout mobile, tablet aur desktop par screen size ke mutabiq adjust ho. Is ke liye CSS Flexbox aur Grid bohat useful hain.

# CSS Flexbox
CSS Flexbox is a one-dimensional layout model used to arrange elements in a row or a column. It helps create flexible layouts that adjust to the available space.
- Flexbox mein hum elements ko aik direction mein arrange karte hain — ya horizontal row mein ya vertical column mein.
.container {
    display: flex;              // display: flex; enables Flexbox.
    flex-direction: row;        // arranges items horizontally.
    gap: 20px;                  // creates space between items.
}

# CSS Grid
CSS Grid is a two-dimensional layout system used to create layouts with rows and columns. It provides control over both horizontal and vertical arrangements.
- Grid mein hum rows aur columns dono control kar sakte hain. Example: products ki gallery, dashboard cards, ya image gallery.
.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}                  // This creates three equal-width columns.


# Responsive Grid — Important Slide Concept
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}
This technique allows the grid to adjust its columns according to the available space, reducing the need for excessive media queries.
Property	         Meaning
display: grid     	 Enables CSS Grid
repeat()	         Repeats a column or row pattern
auto-fit	         Fits as many columns as possible in available space
minmax(250px, 1fr)	 Sets a minimum column width of 250px and allows it to grow
1fr	                 One fraction of available space
gap: 1rem	         Adds space between grid items

Roman Urdu example: Agar screen wide hai to grid mein multiple cards aa sakte hain. Agar screen narrow hai to columns kam ho jate hain. Is tarah layout available space ke mutabiq adjust hota hai.

# Flexbox vs Grid
## Flexbox	                                Grid
One-dimensional	                            Two-dimensional
Row or column	                            Rows and columns
Useful for navigation bars	                Useful for dashboards and galleries
Controls items along one main direction 	Controls both rows and columns

Exam tip: Flexbox = One-dimensional. Grid = Two-dimensional.

## Important Long Question
Q1: Explain how CSS Grid helps create responsive layouts.

CSS Grid is a two-dimensional CSS layout system that allows developers to create flexible layouts using rows and columns. It is useful in responsive web development because it can automatically adjust the number and size of columns according to the available screen space.
The repeat(), auto-fit(), and minmax() functions help create flexible grid structures. For example:
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}
This layout creates columns with a minimum width of 250px and allows them to expand to use available space. It reduces the need for excessive media queries.













