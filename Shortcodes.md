
**Fetches #x number of latest posts provided in the _posts_per_page_ attribute, checks for the view_count of #x posts fetched and shows unique users-avatar**

> `[yka_latest_avatars posts_per_page='number of posts' trail_text='your-text' limit='number of users to be shown']` 

***

**Shows total number of users and total number of published posts by the users**

> `[yka_posts_users_stat cache_hour='4']`

**Redirects to author page, works only for logged in users**

> `[yka_redirect_to_author_profile]`

**Visible  to logged out users only**

>`[yka_login_link text='button-text' redirect='/me/' modal='#submit-modal' class='login-modal-link' view='submit']`

**Bootstrap row**
> `[yka_bootstrap_row] **your-content** [/yka_bootstrap_row]`

**Bootstrap column _width_ can be _xs/sm/md/lg_ and * can be any _number_ b/w _1-12_**

>`[yka_bootstrap_column class='col-width-*'] **your-content** [/yka_bootstrap_column]`

**Bootstrap row and bootstrap column**
> `[yka_bootstrap_row][yka_bootstrap_column class='col-sm-numbers b/w 1-12'] **your-content** [/yka_bootstrap_column][/yka_bootstrap_row]`