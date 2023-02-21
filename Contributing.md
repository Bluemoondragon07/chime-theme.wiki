Want to have your own style settings or color scheme implemented into Chime? Read the guides below to find out how to easily contribute to the theme.

# Adding a Color Scheme

Adding a color scheme to Chime is simple, and consists of 4 steps.

## 3 Steps of Color Scheme Creation
1. Defining the Main Colors for Light and Dark mode.
     1. Base colors
     2. Accent color **(optional)**
     3. Hex and rgb colors **(optional)**
2. Defining how the Theme will Handle the following Classes (toggled with style settings)
     1. Colorful Headings (`.colorful-headings`)
     2. Alternate Colorful Headings (`.colorful-headings-alt`)
     3. Colorful Bold and Italic Text **(optional)**
           1. `.theme-name.colorful-bold-and-italic`
3. Typography
     1. Choose the font that your color scheme will use.
4. Pull Request
     1. Make a pull request in **Chime's Pull requests** so that I can merge your changes into the theme.

## Color Scheme Template
Use this template when creating your theme. 
```css

/* make sure to replace `.theme-name` with the class you will use to refer to your theme. 
It is recomended that this class start with `.theme`, like `.theme-notion` or `.theme-solarized`. */

.theme-name.theme-light {

/* Base Colors */
/* replace these with the main colors of your theme */
  --color-base-00: #ffffff;
  --color-base-05: #fcfcfc;
  --color-base-10: #fafafa;
  --color-base-20: #f6f6f6;
  --color-base-25: #e3e3e3;
  --color-base-30: #e0e0e0;
  --color-base-35: #d4d4d4;
  --color-base-40: #bdbdbd;
  --color-base-50: #ababab;
  --color-base-60: #707070;
  --color-base-70: #5a5a5a;
  --color-base-100: #222222;

/* Accent Color - OPTIONAL */
/* If your theme will accept user input for the accent color, DELETE THE CODE BELOW */
--accent-h: ;
--accent-s: ;
--accent-l: ;






}
``` 
