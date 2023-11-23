### Update view when the component is being reused
* Sometimes the components are reused meaning a instance of the component is not create. Hence, the view is not updated even when the route has been changed

* Solution(s)
1. https://stackoverflow.com/questions/43461882/update-vuejs-component-on-route-change#answer-55999879
2. Add beforeEach on the router itself

`router.beforeEach((to, from, next) => {`
  `next();`
`});`

3. Just add `:key` in the `router-view` component

`<router-view :key="$route.fullPath" />`

***

### Scroll to the top on route change
* Normally when a new page is opened without page-reload we won't see the top of the page instead the scroll position of the page is somewhere else

* Solution
1. Add `afterEach` on the router itself and use the `js code`

`router.afterEach(() => {`
  `document.getElementById("app").scrollIntoView();`
`});`

### ScrollBehaviour Function
1. https://router.vuejs.org/guide/advanced/scroll-behavior.html

### Private Page
* https://stackoverflow.com/questions/66481911/how-to-use-beforerouteenter-in-setup-hook

### Layout Component
* https://router.vuejs.org/guide/essentials/nested-routes.html

`NOTE: We can omit name attribute in the route object to use it as wrapper route/component like react js `

### Catch All Route
* https://jasonwatmore.com/vue-3-catch-all-redirect-default-route-with-vue-router
* https://www.youtube.com/watch?v=-N78TlOFj-k
* https://zelig880.com/how-to-setup-a-404-catch-all-route-in-vue-3
* https://compiletab.com/catch-all-404-routes-vuejs/

### Redirect to 404 / NotFound page but preserve the URL along with query and hash
* https://router.vuejs.org/guide/essentials/dynamic-matching
* https://stackoverflow.com/questions/60524184/redirect-to-404-page-without-modifying-the-url-in-vue-js