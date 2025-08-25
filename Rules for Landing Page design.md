## Principles
- Always, mobile and up
- Consistency over flexibility
- Only once every other solution has been exhausted, then use breakpoints

Don't use gap? Use an element of variable size?

- Sections
	- Alway centre aligned
	- Sets the children to a Row and then to a Column when it can't fit them in.
	- Max width of 800px
	- The ONLY exceptions to be made is for the Hero

- Components
	- Has a minimum width of 304px (320 - 8px padding each side) but can grow to 100% width
	- By default is proportionally the same size, unless explicitly stated
	- If more than one element needs to be side by side, then put it in a component, which lives in the parent component
	- Only build reusable components as an extension of the base component and when you KNOW that you need more that one

- Elements
	- Horizontally aims to fill the component, and hug the contents in the vertical
	- 