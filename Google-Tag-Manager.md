## ND Main Account

### User Story
> Ex

### Containers

* Nicki's Diapers
> * Client container. Documentation is for this container.
* Server Side Container
> * The Server containers initial setup is handled by Elevar.

## Importing & Exporting Containers

### Export a container
1. In the top navigation, click Admin.
2. In the Container section, click Export Container.
3. Click Choose a version or workspace.
4. Select the desired container or workspace version.
5. Click Download.

### Import a container
1. In the top navigation, click Admin.
2. In the Container section, click Import Container.
3. Click Choose container file and select the file that you would like to import.
4. Select if you would like to add the imported file to a new or existing workspace.
> To add the file to a new workspace:
* Under Choose workspace, click New.
* Enter a title and description for your workspace.
* Click Save.
> To add the file to an existing workspace:
* Under Choose workspace, click Existing.
* Select the desired workspace.
5. Select Overwrite or Merge.
* Overwrite will remove all your existing tags, triggers and variables, and will replace them with those in the imported container. A new container version will be created before the import.
* To Merge, select whether you want to overwrite or rename conflicting variables, triggers and tags.
* Overwrite conflicting tags, triggers, and variables: If a variable, tag, or trigger in the new container has the same name but the contents are different, overwrite the old one with the new one. (If the contents are the same, there is no conflict.)
* Rename conflicting tags, triggers, and variables: if a variable, tag, or trigger in the new container has the same name but the contents are different, rename the new one. (If the contents are the same, there is no conflict.)
6. Click Continue. The preview dialog shows how many tags, triggers and variables will be added, modified, or deleted. Click View Detailed Changes to see a list of all the items that will be affected.
7. Once you are satisfied with the changes that will be made, click Confirm.

#### Tags
##### Custom HTML Tags
>Fire once per event

|Tag Names |Firing Triggers |Exceptions |Other
|--|-|-|-
|Facebook - EnquireLabs|EnquireLabs - Response|-|-
|Facebook - Purchase|Event - purchase|-|-
|Facebook - Sitewide Pixel|All PagesExceptions:Exception Event - Purchase Thank You Page|-|-
|Facebook - Add to Cart|Event - add_to_cart|-|-
|Facebook - PageView|Event - user_data|-|-
|Facebook - Initiate Checkout|Event - begin_checkout|-|-
|Facebook - Search|Event - search_results|-|-
|Facebook - Email Signup|Update After Importing Event - subscribe|-|-
|Facebook - Product View|Event - view_item|-|-
|Facebook - Add Payment Info|Event - add_payment_info|-|-
|Wicked Reports|All Pages|-|-
|Klaviyo - Form Submission Listener|All Pages|-|-
|Hotjar Attributes - Login|Event - user_data|-|-
|Segmetrics|All Pages - Window Loaded|-|-
|Hotjar Attributes - Purchase|Event - purchase|-|-
|Hotjar Attributes - Email Signup|Form - Email Signup - Customer ID known|-|-

##### Google Ads Conversion Tracking Tags
>* Fire once per event
>* Restricted Data Processing is False (not enabled)
>* The currency code is USD

|Tag Names |Firing Triggers |Conversion ID |Conversion Label |Conversion Value |Enable Conversion Linking |Cookie Prefix |Other
|--|-|-|-|-|-|-|-|
|Google Ads Remarketing - Purchase|Event - purchase|-|-|-|-|-|-|
|Google Ads Remarketing - Pageview|All Pages - Window Loaded|-|-|-|-|-|-|
|Google Ads Remarketing - View Item List|Event - view_item_list|-|-|-|-|-|-|
|Google Ads Remarketing - Search Results|Event - search_results|-|-|-|-|-|-|
|Google Ads Remarketing - Add to Cart|Event - add_to_cart|-|-|-|-|-|-|
|Google Ads Remarketing - Cart Page|Event - view_cart|-|-|-|-|-|-|
|Google Ads Remarketing - View Item|Event - view_item|-|-|-|-|-|-|
|Google Ads - Add to Cart Conversion|Event - add_to_cart|-|-|-|-|-|-|
|Google Ads Conversion - Purchase|Event - purchase|-|-|-|-|-|-|

