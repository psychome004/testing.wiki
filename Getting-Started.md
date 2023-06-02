#### Setting up some custom tables

* If not logged in, login with your user id
* hit the following url `<wordpress_url>/wp-admin/admin-ajax.php?action=yka_db_init`
* this will setup all required custom tables in the db.

#### Update Contributor Capabilities

* If not logged in, login with your user id
* hit the following url `<wordpress_url>/wp-admin/admin-ajax.php?action=yka_add_caps`
* this will update capabilities for Contributor level Users.

#### Update Author Capabilities

* If not logged in, login with your user id
* hit the following url `<wordpress_url>/wp-admin/admin-ajax.php?action=yka_add_caps_author`
* this will update capabilities for Author level Users.

#### Social Login

* If not logged in, login with your user id
* hit the following url `<wordpress_url>/wp-admin/customize.php`
* open the social login section and add the `API_KEY`
* click the publish button 

#### Required Pages
`List of blank pages to be created in the backend`

| Page Title | Slug |
| --- | --- |
| Search | search |
| Newsfeed | newsfeed |
| Edit | edit |
| Hindi | hindi(not blank)   |
| Start Writing | me |
| Request new feature | request-new-feature(not blank) | 
| Request Profile Deletion | request-profile-deletion(not blank) |

#### Front Page

* Create a page (Homepage)
* to set this page as the `front-page` go to Settings -> Reading -> Your homepage displays -> Homepage
* save changes

#### Permalink structure

* hit the following url `<wordpress_url>/wp-admin/options-permalink.php`
* change permalink structure to "Month and name"
* save changes 

#### Custom structures for category and tag URLs

* hit the following url `<wordpress_url>/wp-admin/options-permalink.php`
* set the value of `Tag base` to `topic`
* set the value of `Category base to `category`
* save changes


#### Multisite

*  Steps to be followed to setup each subdomain

* [Custom Tables](https://github.com/psychome004/testing/wiki/Getting-Started#setting-up-some-custom-tables)

* [Contributor Capabilities](https://github.com/psychome004/testing/wiki/Getting-Started#update-contributor-capabilities)

* [Author Capabilities](https://github.com/psychome004/testing/wiki/Getting-Started#update-author-capabilities)

* [Social Login](https://github.com/psychome004/testing/wiki/Getting-Started#social-login)

* [Required Pages](https://github.com/psychome004/testing/wiki/Getting-Started#required-pages)

* [Permalink Structure](https://github.com/psychome004/testing/wiki/Getting-Started#permalink-structure)

* [Category, Tag URLs](https://github.com/psychome004/testing/wiki/Getting-Started#custom-structures-for-your-category-and-tag-urls)
