Add the following code snippet to add Atome Price Divider on your WooCommerce site.

```php

class CustomAPriceDivider
{
    public function handle()
    {
        $country = 'my';
        $language = 'en';
        $applyOn = 'all'; // product, list, none
        $environment = 'production'; // production, staging
        $options = ['is_atome_enabled' => 'yes', 'country' => $country, 'language' => $language, 'api_environment' => $environment, 'price_divider' => 'yes', 'price_divider_applied_on' => $applyOn, 'sku_permission' => 'yes', 'max_spend' => '', 'min_spend' => '', 'cancel_timeout' => '720', 'debug_mode' => 'no', 'version' => '6.7.0', 'platform' => 'WOOCOMMERCE', 'enable_send_errors' => 'no', 'error_report_url' => get_site_url() . '/?wc-api=atome_error_report'];
        echo '<script type="text/javascript">window.atomePaymentPluginPriceDividerOptions = ' . \json_encode($options) . ';</script>';
        $staticFileDomain = 'https://atome-paylater-fe.s3-accelerate.amazonaws.com/merchant-plugins/production/static'; // https://d3adhqenoxpdg2.cloudfront.net/merchant-plugins/staging/static
        echo '<script id="atome-price-divider-js" src="' . $staticFileDomain . '/price_divider/main.js" defer></script>';
    }
}

add_action('wp_head', [new CustomAPriceDivider(), 'handle']);
```
# Code Snippet
You can use any available code snippet plugin. The one that we have tested is: [Code Snippets](https://wordpress.org/plugins/code-snippets/)

# Example
Code Snippet configuration:

<img width="1286" alt="Screenshot 2024-01-02 at 12 13 52 PM" src="https://github.com/CHIPAsia/chip-for-woocommerce/assets/19372567/1ccef8aa-0ad8-4912-b8ca-67f2811f69fe">

Product page:

<img width="1461" alt="Screenshot 2024-01-02 at 12 18 15 PM" src="https://github.com/CHIPAsia/chip-for-woocommerce/assets/19372567/b4672700-6db6-4e46-a081-1bbc00038a48">