##### Universal Analytics Tags

|Tag Names |Firing Triggers | Track Type |GA Settings |Fields to Set |Content Groups |Enable Display Ad Feature |Enable Overriding Settings |Exceptions | Other |
|-|-|-|-|-|-|-|-|-|-|
|GA Event - EnquireLabs w/Product Data|EnquireLabs - Response|-|-|-|-|-|-|-|
|GA Event - EnquireLabs|EnquireLabs - Response|-|-|-|-|-|-|-|
|GA Event - Checkout Step|Event - add_payment_info Event - add_shipping_info Event - begin_checkout|-|-|-|-|-|-|-|
|GA Event - Purchase (do not unpause)|Event - purchase|-|-|-|-|-|-|-|
|GA - Event - Scroll 10,25,50,75,90|Scroll Depth - 10,25,50,75,90|-|-|-|-|-|-|-|
|GA Event - Klaviyo Form Submit - Form ID|Event - GA Event - Klaviyo Form Submit - Form ID|-|-|-|-|-|-|-|
|GA Event - Klaviyo Form Open - Form ID|Event - GA Event - Klaviyo Form Open - Form ID|-|-|-|-|-|-|-|
|GA Event - Klaviyo Form Close - Form ID|Event - GA Event - Klaviyo Form Close - Form ID|-|-|-|-|-|-|-|
|GA Event - Cart Pageview|Event - view_cart|-|-|-|-|-|-|-|
|GA Event - Remove from Cart|Event - remove_from_cart|-|-|-|-|-|-|-|
|GA Event - Add to Cart|Event - add_to_cart|-|-|-|-|-|-|-|
|GA - Pageview|All Pages|-|-|-|-|-|-|-|
|GA Event - Product List Click|Event - select_item|-|-|-|-|-|-|-|
|GA Event - Product Detail View|Event - view_item|-|-|-|-|-|-|-|
|GA Event - Product List Impression|Event - view_item_list|-|-|-|-|-|-|-|
|GA Event - Search Results Impression|Event - search_results|-|-|-|-|-|-|-|
|GA Event - Javascript Error Tracking Checkout Page|Pageview - Thank You Page|-|-|-|-|-|-|-|
|GA Event - home page - cloth diaper best sellers - Click URL|Click - GA Event - home page - cloth diaper best sellers - Click URL|-|-|-|-|-|-|-|
|GA Event - home page - featured popular collections - Click URL|Click - GA Event - home page - featured popular collections - Click URL|-|-|-|-|-|-|-|
|GA Event - navigation - main nav - Click Text|Click - GA Event - navigation - main nav - Click Text|-|-|-|-|-|-|-|
|GA Event - global feature - mini cart visible|Visible - GA Event - global feature - mini cart visible|-|-|-|-|-|-|-|
|GA Event - product page - previous or next - Click URL|Click - GA Event - product page - previous or next - Click URL|-|-|-|-|-|-|-|
|GA Event - navigation - mini cart buttons - Click Text|Click - GA Event - navigation - mini cart buttons - Click Text|-|-|-|-|-|-|-|
|GA Event - collection page - pageview|Page View - GA Event - collection page - pageview|-|-|-|-|-|-|-|
|GA Event - product page - info tabs - Click Text|Click - GA Event - product page - info tabs - Click Text|-|-|-|-|-|-|-|
|GA Event - home page - testimonials visible|Visible - GA Event - home page - testimonials visible|-|-|-|-|-|-|-|
|GA Event - email signup - customer login - Click Text|Form Trigger - GA Event - email signup - customer login - Click Text|-|-|-|-|-|-|-|
|GA Event - navigation - footer nav - Click Text|Click - GA Event - navigation - footer nav - Click Text|-|-|-|-|-|-|-|
|GA Event - collection page - pagination - Click Text|Click - GA Event - collection page - pagination - Click Text|-|-|-|-|-|-|-|
|GA Event - navigation - account click|Click - GA Event - navigation - account click|-|-|-|-|-|-|-|
|GA Event - global - mini cart checkbox - Click Text|Click - GA Event - global - mini cart checkbox - Click Text|-|-|-|-|-|-|-|
|GA Event - collection page - filter - Click Text|Click - GA Event - collection page - filter - Click Text|-|-|-|-|-|-|-|
|GA Event - email signup - customer create account - Click Text|Form Trigger - GA Event - email signup - customer create account - Click Text|-|-|-|-|-|-|-|
|GA Event - navigation - mini cart|Click - GA Event - navigation - mini cart|-|-|-|-|-|-|-|
|GA Event - email signup - footer email signup|Click - GA Event - email signup - footer email signup|-|-|-|-|-|-|-|
|GA Event - home page - are cloth diapers for you - Click URL|Click - GA Event - home page - are cloth diapers for you - Click URL|-|-|-|-|-|-|-|
|GA Event - search - onsite search|Click - GA Event - search - onsite search|-|-|-|-|-|-|-|
|GA Event - navigation - breadcrumbs - Click Text|Click - GA Event - navigation - breadcrumbs - Click Text|-|-|-|-|-|-|-|
|GA Event - navigation - show nav|Click - GA Event - navigation - show nav|-|-|-|-|-|-|-|
|GA Event - home page - signup and learn more - Click URL|Click - GA Event - home page - signup and learn more - Click URL|-|-|-|-|-|-|-|
|GA Event - cart page - pageview|Page View - GA Event - cart page - pageview|-|-|-|-|-|-|-|
|GA Event - navigation - mini cart close|Click - GA Event - navigation - mini cart close|-|-|-|-|-|-|-|
|GA Event - cart page - buttons - Click Text|Click - GA Event - cart page - buttons - Click Text|-|-|-|-|-|-|-|
|GA Event - navigation - top nav - Click URL|Click - GA Event - navigation - top nav - Click URL|-|-|-|-|-|-|-|

