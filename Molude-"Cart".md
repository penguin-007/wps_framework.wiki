Cart module.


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
  // fn__wps__clear_cart
  // fn__wps__update_cart
  // fn__wps__add_to_cart (data-post_id)
  // fn__wps__remove_from_cart (data-item_id)
  // fn__wps__cart_min_count
  // #front merhods
  // .fn__wps__cart_item_wrap
  // .fn__wps__cart_item_count
  // .fn__wps__cart_item_price
  // .fn__wps__cart_item_sum_price
  // #fn__wps__cart_fullprice
```