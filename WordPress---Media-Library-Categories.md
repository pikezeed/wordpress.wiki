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
2. add code follow in page https://wordpress.org/plugins/wp-media-library-categories/faq/
3. add code follow in 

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