#### Triggers

|Trigger Names |Track Type |This Trigger Fires On |References to this Trigger|
|-|-|-|-|
|Update After Importing Event - subscribe|Custom Event|-|1|
|00 - NEEDS UPDATING AFTER IMPORT - Form - CCPA Out-Out|Form Submission|00 - UPDATE AFTER IMPORT - JS - CCPA Opt-Out Selected equals true|0|
|All Events|Custom Event|-|1|
|All Pages - Window Loaded|Window Loaded|-|5|
|Click - Buy Now|All Elements|Click Element matches CSS selector divclass=shopify-payment-button|0|
|Click - GA Event - cart page - buttons - Click Text|All Elements|Click Element matches CSS selector .has-no-side-gutter, .has-no-side gutter Page Path equals cart|1|
|Click - GA Event - collection page - filter - Click Text|All Elements|Click Element matches CSS selector .sort_container, .sort_container Page URL matches RegEx (ignore case) collections|1|
|Click - GA Event - collection page - pagination - Click Text|All Elements|Click Element matches CSS selector .container--pagination > .one-whole, .container--pagination > .one-whole Page URL matches RegEx (ignore case) collections|1|
|Click - GA Event - email signup - footer email signup|All Elements|Click Element matches CSS selector .control > .button, .control > .button |1|
|Click - GA Event - global - mini cart checkbox - Click Text|All Elements|Click Element matches CSS selector .product >  > .ajax-cart > data-ajax-cart-content='' > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__tos-checkbox > .tos, .product >  > .ajax-cart > data-ajax-cart-content='' > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__tos-checkbox > .tos |1|
|Click - GA Event - home page - are cloth diapers for you - Click URL|All Elements|Click Element matches CSS selector .buttons > .button, .buttons > .button Page Path equals |1|
|Click - GA Event - home page - cloth diaper best sellers - Click URL|All Elements|Click Element matches CSS selector #shopify-section-1557847268708, #shopify-section-1557847268708 Page Path equals |1|
|Click - GA Event - home page - featured popular collections - Click URL|All Elements|Click Element matches CSS selector #shopify-section-1600191632025, #shopify-section-1600191632025 Page Path equals |1|
|Click - GA Event - home page - signup and learn more - Click URL|All Elements|Click Element matches CSS selector .featured-promotions__wrapper, .featured-promotions__wrapper Page Path equals |1|
|Click - GA Event - navigation - account click|All Elements|Click Element matches CSS selector .header__link.action-area__link, .header__link.action-area__link |1|
|Click - GA Event - navigation - breadcrumbs - Click Text|All Elements|Click Element matches CSS selector .breadcrumb > ul, .breadcrumb > ul|1|
|Click - GA Event - navigation - footer nav - Click Text|All Elements|Click Element matches CSS selector .footer__content > .container, .footer__content > .container |1|
|Click - GA Event - navigation - main nav - Click Text|All Elements|Click Element matches CSS selector .header__menu-items, .header__menu-items |1|
|Click - GA Event - navigation - mini cart|All Elements|Click Element matches CSS selector .header__icons > .header-cart, .header__icons > .header-cart |1|
|Click - GA Event - navigation - mini cart buttons - Click Text|All Elements|Click Element matches CSS selector .product >  > .ajax-cart > data-ajax-cart-content='' > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__button-wrapper, .product >  > .ajax-cart > data-ajax-cart-content='' > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__button-wrapper |1|
|Click - GA Event - navigation - mini cart close|All Elements|Click Element matches CSS selector .product >  > .ajax-cart > .ajax-cart__close-icon, .product >  > .ajax-cart > .ajax-cart__close-icon |1|
|Click - GA Event - navigation - show nav|All Elements|Click Element matches CSS selector .header__open-menu, .header__open-menu |1|
|Click - GA Event - navigation - top nav - Click URL|All Elements|Click Element matches CSS selector #keyboard-nav-1 > .section, #keyboard-nav-1 > .section |1|
|Click - GA Event - product page - info tabs - Click Text|All Elements|Click Element matches CSS selector .accordion, .accordion |1|
|Click - GA Event - product page - previous or next - Click URL|All Elements|Click Element matches CSS selector .page-navigation-arrows, .page-navigation-arrows |1|
|Click - GA Event - search - onsite search|All Elements|Click Element matches CSS selector .header__inner-content > .header__search, .header__inner-content > .header__search |1|
|Enquire Labs - View|Custom Event|-|0|
|EnquireLabs - Response|Custom Event|-|3|
|Event - add_payment_info|Custom Event|-|3|
|Event - add_shipping_info|Custom Event|-|2|
|Event - add_to_cart|Custom Event|-|6|
|Event - begin_checkout|Custom Event|-|4|
|Event - GA Event - Klaviyo Form Close - Form ID|Custom Event|-|1|
|Event - GA Event - Klaviyo Form Open - Form ID|Custom Event|-|1|
|Event - GA Event - Klaviyo Form Submit - Form ID|Custom Event|-|1|
|Event - login|Custom Event|-|1|
|Event - purchase|Custom Event|-|9|
|Event - remove_from_cart|Custom Event|-|2|
|Event - search_results|Custom Event|-|4|
|Event - select_item|Custom Event|-|2|
|Event - sign_up|Custom Event|-|1|
|Event - subscribe|Custom Event|-|1|
|Event - user_data|Custom Event|-|2|
|Event - view_cart|Custom Event|-|3|
|Event - view_item|Custom Event|-|5|
|Event - view_item_list|Custom Event|-|3|
|Exception Event - Purchase Thank You Page|Custom Event|Page URL matches RegEx (ignore case) thank_you|thank-you|order|1|
|Form - CCPA Out-Out|Form Submission|NEEDS UPDATING - JS - CCPA Opt-Out Selected equals true|0|
|Form - Email Signup - Customer ID known|Form Submission|Form ID equals newsletter_form dlv - Customer ID does not equal undefined|1|
|Form Trigger - GA Event - email signup - customer create account - Click Text|Form Submission|Form Element matches CSS selector #create_customer, #create_customer Page Path equals accountregister|1|
|Form Trigger - GA Event - email signup - customer login - Click Text|Form Submission|Form Element matches CSS selector #customer_login, #customer_login Page Path equals accountlogin|1|
|GA4 Events - Facebook|Custom Event|-|0|
|Page View - GA Event - cart page - pageview|Page View|Page Path equals cart|1|
|Page View - GA Event - collection page - pageview|Page View|Page URL matches RegEx (ignore case) collections|1|
|Pageview - Cart Page|Window Loaded|Page Path matches RegEx cart|0|
|Pageview - Collections|Window Loaded|Page Path matches RegEx (ignore case) \collections\Page Path does not match RegEx (ignore case) products|0|
|Pageview - Initiate Checkout|Window Loaded|Page Path does not match RegEx (ignore case) checkouts.\thank_you|shipping|paymentPage URL contains checkout|0|
|Pageview - Products|Window Loaded|Page Path matches RegEx (ignore case) products|0|
|Pageview - Thank You Page|Window Loaded|Page Path matches RegEx order|thanks|thank_you|thank-you|1|
|Scroll Depth - 10,25,50,75,90|Scroll Depth|-|1|
|Timer - 10 Seconds|Timer|-|1|
|Timer - Every Second for 10 Secs|Timer|-|0|
|Visible - GA Event - global feature - mini cart visible|Element Visibility|-|1|
|Visible - GA Event - home page - testimonials visible|Element Visibility|Page Path equals|1|

