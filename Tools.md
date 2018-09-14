1. [Меню](#register_menu)
2. [Стандартный цикл](#standart_loop)
3. [new WP_Query](#new_wp_query_loop)
4. [get_posts](#get_posts)
5. [get_terms](#get_terms)
6. [comments](#comments)
7. [pagination](#pagination)
8. [pagination_for_custop_post](#pagination_for_custop_post)
9. [filter](#filter)
10. [post_and_term_list](#post_and_term_list)
10. [recommend_plugins](#recommend_plugins)
11. [get_taxonomy_hierarchy](#get_taxonomy_hierarchy)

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

* Отдельные пункты меню оформляются с помощью навешивания пользовательских класов при создании пункта меню 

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


## comments
````
## Remove comments from admin
function remove_menus(){
  remove_menu_page( 'edit-comments.php' );
}
add_action( 'admin_menu', 'remove_menus' );

or show in template

<?php 
  // If comments are open or we have at least one comment, load up the comment template.
  if ( comments_open() || get_comments_number() ) :
    comments_template();
  endif; 
?>
````


## pagination
````
* on template
<?php the_posts_pagination( array('prev_text' => __(''), 'next_text' => __(''))  ); ?>

* on function.php
## Remove H2 in template standart pagination
add_filter('navigation_markup_template', 'my_navigation_template', 10, 2 );
function my_navigation_template( $template, $class ){
  return '
  <nav class="navigation %1$s" role="navigation">
    <div class="nav-links">%3$s</div>
  </nav>    
  ';
}
````


## pagination_for_custop_post
````
<?php 
  global $wp_query;
  $tmp__wp_query = $wp_query;
  // get page number
  $paged = (get_query_var('paged')) ? get_query_var('paged') : 1;
  if (is_front_page()){
    $paged = (get_query_var('page')) ? get_query_var('page') : 1;
  }
?>

<?php
  $args = array( 
    'post_type'      => 'post_type',
    'paged'          => $paged,
    'posts_per_page' => 4,
  );
  /* if need filter
  $args_filter = get_filter_data();
  $args = array_merge($args, $args_filter);
  */
  $wp_query = new WP_Query($args);

  while ( $wp_query->have_posts() ) : $wp_query->the_post(); 
?>
// content
<?php 
  endwhile;
?>

<?php the_posts_pagination( array('prev_text' => __(''), 'next_text' => __(''))  ); ?>

<?php
  wp_reset_postdata();
  $wp_query = $tmp__wp_query;
?>
````


## filter
````
<form action="<?php echo preg_replace('/page\/.*\//' , '', $_SERVER['REQUEST_URI']); ?>" >
</form>

<?php
function get_filter_data(){
  $data = array();

  if ( $_GET ) {
    // code
  };

  return $data;
}
?>
````


## post_and_term_list
````
<?php
  // setting term
  $args  = array( 'taxonomy' => 'term_name', 'hide_empty' => true );
  $terms = get_terms( $args );
  // get post from term
  foreach( $terms as $term ) :
    $args = array( 'post_type' => 'post_type', 'term_name' => $term->slug, 'posts_per_page' => -1 );
    $query_posts = new WP_Query( $args ); 
?>
    <?php echo $term->name; ?>
    <?php while ( $query_posts->have_posts() ) : $query_posts->the_post(); ?>
        <?php the_title() ?>
    <?php endwhile; ?>
<?php 
    wp_reset_postdata();
    endforeach; 
?>
````

## get_taxonomy_hierarchy
````
<?php
// делает доп. запросы в базу
// передавать slug таксономии, например: 'item_type'
function get_taxonomy_hierarchy( $taxonomy, $parent=0) {
    // only 1 taxonomy
    $taxonomy=is_array( $taxonomy) ? array_shift( $taxonomy): $taxonomy;
    // get all direct decendants of the $parent
    $terms=get_terms( $taxonomy, array( 'parent'=> $parent, 'hide_empty'=> 0));
    // prepare a new array.  these are the children of $parent
    // we'll ultimately copy all the $terms into this new array, but only after they
    // find their own children
    $children=array();
    // go through all the direct decendants of $parent, and gather their children
    foreach ( $terms as $term) {
        // recurse to get the direct decendants of "this" term
        $term->children=get_taxonomy_hierarchy( $taxonomy, $term->term_id);
        // add the term to our new array
        $children[ $term->term_id]=$term;
    }
    // send the results back to the caller
    return $children;
}
?>
````


## get_taxonomy_hierarchy2
````
<?php
// работает с существующим деревом категорий без доп.запросов в базу
// передавать массив категорий
function makeTree($categories, $parent_id = 0) {
    // Дерево категорий
   $results=array();
   if ($categories) {
     foreach ($categories as $key => $category) {
       if ($category->parent==$parent_id) {
         if ($category->term_id!=$parent_id) {
           $subcategories = makeTree($categories, $category->term_id);
           if(!empty($subcategories)) {
               $category->subcategories = $subcategories;
           }
         }
         $results[]=$category;
         unset($category);
       }
     }
   }
   return $results;
}

$user->tree = makeTree($terms);
?>
````

## recommend_plugins
* Autoptimize
* Force Regenerate Thumbnails
* RusToLat
* Elementor
* Duplicate Post
* All in One Seo Pack 