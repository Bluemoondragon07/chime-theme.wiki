> # THIS PAGE IS A WORK-IN-PROGRESS 

Want to have your own style settings or color scheme implemented into Chime? Read the guides below to find out how to easily contribute to the theme.

# Adding a Color Scheme

Adding a color scheme to Chime is simple, and consists of 4 steps.

## The 4 Steps
1. Make a copy of the `theme.css` file in **🔔 Chime**'s folder and move it to `.obsidian/themes/`. This is the file that you will modify.
2. Make Changes to the File.
     1. Add the class you will use to refer to your theme into the Style Settings section.
     2. Copy the **Color Scheme Template** below and paste it below the last theme in the file. Make changes to the template portion, aiming to keep the code as clean as possible. Delete the instruction comments after you finish making changes in each section.
3. Test your Color Scheme
4. Make the Pull Request in the Chime repository.

These steps will be explained in more detail below.

## Step 1: Copy the `theme.css` File
First, make sure that 🔔 Chime is installed from the community themes and updated to the latest version.
Next, open up your system's File Explorer. Navigate to your vault and go to `.obsidian/themes/🔔 Chime/`. In this folder, copy the `theme.css` file.
Go back one folder and paste the file in `.obsidian/themes/`. Rename the file to `New Chime.css` so that you don't confuse it with the original theme.

## Step 2: Creating your Color Scheme

### Enable `New Chime` File
Before we begin changing the css, we must enable the theme file we just created. Go to `settings > appearance` and change the theme to `New Chime (legacy)` (the `legacy` part appears because it is a plain css file by itself). Now we can begin coding.

### Create the Style Settings Option
We need to be able to see the color scheme in action while we're creating it. 

### Styling

#### 3 Parts of a Color Scheme
There are 3 parts that make up each color scheme in Chime. Most of the components that make up these parts are optional.

1. Defining the Main Colors for Light and Dark mode.
     1. Base colors
     2. Accent color **(optional)**
     3. Hex and rgb colors **(optional)**
2. Defining how the Theme will Handle the following Classes - **This step is entirely optional. It's up to you whether to change the default values or not.**
     1. Colorful Headings (`.colorful-headings`) 
     2. Alternate Colorful Headings (`.colorful-headings-alt`)
     3. Colorful Bold and Italic Text 
           1. `.theme-name.colored-bold-and-italic`
3. Typography
     1. Choose the font that your color scheme will use.


#### Color Scheme Template
Use this template when creating your color scheme. 

```css

/* --------- (theme name in lowercase letters) --------- */
/* ---- BY: author ----- */

/* make sure to replace `.theme-name` with the class you will use to refer to your theme. 
It is recomended that this class start with `.theme`, like `.theme-notion` or `.theme-solarized`. */

/* ------ light mode ------ */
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
  --accent-h: 254;
  --accent-s: 80%;
  --accent-l: 68%;

/* Hex and RGB Colors - OPTIONAL */
--color-red-rgb: 233, 49, 71;
  --color-red: #E93147;
  --color-green-rgb: 8, 185, 78;
  --color-green: #08B94E;
  --color-orange-rgb: 236, 117, 0;
  --color-orange: #ec7500;
  --color-yellow-rgb: 224, 172, 0;
  --color-yellow: #e0ac00;
  --color-cyan-rgb: 0, 191, 188;
  --color-cyan: #00bfbc;
  --color-blue-rgb: 8, 109, 221;
  --color-blue: #086DDD;
  --color-purple-rgb: 120, 82, 238;
  --color-purple: #7852EE;
  --color-pink-rgb: 213, 57, 132;
  --color-pink: #D53984;
}

/* ------ dark mode ------ */

.theme-name.theme-dark {

/* Base Colors */
/* replace these with the main colors of your theme */
  --color-base-00: #1e1e1e;
  --color-base-10: #242424;
  --color-base-20: #262626;
  --color-base-25: #2a2a2a;
  --color-base-30: #363636;
  --color-base-35: #3F3F3F;
  --color-base-40: #555;
  --color-base-50: #666;
  --color-base-60: #999;
  --color-base-70: #bababa;
  --color-base-100: #dadada;

/* Accent Color - OPTIONAL */
  --accent-h: 254;
  --accent-s: 80%;
  --accent-l: 68%;

/* Hex and RGB Colors - OPTIONAL */
/* NOTE - if you want these colors in light mode to be the same as in dark mode,
simply delete the code below and move the corresponding color mappings under `.theme-name.theme-light` to just a separate section `.theme-name`. */
  --color-red-rgb: 233, 49, 71;
  --color-red: #E93147;
  --color-green-rgb: 8, 185, 78;
  --color-green: #08B94E;
  --color-orange-rgb: 236, 117, 0;
  --color-orange: #ec7500;
  --color-yellow-rgb: 224, 172, 0;
  --color-yellow: #e0ac00;
  --color-cyan-rgb: 0, 191, 188;
  --color-cyan: #00bfbc;
  --color-blue-rgb: 8, 109, 221;
  --color-blue: #086DDD;
  --color-purple-rgb: 120, 82, 238;
  --color-purple: #7852EE;
  --color-pink-rgb: 213, 57, 132;
  --color-pink: #D53984;
}

/* ------ classes - OPTIONAL ------ */

/* ---- colorful headings ---- */

/* -- normal -- */
.theme-name.colorful-headings {
    --h1-color: var(--color-red);
    --h2-color: var(--color-orange);
    --h3-color: var(--color-yellow);
    --h4-color: var(--color-cyan);
    --h5-color: var(--color-blue);
    --h6-color: var(--color-purple);
}

/* -- alternate -- */
.theme-name.colorful-headings-alt {
    --h1-color: var(--color-red);
    --h2-color: var(--color-orange);
    --h3-color: var(--color-yellow);
    --h4-color: var(--color-cyan);
    --h5-color: var(--color-blue);
    --h6-color: var(--color-purple);
}

/* ---- colorful bold and italic ---- */
.theme-name.colored-bold-and-italic {
    --bold-color: var(--color-red);
    --italic-color: var(--color-blue);
}

/* ------ typography - OPTIONAL ------ */
/* any of the fonts already included in Chime will work here. You can check which fonts are pre-included by enabling **Chime** in Obsidian, 
opening up Style Settings, navigating to **Text**, and browsing through the custom fonts. If you want to use a different font, you can import
one from Google Fonts and add it to the very top of the file with the other fonts. Try to use the pre-included fonts when you can to save loading times. */

.theme-name {
--font-default: 'Inter', sans-serif;
/* optionally, you may change the heading fonts as well */
--h1-font: inherit;
--h2-font: inherit;
--h3-font: inherit;
--h4-font: inherit;
--h5-font: inherit;
--h6-font: inherit;
}

``` 

## Step 3: Testing

## Step 4: Make the Pull Request