#### Variables
##### User Defined Variables
|Name|Type|Folder|
|-|-|-|
|00 - UPDATE AFTER IMPORT - JS - CCPA Opt-Out Selected|Custom JavaScript|UPDATE ON INSTALL|
|adroll_adv_id|Constant|Elevar - Adroll|
|adroll_pix_id|Constant|Elevar - Adroll|
|AdWords - Conversion ID|Constant|UPDATE ON INSTALL|
|BING Account ID|Constant|Elevar - Bing|
|CCPA - AdWords LDU Flag|Custom JavaScript|Unfiled items|
|CCPA Cookie|1st Party Cookie|Elevar - CCPA Settings|
|cookie - GA Client ID|1st Party Cookie|Elevar 2.0 - Global|
|Cookie - Google Unique ID|1st Party Cookie|Elevar - Global Configurations|
|custom js - Adwords Add to Cart Product IDs|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords Add to Cart Shopify_US IDs|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords Add to Cart SKU|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords Add to Cart SKUs|Custom JavaScript|Elevar - Product Page|
|custom js - AdWords Cart Page Product IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - AdWords Cart Page Shopify_US IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Adwords Cart Page SKU|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - AdWords Cart View Product IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - AdWords Cart View Shopify_US IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - AdWords Cart View SKU|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Adwords Collection Page Product ID|Custom JavaScript|Elevar - Collection and Search Pages|
|custom js - Adwords Collection Page Shopify_US IDs|Custom JavaScript|Elevar - Collection and Search Pages|
|custom js - AdWords Collection Page SKU|Custom JavaScript|Elevar - Collection and Search Pages|
|custom js - Adwords Product View Product IDs|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords Product View Shopify_US IDs|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords Product View SKU|Custom JavaScript|Elevar - Product Page|
|custom js - AdWords Transaction ProductID|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - AdWords Transaction SKU|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Adwords View Product IDs|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords View Shopify_US IDs|Custom JavaScript|Elevar - Product Page|
|custom js - Adwords View SKU|Custom JavaScript|Elevar - Product Page|
|custom js - Checkout Page Product IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Checkout Page Shopify_US IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Checkout Page SKUs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Checkout Product Product IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Checkout Product Shopify_US IDs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Checkout Product SKUs|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Collection Page Product IDs|Custom JavaScript|Elevar - Collection and Search Pages|
|custom js - Collection Page Shopify_US IDs|Custom JavaScript|Elevar - Collection and Search Pages|
|custom js - Collection Page SKUs|Custom JavaScript|Elevar - Collection and Search Pages|
|custom js - Facebook Content IDs Checkout Page|Custom JavaScript|Elevar - Cart and Checkout|
|custom js - Facebook Content IDs Thank You Page|Custom JavaScript|Elevar - Cart and Checkout|
|Customer Email - CCPA|Custom JavaScript|Elevar - CCPA Settings|
|dlv - Add to Cart - Add Array|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Category|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Compare At Price|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Image|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Inventory|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Price|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Product ID|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Product Name|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Product Variant|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Add to Cart - Quantity|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Shopify ID|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Add to Cart - SKU|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Add to Cart - Variant ID|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Cart - Product Impressions|Elevar Monitoring Variable|Elevar - Cart and Checkout|
|dlv - Cart IDs|Data Layer Variable|Elevar - Cart and Checkout|
|dlv - Cart Product SKUs|Data Layer Variable|Elevar - Cart and Checkout|
|dlv - Cart Shopify_US IDs|Data Layer Variable|Elevar - Cart and Checkout|
|dlv - Cart Total|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Collection View - Name|Data Layer Variable|Elevar 2.0 - Collection and Search Page|
|dlv - Collections - ecommerce.impressions|Elevar Monitoring Variable|Elevar - Collection and Search Pages|
|dlv - Customer Email|Data Layer Variable|Elevar 2.0 - Global|
|dlv - Customer ID|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Customer User Consent Status|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - ecommerce|Elevar Monitoring Variable|Elevar - Cart and Checkout|
|dlv - ecommerce.cart_contents.products|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - ecommerce.checkout.products|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - ecommerce.impressions|Elevar Monitoring Variable|Elevar 2.0 - Collection and Search Page|
|dlv - Enquire Labs - Question|Data Layer Variable|Elevar / EnquireLabs|
|dlv - Enquire Labs - Response|Data Layer Variable|Elevar / EnquireLabs|
|dlv - event_id|Data Layer Variable|Elevar 2.0 - Global|
|dlv - Global - Currency Code|Elevar Monitoring Variable|Elevar 2.0 - Global|
|dlv - Global - Timestamp|Custom JavaScript|Elevar - Global Configurations|
|dlv - Global - User Email|Elevar Monitoring Variable|Elevar - Home and Global Pages|
|dlv - Global - Visitor Type|Data Layer Variable|Elevar 2.0 - Global|
|dlv - Klaviyo Form ID|Data Layer Variable|Elevar - Klaviyo|
|dlv - marketing - gclid|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - marketing - landing_site|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - marketing - utm_campaign|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - marketing - utm_medium|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - marketing - utm_source|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Page Type|Elevar Monitoring Variable|Elevar - Home and Global Pages|
|dlv - Product View - Brand|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Category Name|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Compare At Price|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Details Array|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Image|Data Layer Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Inventory|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Name|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Price|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Product ID|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Shopify_US ID|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Product View - SKU|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Variant|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Product View - Variant Compare At Price|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Product View - Variant ID|Elevar Monitoring Variable|Elevar 2.0 - Product Page|
|dlv - Product View - Variant Inventory Quantity|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Product View - Variant Price|Elevar Monitoring Variable|Elevar - Product Page|
|dlv - Remove From Cart - Array|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Search - Search Term|Elevar Monitoring Variable|Elevar - Collection and Search Pages|
|dlv - Select Item - Array|Data Layer Variable|Elevar 2.0 - Collection and Search Page|
|dlv - Thank You Page - Coupon Code Name|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Address 1|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Address 2|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer City|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Country Code|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Email|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer First Name|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer ID|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Last Name|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Lifetime Value|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Phone Number|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Province Code|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer State|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Total Order Count|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Customer Zip|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Discount Amount|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - ecommerce.purchase|Elevar Monitoring Variable|Elevar - Cart and Checkout|
|dlv - Thank You Page - ecommerce.purchase.products|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Order ID|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Order Name|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Order Revenue|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Order Subtotal|Elevar Monitoring Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Product IDs Array|Custom JavaScript|Elevar - Cart and Checkout|
|dlv - Thank You Page - Product Page IDs|Custom JavaScript|Elevar - Cart and Checkout|
|dlv - Thank You Page - Product Page SKUs|Custom JavaScript|Elevar - Cart and Checkout|
|dlv - Thank You Page - Product Shopify IDs|Custom JavaScript|Elevar - Cart and Checkout|
|dlv - Thank You Page - Product SKU Array|Custom JavaScript|Elevar - Cart and Checkout|
|dlv - Thank You Page - Shipping|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Tax|Data Layer Variable|Elevar 2.0 - Cart and Checkout|
|dlv - Thank You Page - Variant IDs Array|Custom JavaScript|Elevar - Cart and Checkout|
|DOM - Page Title|DOM Element|Elevar 2.0 - Global|
|Facebook Pixel ID|Constant|UPDATE AFTER IMPORTING|
|GA - UA-12785741-1|Google Analytics Settings|UPDATE ON INSTALL|
|GA Property ID for Enquire Labs Import|Constant|Elevar / EnquireLabs|
|GA Variable - Enquire Labs|Google Analytics Settings|Elevar / EnquireLabs|
|GA4 ID|Constant|UPDATE AFTER IMPORTING|
|Google Ads - Conversion ID|Constant|UPDATE AFTER IMPORTING|
|js - Checkout Page - SKUs|Custom JavaScript|Elevar 2.0 - Cart and Checkout|
|js - Facebook - Content IDs - Cart Contents|Custom JavaScript|Elevar 2.0 - FB|
|js - Facebook - Content IDs - Cart Page|Custom JavaScript|Elevar 2.0 - FB|
|js - Facebook - Content IDs - Checkout Page|Custom JavaScript|Elevar 2.0 - FB|
|js - Facebook - Content IDs - Thank You Page|Custom JavaScript|Elevar 2.0 - FB|
|JS - Facebook LDU|Custom JavaScript|Elevar - CCPA Settings|
|js - GA4 - add to cart|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - begin checkout|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - purchase|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - remove from cart|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - select item|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - view cart|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - view item|Custom JavaScript|Elevar 2.0 - GA4|
|js - GA4 - view item list|Custom JavaScript|Elevar 2.0 - GA4|
|js - Google Ads - Add to Cart - SKU|Custom JavaScript|Elevar 2.0 - Google Ads|
|js - Google Ads - Cart Page - SKU|Custom JavaScript|Elevar 2.0 - Google Ads|
|js - Google Ads - Collection Page - SKU|Custom JavaScript|Elevar 2.0 - Google Ads|
|js - Google Ads - Product View - SKU|Custom JavaScript|Elevar 2.0 - Google Ads|
|js - Google Ads - Purchase - SKU|Custom JavaScript|Elevar 2.0 - Google Ads|
|js - Google Ads - Purchase Product Data|Custom JavaScript|Elevar 2.0 - Google Ads|
|js - New Customer - True or False|Custom JavaScript|Elevar 2.0 - Cart and Checkout|
|js - New Customer - Yes or No|Custom JavaScript|Elevar 2.0 - Cart and Checkout|
|js - Remove PII and Duplicate Transactions from GA Hit|Custom JavaScript|Elevar 2.0 - Global|
|JS - Remove PII and Duplicate Transactions from Hit|Custom JavaScript|Elevar - Global Configurations|
|js - Remove PII from GA Hit|Custom JavaScript|Elevar 2.0 - Global|
|js - Thank You Page - Product ID Array|Custom JavaScript|Elevar 2.0 - Cart and Checkout|
|js - Thank You Page - Product Name Array|Custom JavaScript|Elevar 2.0 - Cart and Checkout|
|Microsoft Ads UET Tag ID|Constant|Unfiled items|
|NEEDS UPDATING - JS - CCPA Opt-Out Selected|Custom JavaScript|Facebook CCPA - Elevar|
|regex - Page Type|RegEx Table|Elevar 2.0 - Global|
|UA-12785741-1|Google Analytics Settings|UPDATE AFTER IMPORTING|
|url - Search - Search Term|URL|Elevar 2.0 - Collection and Search Page|

##### Data Layer Variables
|Variable Names |Data Layer Variable Name |References to this variable
|-|-|
##### Google Analytics Settings Variables
>* Cookie Domain set to auto
>* Content Groups Index: 1;
>* Content Group: {{Data Layer Var - pageType 1003}}
>* Enable Enhanced Ecommerce Features = Use Data Layer
##### HTTP Referrer Variables
##### URL Variables

***

Primary Knowledge Sources:
1. Chris@365-holdings.com
2. Derek@365-holdings.com
