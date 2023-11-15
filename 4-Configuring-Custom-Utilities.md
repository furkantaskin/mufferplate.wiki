# Custom Utilities (Muffilities)

Custom Utilities (a.k.a Muffilities) are set of pre-defined CSS classes inspired from both Bootstrap and Tailwind. It will generate commonly used CSS classes. 

Usually, styling pseudo-elements or hover styling makes HTML file harder to read and creating component styling is not recommended for Tailwind. To prevent this, I'm trying to implement Tailwind into my project as much as possible. Current classes are

- display: `block, flex, grid, inline-block, inline-flex, none`
- position: `sticky` is missing
- Align Items
- Align Content
- Place Items
- Place Content
- Place Self
- Justify Content
- Justify Items
- Justify Self
- Flex Direction
- Flex Wrap
- Flex Status (`flex` property)
- Flex Grow
- Flex Shrink
- Text Align
- Font Weight
- Object Fit: `cover, contain, fill, none`
- Object Position
- User Select
- Pointer Events: `none, auto`
- Whitespace
- Font Size (will use px or rem depends on whether `$font-rem` is true or false)
- Line Height: Uses `leading-none` and further
- Overflow: `hidden, auto, scroll, visible`
- Aspect Ratio: `auto, square and auto`
- Background Positions
- Background Repeat
- Background Size
- Cursor: `pointer`
- Border: `none, solid, dashed, dotted`
- Border Radius: Only for globals, not directions (like left right or others) and `rounded-full`
- Appearance: `none`
- Margin: from `$spacer * $spacer-limit * -1` to `$spacer * $spacer-limit * 1`
- Padding: from 0 to `$spacer * $spacer-limit`
- Positions
- Gap
- Colors

Also it uses Bootstrap grids. Like `col-lg-12`

## Variables

```scss
$grid-breakpoints: (
  xs: 0,
  sm: 576px,
  md: 768px,
  lg: 992px,
  xl: 1200px,
  xxl: 1400px,
);

$container-max-widths: (
  sm: 540px,
  md: 720px,
  lg: 960px,
  xl: 1140px,
  xxl: 1320px,
);

$grid-gutter: 24px; // Gutter between columnss, same as Bootstrap
$number-of-col: 12; // Number of columns, same as Bootstrap
$is-mobile-first: true; // It will generate CSS file as mobile first or desktop-first
$container-no-padding: false // Remove padding from container and negative margin from .row
$spacer: 4px // Needed for margin, padding and positions
$spacer-limit // Needed for margin, padding and positions
$has-rtl: false // It will generate margin, padding and position classes applicable with RTL

```


### Mobile-First and Desktop-First Approach 

`$is-mobile-first` variable is needed to generate responsive classes. For example Tailwind is using `block` for all breakpoints and `md:block` to apply `display:block` after related width for md breakpoint. Some websites may need desktop-first approach. To provide this option, you can make it `false` and it will generate classes starting from the largest breakpoint to the xs. For example.

```html
<p class="block sm:hidden">Example</p>
```

```scss
// $is-mobile-first: true

.block{
	display: block;
}

@media screen and (min-width: 576px){
	.sm\:hidden{
		display: none;
	}
}
```

The `p` element will be hidden for viewport larger or equal than 576 px and visible for viewport lesser than 576px. But if you disable `$is-mobile-first`

```scss
// $is-mobile-first: true

.block{
	display: block;
}

@media screen and (max-width: 767px){
	.sm\:hidden{
		display: none;
	}
}
```

The `p` element will be hidden for viewport lesser or equal than 767px and visible for viewport larger than 767px.