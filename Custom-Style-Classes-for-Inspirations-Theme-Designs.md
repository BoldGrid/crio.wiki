# Summary #
Some Inspirations theme designs require special custom classes to be added to elements to provide the niche designs we're working on. This is due to either limitations in the core functionality of Crio or the underlying BoldGrid Theme Framework, or due to limitations in the Post and Page Builder's ability to facilitate these customizations. Sometimes, the capability is there, but would cause undue complication for the users to implement these styles via the theme or builder functionality.


## Split Hero Design ##
A Split hero design creates a header split down the center of the screen, with a solid color ( palette position 4 ) on the left side, and a background image on the right side. A translucent grey overlay is added to the top right side of the upper row to facilitate readability of the content on the top row.

### Classes ###
* theme-split-hero: Added to the `.boldgrid-section` element. This class serves as the parent class for all styles for this design.
* split-hero-top: Added to the top row of the header where the menu, site-title, and CTA button are located. If using two rows for this content, add the class to both rows.
* split-hero-bottom: Added to the bottom row of the header where the lower content goes. If using multiple rows, add the class to both rows ( not to nested rows though ).
* split-hero-left: Added to all columns inside the `.split-hero-bottom` that fall to the left of the centerline.
* split-hero-right: Added to all columns inside the `.split-hero-bottom` that fall to the right of the centerline.

### Example ###
![theme-split-hero](https://user-images.githubusercontent.com/49331357/225677141-b86b4594-1ddb-493e-89c6-cadf5178264f.png)

### SCSS ###
```
@media screen and ( max-width: 767px ) {
	.boldgrid-section.theme-split-hero {
		background: var(--color-4) !important;

		.row.split-hero-bottom {
			background: var( --color-4 );
		}
	}
}

@media screen and ( min-width: 768px ) {
	.boldgrid-section.theme-split-hero {
		position: relative;

		&::before {
			content: "";
			background: linear-gradient(to right, var( --color-4) 50%, rgba(0,0,0,0.4) 50%, rgba(0,0,0,0) 50%, rgba(0,0,0,0) 100% );
			position: absolute;
			top: 0;
			bottom: 0;
			left: 0;
			right: 0
		}

		.row.split-hero-top {
			background: linear-gradient(to right, rgba(0,0,0,0) 0%, rgba(0,0,0,0) 50%, rgba(0,0,0,0.4) 50%);
		}
	}
}
```

