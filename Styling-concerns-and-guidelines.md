## Concern: 
Custom styling Vuetify is unreliable because styling in local development environment defers from deployed environment.
- Vuetify classes (which can be seen when inspecting element in local development) disappear at production by design of Vuetify (examples: .v-datatable, .v-input). Do not use Vuetify classes for styling.
- Vuetify adds certain styling inline after build. We probably can't address this, so let's just hope they're being sensible about how they use this.
- Vuetify elements do not expose the tags of the child elements it uses, making Vuetify difficult to custom-style. Let's just inspect element and use SCSS nesting to style these **if necessary**.
- If a Vuetify element has multiple classes applied to it, the classes combine in the deployed environment to form a stronger cascading value, which can override our custom classes. We will use IDs to address this.

## Guidelines: 
Looking at various styling practices, here's what we should do to ensure what we see in local development is what we deploy: 
- Use Vuetify styling whenever possible.
- Use component level styling (scoped style) when there is no significant benefit to making a global class. Assign ID to root of component and use SCSS nesting to target any HTML element within root, either by tag name (seen when inspecting element for Vuetify) or by assigning classes to child elements.
- When making global classes, use "!important" on all properties. If using pseudo-elements (example: :hover or :before) or media queries, declare these after the root declarations. 

## New cascade: 
`-- Global classes, SCSS variables, breakpoints (!important)`
`------ Component level styling (IDs and nesting)`
`------------ Vuetify's styling`

## Frameworks:
- Current: SCSS and Autoprefixer (PostCSS)
- Future: PostCSS Modules and other PostCSS plugins

## Resources: 
- Cascading in CSS: http://nicolasgallagher.com/css-cascade-specificity-inheritance/
- Vue scoped styling: https://vue-loader.vuejs.org/guide/scoped-css.html
- SCSS: https://sass-lang.com/guide
- PostCSS: https://postcss.org/