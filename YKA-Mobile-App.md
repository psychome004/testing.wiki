#### yka-settings-window

* **yka_settings-object** cannot be accessed from the **global-window-object** as this is not a wp-theme
* **yka_settings-object** should be fetched from the server
* Navbar, social-login etc. is available on this settings object

#### Single Post Components
* More from author section shows an empty gray section if the current author does not have any posts (also if the sidebar does not have any content)

### List of Components to be created

#### AppBar
* Properties
. Leading Slot [Show back button(if the slot is empty) to go back 1 step ]
. Trailing Slot
. Background Color
. Text Color
. AppBar title (Title must be automatically truncated based on the width of the window)
. Refer (https://mui.com/material-ui/react-app-bar/)
.

#### Button / anchor / router-link
* style:  Default, Rounded, Outlined
* ripple: bool
* Button / anchor / router-link
* class

#### Ripple Effect
* https://codepen.io/vituja1/pen/oNWzNwq
* https://github.com/jamessessford/tailwindcss-ripple/blob/main/index.js


*Refer (https://mui.com/material-ui/react-button/) 
* Can have class or props for changing the default heigh [small,medium,large]
* hover animation
* ripple animation
* events [Button should emit all the available events]
* Remove v-attrs

#### IconButton
* Refer (https://mui.com/material-ui/react-button/#icon-button)
* Must have all the *Button* component props
* Must have option to pass any-types of image(svg,png,jpg)

#### Social Share Custom Component
* https://dev.to/tilakjain123/popup-share-modal-with-social-icons-using-html-css-and-javascript-468f

#### Bottom Sheets
* https://vuetifyjs.com/en/components/navigation-drawers/#bottom-drawer
* https://codepen.io/BaronRector/pen/QWbyXpX
* https://www.cssscript.com/tag/bottom-sheet/
* https://github.com/ivteplo/bottom-sheet




#### Footer
* Must be easily customizable

#### Create Single Component for:
* Button
* Link
* Router Link
* Modal (if needed)

#### Tailwind components
* https://tailwindui.com/components/preview

#### Vuetify Components
* https://vuetifyjs.com/en/components/buttons/

#### Material Components Web Catalog
* https://material-components.github.io/material-components-web-catalog/#/

#### Check for empty slots in vue
* https://mokkapps.de/vue-tips/check-if-slot-is-empty
[Note: In the example footer is a slot (footer is a function. We need to invoke it and check if the output array has object. Comment is included as a component)]


#### Storybook
* https://github.com/codypearce/material-bread

#### Invoke child component method from parent component using **ref**
* https://www.programmingbasic.com/call-vue-component-method-from-outside-the-component

#### Loading images efficiently
* https://css-tricks.com/lazy-loading-images-with-vue-js-directives-and-intersection-observer/
* https://medium.com/@magyarn/simple-photo-app-with-vue-js-axios-and-flickr-api-part-2-171d108c4678

