**PHP Snippet: Display Out of Stock Products via a Shortcode – WooCommerce**

After you add the PHP below to your website, you can use the shortcode “out_of_stock_products” (see image) on any page you like.

Please note – all your products must be set to “Manage Stock”.

Referrence: [businessbloomer.com](https://businessbloomer.com/woocommerce-display-stock-products-shortcode)

**RAW text below: **

/**
 * @snippet       Display All Products Out of Stock via a Shortcode - WooCommerce
 * @how-to        Watch tutorial @ https://businessbloomer.com/?p=19055
 * @sourcecode    https://businessbloomer.com/?p=73451
 * @author        Rodolfo Melogli
 * @compatible    Woo 3.2.6
 */
  
`add_shortcode( 'out_of_stock_products', 'bbloomer_out_of_stock_products_shortcode' );`
  
`function bbloomer_out_of_stock_products_shortcode() {`
`global $product, $woocommerce, $woocommerce_loop;`
`$columns = 4;`
 
`$args = array(`
    `'post_type'             => 'product',`
    `'post_status'           => 'publish',`
    `'meta_query'            => array(`
        `array(`
            `'key'           => '_stock',`
            `'value'         => 1,`
            `'compare'       => '<'`
        `)`
    `)`
`);`
`$loop = new WP_Query($args);`
  
`ob_start();`
  
`woocommerce_product_loop_start();`
  
`while ( $loop->have_posts() ) : $loop->the_post();`
`wc_get_template_part( 'content', 'product' );`
`endwhile; `
  
`woocommerce_product_loop_end();`
  
`woocommerce_reset_loop();`
`wp_reset_postdata();`
  
`return '<div class="woocommerce columns-' . $columns . '">' . ob_get_clean() . '</div>';`
`}`