1. [Меню](#register_menu)
2. [Стандартный цикл](#standart_loop)
3. [new WP_Query](#new_wp_query_loop)
4. [get_posts](#get_posts)
5. [get_terms](#get_terms)

***

## register_menu
````
## Register menu
add_action('after_setup_theme', function() {
  register_nav_menus( array(
    'main_menu'   => 'Основное меню',
    'footer_menu' => 'Меню в подвале',
  ));
});

## Show menu
<?php 
  wp_nav_menu( array(
    'theme_location'  => 'main_menu',
    'container'       => 'nav',
    'container_class' => 'header__nav'
  ));
?>
````

## standart_loop
````
<?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>

<?php endwhile; else: ?>
  <p><?php _e('К сожалению, по вашему запросу ничего не найдено.'); ?></p>
<?php endif; ?>

или

<?php while ( have_posts() ) : the_post(); ?>

<?php endwhile; ?>
````


## new_wp_query_loop
````
<?php
  $args_loop = array( 
    'post_type'      => 'custom_post',
    'posts_per_page' => -1,
    'meta_query'     => array(
      array(
        'key'   => 'checkbox',
        'value' => 'on'
      )
    ),
  );
  $custom_loop = new WP_Query( $args_loop );
  while ( $custom_loop->have_posts() ) : $custom_loop->the_post(); 
?>

<?php 
  endwhile;
  wp_reset_postdata();
?> 
````


## get_posts
````
<?php
  $args = array(
    'post_type'  => 'name',
    'order'      => 'ASC',
    'meta_key'   => 'checkbox',
    'meta_value' => 'on',
    'posts_per_page' => -1
  );
  $name = get_posts( $args );
  foreach( $name as $post ){ setup_postdata($post);
?>
  
<?php
}
  wp_reset_postdata();
?>
````


## get_terms
````
<?php
  $args = array(
    'taxonomy'   => 'term_name',
    'hide_empty' => true,
  );
  $terms = get_terms( $args );

  $cur_cat_obj   = get_queried_object();
  $cur_term_id   = $cur_cat_obj->term_id;
?>
<ul>
  <?php foreach ($terms as $term) :
    $term_ID = $term->term_id;
    $name    = get_term_meta( $term_ID, "menu_name", true );
  ?>
  <li class="<?php if ( $cur_term_id == $term_ID ) echo 'active' ?>">
    <a href="<?php echo get_term_link( $term_ID ); ?>">
      <?php echo $name; ?>
    </a>
  </li>
  <?php endforeach; ?>
</ul>
````