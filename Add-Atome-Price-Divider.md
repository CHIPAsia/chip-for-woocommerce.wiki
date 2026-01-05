Display the Atome "3 payments" price divider on your WooCommerce product pages to increase customer conversions.

## Basic Setup

Add the following code snippet to enable the Atome Price Divider on your WooCommerce site:

```php
class CustomAPriceDivider
{
    public function handle()
    {
        $country = 'my';
        $language = 'en';
        $applyOn = 'all'; // Options: product, list, all
        $environment = 'production'; // Options: production, staging

        $options = [
            'is_atome_enabled' => 'yes',
            'country' => $country,
            'language' => $language,
            'api_environment' => $environment,
            'price_divider' => 'yes',
            'price_divider_applied_on' => $applyOn,
            'sku_permission' => 'yes',
            'max_spend' => '',
            'min_spend' => '',
            'cancel_timeout' => '720',
            'debug_mode' => 'no',
            'version' => '6.7.0',
            'platform' => 'WOOCOMMERCE',
            'enable_send_errors' => 'no',
            'error_report_url' => get_site_url() . '/?wc-api=atome_error_report'
        ];

        echo '<script type="text/javascript">window.atomePaymentPluginPriceDividerOptions = ' . \json_encode($options) . ';</script>';

        $staticFileDomain = 'https://atome-paylater-fe.s3-accelerate.amazonaws.com/merchant-plugins/production/static';
        echo '<script id="atome-price-divider-js" src="' . $staticFileDomain . '/price_divider/main.js" defer></script>';
    }
}

add_action('wp_head', [new CustomAPriceDivider(), 'handle']);
```

## Configuration Options

| Option | Values | Description |
|--------|--------|-------------|
| `$applyOn` | `product`, `list`, `all` | Where to display the price divider |
| `$environment` | `production`, `staging` | API environment |
| `debug_mode` | `yes`, `no` | Enable debug logs in browser console |

## How to Add the Code

