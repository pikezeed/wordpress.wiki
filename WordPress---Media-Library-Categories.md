# How to manage category images in wordpress

***
## download plug-in of Author **DeBAAT**
1. download to https://wordpress.org/support/view/plugin-reviews/wp-media-category-management 
2. you will see to show , follow in link https://wordpress.org/plugins/wp-media-library-categories/screenshots/

## Solution 1
1. go to along Menu posts->add new
2. you will tinybox for write content
3. example your image is test-cat category , you should be enter [gallery category="test-cat"]
4. example [figue enter code](http://image.ohozaa.com/view2/ycKP2CDTFeEme9x4)

## Solution 2
1. create functions.php in theme
2. add code |||| **add_filter( 'wpmediacategory_taxonomy', **
                          **function(){ return 'category_media'; } **
                       **); //requires PHP 5.3 or newer** ||||
3. add code |||| **function get_images_from_media_library() {**
    **$args = array(**
        **'post_type' => 'attachment',**
        **'post_mime_type' =>'image',**
        **'post_parent' => null,**
        **'posts_per_page' => 5,**
        **'tax_query' => array(**
            **array('taxonomy' => 'category_media',**
                  **'field' => 'slug',**
                  **'terms' => array('test-cat')**
                **),**

        **),**
        **'post_status' => 'inherit'**
       

    **);**
    **$query_images = new WP_Query( $args );**
    **print_r($query_images->posts);**
**//     print_r($query_images->);**
    **$images = array();**
    
    **foreach ( $query_images->posts as $image) {**
        **$images[]= $image->guid;**
    **}**
    **return $images;**
**}** ||||

4.and then
`function display_images_from_media_library() {`

	`$imgs = get_images_from_media_library();`
	`$html = '<div id="media-gallery">';`
	
	`foreach($imgs as $img) {`
	
		`$html .= '<img src="' . $img . '" alt="" />';`
	
	`}`
	
	`$html .= '</div>';`
	
	`return $html;`
`}`

5. enter to index.php `<?php echo display_images_from_media_library();?>`