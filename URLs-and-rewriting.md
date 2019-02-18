### Change permalink slug for brand archives 

Each brand has its own archive, viewable at "domain.com/brand/brand-slug/".
The brand section of the above URL structure can be adjusted in "WooCommerce > Settings > Brands" changing the "Slug" option.

### How do I display product brands in my product page URLs? (>= 1.7.2)

To display a product’s brand in the product’s URL, visit "Settings > Permalinks" and add %pwb-brand%, as desired, to your Product Permalink setting. Note: %pwb-brand% requires shop as a base: /shop/%pwb-brand%

### Related filters
`pwb_taxonomy_rewrite` and `pwb_taxonomy_with_front` filters can be helpfull for you too. More info here: [Filter and action hooks](https://github.com/titodevera/perfect-woocommerce-brands/wiki/Filter-and-action-hooks)