You can use any code snippet plugin. We recommend [Code Snippets](https://wordpress.org/plugins/code-snippets/), which we have tested and confirmed works correctly.

### Code Snippet Configuration

<img width="1286" alt="Screenshot 2024-01-02 at 12 13 52 PM" src="https://github.com/CHIPAsia/chip-for-woocommerce/assets/19372567/1ccef8aa-0ad8-4912-b8ca-67f2811f69fe">

### Result on Product Page

<img width="1461" alt="Screenshot 2024-01-02 at 12 18 15 PM" src="https://github.com/CHIPAsia/chip-for-woocommerce/assets/19372567/b4672700-6db6-4e46-a081-1bbc00038a48">

---

## Theme Compatibility Issues

Some WordPress themes may not display the price divider correctly due to custom HTML structures or CSS styling. If the price divider is not appearing on your site, you may need to configure custom selectors for your theme.

### Troubleshooting Steps

1. Set `debug_mode` to `yes` to see logs in your browser's developer console
2. Inspect your product page HTML to identify the correct CSS selectors
3. Use the advanced configuration below to add custom section definitions

### Advanced Configuration for Custom Themes

The following example shows how to configure the price divider for themes that require custom selectors (e.g., Minimog theme):

```php
class CustomAPriceDivider
{
    public function handle()
    {
        $country = 'my';
        $language = 'en';
        $applyOn = 'all'; // Options: product, list, all
        $environment = 'production'; // Options: production, staging
        
        $options = [
            'is_atome_enabled' => 'yes',
            'country' => $country,
            'language' => $language,
            'api_environment' => $environment,
            'price_divider' => 'yes',
            'price_divider_applied_on' => $applyOn,
            'sku_permission' => 'yes',
            'max_spend' => '',
            'min_spend' => '',
            'cancel_timeout' => '720',
            'debug_mode' => 'yes', // Enable debug to see logs
            'version' => '6.7.0',
            'platform' => 'WOOCOMMERCE',
            'enable_send_errors' => 'no',
            'error_report_url' => get_site_url() . '/?wc-api=atome_error_report'
        ];
        
        echo '<script type="text/javascript">window.atomePaymentPluginPriceDividerOptions = ' . \json_encode($options) . ';</script>';
        
        // Custom section configuration for themes with non-standard HTML structure
        ?>
        <script type="text/javascript">
        (function() {
            'use strict';
            
            // Wait for atome to be available, then add custom sections
            function configureAtomeSections() {
                if (typeof window.atome === 'undefined') {
                    return;
                }
                
                // Get current sections and add theme-specific ones
                var currentSections = window.atome.getData('sections') || [];
                
                // Add custom theme sections (example: Minimog theme)
                var customSections = [
                    // Product detail page
                    {
                        type: 'DETAIL',
                        container: '.single-product .product-info, .single-product .summary, .woocommerce-product-details__short-description + .price, .entry-summary',
                        extract_price_from: '.price, .woocommerce-Price-amount',
                        insertion: {
                            place: 'AFTER',
                            position: 'RELATIVE'
                        }
                    },
                    // Product list/grid page
                    {
                        type: 'LIST',
                        container: '.minimog-grid .grid-item.product, .minimog-grid .product-wrapper, .minimog-product .grid-item, .products .product, .product-grid .product',
                        extract_price_from: '.price, .product-info .price, .woocommerce-Price-amount',
                        insertion: {
                            place: 'AFTER',
                            position: 'RELATIVE'
                        }
                    }
                ];
                
                // Merge with existing sections
                window.atome.setData('sections', [...customSections, ...currentSections]);
                
                // Re-run the pipeline
                if (window.atome.pips) {
                    window.atome.pips();
                }
            }
            
            // Try to configure after script loads
            var checkInterval = setInterval(function() {
                if (window.atome && window.atome.getData) {
                    clearInterval(checkInterval);
                    setTimeout(configureAtomeSections, 100);
                }
            }, 100);
            
            // Safety timeout
            setTimeout(function() {
                clearInterval(checkInterval);
            }, 10000);
        })();
        </script>
        
        <script type="text/javascript">
        // Fallback: Inject price dividers directly for themes that don't work with default configuration
        (function() {
            'use strict';
            
            function injectAtomePriceDividers() {
                // Wait for atome to be ready
                if (typeof window.atome === 'undefined' || !window.atome.getData) {
                    return;
                }
                
                var options = window.atomePaymentPluginPriceDividerOptions;
                if (!options || options.price_divider !== 'yes') {
                    return;
                }
                
                // Find all price elements (adjust selectors for your theme)
                var priceContainers = document.querySelectorAll(
                    '.minimog-grid .product-info, ' +
                    '.minimog-product .product-info, ' +
                    '.grid-item.product .product-info, ' +
                    '.product-wrapper .product-info'
                );
                
                priceContainers.forEach(function(container) {
                    // Skip if already has price divider
                    if (container.querySelector('.atome-price-divider, .atome-widget')) {
                        return;
                    }
                    
                    var priceEl = container.querySelector('.price');
                    if (!priceEl) return;
                    
                    // Extract price value
                    var priceText = priceEl.textContent;
                    var priceMatch = priceText.match(/[\d,.]+/g);
                    if (!priceMatch || priceMatch.length === 0) return;
                    
                    // Get the current/sale price
                    var prices = priceMatch.map(function(p) {
                        return parseFloat(p.replace(/,/g, ''));
                    }).filter(function(p) { return !isNaN(p) && p > 0; });
                    
                    if (prices.length === 0) return;
                    
                    // Use the lowest price (sale price)
                    var currentPrice = Math.min.apply(null, prices);
                    var dividedPrice = (currentPrice / 3).toFixed(2);
                    
                    // Get currency symbol
                    var currencyMatch = priceText.match(/[A-Z]{2,3}|\$|€|£|¥/);
                    var currency = currencyMatch ? currencyMatch[0] : 'RM';
                    
                    // Create price divider element
                    var divider = document.createElement('div');
                    divider.className = 'atome-price-divider atome-widget atome-custom-injected';
                    divider.style.cssText = 'font-size: 12px; color: #666; margin-top: 5px; display: flex; align-items: center; flex-wrap: wrap; gap: 4px;';
                    divider.innerHTML = 
                        '<span>or 3 payments of </span>' +
                        '<span style="font-weight: bold; color: #000;">' + currency + ' ' + dividedPrice + '</span>' +
                        '<span> with </span>' +
                        '<span class="atome-intro-popup" style="cursor: pointer;">' +
                            '<svg xmlns="http://www.w3.org/2000/svg" width="45" height="14" viewBox="0 0 78 18">' +
                                '<rect fill="#F0FF5F" width="18" height="17" rx="3"/>' +
                                '<text x="9" y="13" text-anchor="middle" font-size="11" font-weight="bold" fill="#000">A</text>' +
                                '<text x="48" y="13" font-size="13" font-weight="bold" fill="#000">atome</text>' +
                            '</svg>' +
                        '</span>';
                    
                    // Insert after price
                    priceEl.parentNode.insertBefore(divider, priceEl.nextSibling);
                });
            }
            
            // Run after DOM is ready and atome loads
            function init() {
                injectAtomePriceDividers();
                
                // Observe for dynamically loaded content
                if (typeof MutationObserver !== 'undefined') {
                    var observer = new MutationObserver(function() {
                        injectAtomePriceDividers();
                    });
                    observer.observe(document.body, { childList: true, subtree: true });
                }
            }
            
            // Wait for atome and DOM
            if (document.readyState === 'loading') {
                document.addEventListener('DOMContentLoaded', function() {
                    setTimeout(init, 500);
                });
            } else {
                setTimeout(init, 500);
            }
            
            // Also run on delays for lazy-loaded content
            setTimeout(init, 1000);
            setTimeout(init, 2000);
            setTimeout(init, 3000);
        })();
        </script>
        <?php
        
        $staticFileDomain = ($environment === 'staging') 
            ? 'https://d3adhqenoxpdg2.cloudfront.net/merchant-plugins/staging/static'
            : 'https://atome-paylater-fe.s3-accelerate.amazonaws.com/merchant-plugins/production/static';
        
        echo '<script id="atome-price-divider-js" src="' . $staticFileDomain . '/price_divider/main.js" defer></script>';
    }
}

add_action('wp_head', [new CustomAPriceDivider(), 'handle']);
```

### Customizing for Your Theme

To adapt the code for your specific theme:

1. **Identify container selectors**: Use your browser's developer tools to find the CSS selectors for product containers on your theme
2. **Update the `container` values**: Replace the Minimog-specific selectors with ones that match your theme
3. **Update the `extract_price_from` values**: Ensure these selectors point to the price elements in your theme

### Common Theme Selector Examples

| Theme | Detail Container | List Container |
|-------|------------------|----------------|
| Storefront | `.single-product .summary` | `.products .product` |
| Astra | `.single-product .entry-summary` | `.ast-shop-summary-wrap` |
| Minimog | `.single-product .product-info` | `.minimog-grid .product-wrapper` |
| Flatsome | `.product-info` | `.product-small` |

---

## Need Help?

If you continue to experience issues with the price divider on your theme, please [open an issue](https://github.com/CHIPAsia/chip-for-woocommerce/issues) with the following information:

1. Theme name and version
2. Screenshot of the product page
3. Browser console logs (with `debug_mode` set to `yes`)
