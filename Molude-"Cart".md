Cart module.


```
<?php 
  $count = WPS_Cart::getCountCart();
  if ( $count <= 0 ) : 
?>

// if empty

<?php else:
  $products = WPS_Cart::getCartProduct();
?>

  // start items
  <?php foreach ($products as $product ) : 
    $post_id  = $product["post_id"];
    $item_id  = $product["item_id"];
    $title    = $product["post_title"];
    $count    = $product["count"];
    // other
    $link     = get_permalink( $post_id );
    $image    = get_post_meta( $post_id, "item_prev", true);
    $price    = WPS_Cart::get_actualy_price( $post_id );
    $sum      = $price * $count;
  ?>

  // item

  <?php endforeach; ?>

<?php endif; ?>

```





```
<?php 
## основные методы работы с корзиной

// WPS_Cart::getCountCart();   - количество товаров
// WPS_Cart::getCartProduct(); - получить массив товаров
// WPS_Cart::get_actualy_price( $post_id ) - получить реальную цену товара
// WPS_Cart::get_total_price(); - получить сумму в корзине
?>
```


```
// #methods
  // -- methods
  // .fn__wps__clear_cart
  // .fn__wps__update_cart
  // .fn__wps__add_to_cart (data-post_id)
  // .fn__wps__remove_from_cart (data-item_id)
  // .fn__wps__cart_min_count
  // #fn__wps__cart_go_order
  // #fn__wps__cart_send_order
  // -- front methods
  // #fn__wps__cart
  // .fn__wps__cart_item_wrap
  // .fn__wps__cart_item_count
  // .fn__wps__cart_item_price
  // .fn__wps__cart_item_sum_price
  // #fn__wps__cart_fullprice
```