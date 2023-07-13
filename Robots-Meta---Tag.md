#### SEO
* https://www.semrush.com/blog/robots-meta/#what-is-the-x-robots-tag
* https://yoast.com/robots-meta-tags/

#### Yoast SEO
* https://gist.github.com/amboutwe/0c71e42aa164238007d7ea88f174a93f
* https://stackoverflow.com/questions/28043745/wordpress-remove-robots-meta-tag-noindex

#### WP
`add_filter( 'wp_robots', function( $robots ) {`

				`// wp_die();`
				`global $post;`
				`// $id = get_the_ID();`

				`// if ( 19 === $id ) {`
				`// 	$robots['noindex'] = true;`
				`// }`

				`// NO INDEX FOR UNREVIEWED`
				`if( is_single() && in_category('unreviewed', get_the_ID() ) ){`
					`echo '<meta name="robots" content="nasdasdoindex">';`
					`// wp_die();`
				`}`
				`// $robots['noindex'] = true;`

				`// echo "<pre>";`
				`// print_r("Hello Robots ".$id );`
				`// print_r( $post );`
				`// echo "</pre>";`

				`return $robots;`
			`} );`





