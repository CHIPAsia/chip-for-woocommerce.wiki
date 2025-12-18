In some cases you want to allow payment for specific card only or want to give instant cashback when the payer are using specific card. To achieve that, you are required to separate the process of Authorization and Capture by setting `skip_capture` parameter during a create purchase API.

Assuming you are using CHIP Card for collecting card payment, the id will become `chip_woocommerce_gateway_3`. Hence, we will add filter with that id as follows:

```php
add_filter('chip_chip_woocommerce_gateway_3_purchase_params', 'add_skip_capture_chip', 10, 2);

function add_skip_capture_chip($params, $chip) {
  if ($params['platform'] == 'woocommerce_subscriptions') {
    return $params;
  }
  $params['skip_capture'] = true;
  return $params;
}
```

# Scenario 1: Give instant discount when payer is using a specific card
```php
add_action('chip_chip_woocommerce_gateway_3_before_handle_callback_order', 'add_capture_chip', 10, 3);

function add_capture_chip($order, $payment, $chip) {
  if ($payment['status'] != 'hold') {
    return $order;
  }
	
  $masked_pan = $payment['transaction_data']['extra']['masked_pan'];
  $card_pan = substr($masked_pan, 0, 6);

  $accepted_bin = ['444433'];
  if (in_array($card_pan, $accepted_bin)) {
    // Instant 10% discount
    $discount_amount = round($payment['purchase']['total'] * 10 / 100);
    
    $item_fee = new WC_Order_Item_Fee();

      $item_fee->set_name( 'Bank Promo Discount' );
      $item_fee->set_amount( -$discount_amount / 100 );
      $item_fee->set_total( -$discount_amount / 100);
      $order->add_item( $item_fee );
    
    $order->add_order_note( 'The payment has been captured by code snippet and bank promo discount has been applied' );
    
    $order->calculate_totals();
    $order->save();

    $chip->api()->capture_payment( $payment['id'], ['amount' => $payment['purchase']['total'] - $discount_amount] );
  } else {
    $chip->api()->capture_payment( $payment['id'] );
    $order->add_order_note( 'The payment has been captured by code snippet' );
  }
}
```

## Explanation:

1. After authorization, the system will be able to identify the card by checking against *masked_pan*.
2. The first 6 digits are available to identify if the card is entitled for promotion.
3. If the card is entitled for promotion, partially capture the amount.
4. If the card is not entitled for promotion, capture the full amount.

## Screenshot

<img width="1213" alt="Screenshot 2023-12-20 at 11 59 23 AM" src="https://github.com/CHIPAsia/chip-for-woocommerce/assets/19372567/03e04a56-2137-49e0-82a3-19ecdeef119c">

# Scenario 2: Block payment when the customer is using an unsupported card

```php
add_action('chip_chip_woocommerce_gateway_3_before_handle_callback_order', 'add_capture_chip', 10, 3);

function add_capture_chip($order, $payment, $chip) {
  if ($payment['status'] != 'hold') {
    return $order;
  }
  
  $masked_pan = $payment['transaction_data']['extra']['masked_pan'];
  $card_pan = substr($masked_pan, 0, 6);
  
  $accepted_bin = ['444433'];
  if (in_array($card_pan, $accepted_bin)) {
    $chip->api()->capture_payment( $payment['id'] );
    $order->add_order_note( 'The payment has been captured by code snippet' );
  } else {
    $chip->api()->release_payment( $payment['id'] );
  }
}
```
## Explanation:

1. After authorization, the system will be able to identify the card by checking against *masked_pan*.
2. The first 6 digits are available to identify if the card is supported.
3. If the card is supported, capture the amount.
4. If the card is not supported, release back the amount.

# Things to note

Since this (Authorize and Capture) technique is not compatible with tokenized cards, it is advisable to deactivate tokenization support. This can be achieved by ticking the **Disable card recurring** support option in CHIP for WooCommerce.

# Snippet Example

<img width="1417" alt="Screenshot 2023-12-20 at 12 28 36 PM" src="https://github.com/CHIPAsia/chip-for-woocommerce/assets/19372567/3d040f80-9909-45b1-80bc-da2cc3b80880">

