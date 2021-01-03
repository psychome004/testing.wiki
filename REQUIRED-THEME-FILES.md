|File / Template|     Purpose        |
|---------------|--------------------|
|`style.css`|	The main stylesheet. This must be included with your theme, and it must contain the information header for your theme. index.php|
|`index.php`|	The main template. If your theme provides its own templates, index.php must be present.|
|comments.php|	The comments template.|
home.php|	The home page template, which is the front page by default. If you use a static front page this is the template for the page with the latest posts.|
|`single.php` |	The single post template. Used when a single post is queried. For this and all other query templates, index.php is used if the query template is not present.|
|page.php|	The single page template. Used when a single page is queried. For this and all other query templates, index.php is used if the query template is not present.|
|category.php|	The category template. Used when a category is queried.|
|tag.php|	The tag template. Used when a tag is queried.|
|taxonomy.php|	The term template. Used when a term in a custom taxonomy is queried.|
|author.php|	The author template. Used when an author is queried.|
|`archive.php`|	The archive template. Used when a category, author or date is queried. Note that this template will be overridden by category.php, author.php, and date.php for their respective query types.|
|`search.php`|	The search results template. Used when a search is performed.|
|attachment.php|	Attachment template. Used when viewing a single attachment such as a Media Library file.|
|`404.php`|	The 404 Not Found template. Used when WordPress cannot find a post or page that matches the query.|