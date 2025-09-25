Elements with Multiple CSS Classes
Description

In CSS, an HTML element can have multiple classes at the same time. To assign multiple classes, list them in the class attribute separated by spaces.

Example

CSS classes:

.error {
	color: red;
}

.large {
	font-size: 30px;
	font-family: Arial;
}


HTML element with two classes:

<p class="error large">
	lorem ipsum
</p>


The element now has both the .error and .large styles applied.

This allows combining different styles without writing duplicate CSS.

Tasks

Using the given CSS classes, style four paragraphs with different combinations of colors and font sizes.

Create three new CSS classes and assign them all at once to a single HTML element.
