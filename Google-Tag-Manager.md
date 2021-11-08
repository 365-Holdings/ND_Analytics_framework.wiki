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
|*Update After Importing* Event - subscribe|Custom Event|-|1|
|00 - NEEDS UPDATING AFTER IMPORT - Form - CCPA Out-Out|Form Submission|00 - UPDATE AFTER IMPORT - JS - CCPA Opt-Out Selected equals true|0|
|All Events|Custom Event|-|1|
|All Pages - Window Loaded|Window Loaded|-|5|
|Click - Buy Now|All Elements|Click Element matches CSS selector div[class="shopify-payment-button"] *|0|
"|Click - GA Event - cart page - buttons - Click Text|All Elements|Click Element matches CSS selector .has-no-side-gutter, .has-no-side-gutter *
Page Path equals /cart|1|"
"|Click - GA Event - collection page - filter - Click Text|All Elements|Click Element matches CSS selector .sort_container, .sort_container *
Page URL matches RegEx (ignore case) /collections|1|"
"|Click - GA Event - collection page - pagination - Click Text|All Elements|Click Element matches CSS selector .container--pagination > .one-whole, .container--pagination > .one-whole *
Page URL matches RegEx (ignore case) /collections|1|"
|Click - GA Event - email signup - footer email signup|All Elements|Click Element matches CSS selector .control > .button, .control > .button *|1|
|Click - GA Event - global - mini cart checkbox - Click Text|All Elements|Click Element matches CSS selector .product > * > .ajax-cart > [data-ajax-cart-content=''] > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__tos-checkbox > .tos, .product > * > .ajax-cart > [data-ajax-cart-content=''] > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__tos-checkbox > .tos *|1|
"|Click - GA Event - home page - are cloth diapers for you - Click URL|All Elements|Click Element matches CSS selector .buttons > .button, .buttons > .button *
Page Path equals /|1|"
"|Click - GA Event - home page - cloth diaper best sellers - Click URL|All Elements|Click Element matches CSS selector #shopify-section-1557847268708, #shopify-section-1557847268708 *
Page Path equals /|1|"
"|Click - GA Event - home page - featured popular collections - Click URL|All Elements|Click Element matches CSS selector #shopify-section-1600191632025, #shopify-section-1600191632025 *
Page Path equals /|1|"
"|Click - GA Event - home page - signup and learn more - Click URL|All Elements|Click Element matches CSS selector .featured-promotions__wrapper, .featured-promotions__wrapper *
Page Path equals /|1|"
|Click - GA Event - navigation - account click|All Elements|Click Element matches CSS selector .header__link.action-area__link, .header__link.action-area__link *|1|
|Click - GA Event - navigation - breadcrumbs - Click Text|All Elements|Click Element matches CSS selector .breadcrumb > ul, .breadcrumb > ul *|1|
|Click - GA Event - navigation - footer nav - Click Text|All Elements|Click Element matches CSS selector .footer__content > .container, .footer__content > .container *|1|
|Click - GA Event - navigation - main nav - Click Text|All Elements|Click Element matches CSS selector .header__menu-items, .header__menu-items *|1|
|Click - GA Event - navigation - mini cart|All Elements|Click Element matches CSS selector .header__icons > .header-cart, .header__icons > .header-cart *|1|
|Click - GA Event - navigation - mini cart buttons - Click Text|All Elements|Click Element matches CSS selector .product > * > .ajax-cart > [data-ajax-cart-content=''] > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__button-wrapper, .product > * > .ajax-cart > [data-ajax-cart-content=''] > .ajax-cart__form > .ajax-cart__details-wrapper > .ajax-cart__button-wrapper *|1|
|Click - GA Event - navigation - mini cart close|All Elements|Click Element matches CSS selector .product > * > .ajax-cart > .ajax-cart__close-icon, .product > * > .ajax-cart > .ajax-cart__close-icon *|1|
|Click - GA Event - navigation - show nav|All Elements|Click Element matches CSS selector .header__open-menu, .header__open-menu *|1|
|Click - GA Event - navigation - top nav - Click URL|All Elements|Click Element matches CSS selector #keyboard-nav-1 > .section, #keyboard-nav-1 > .section *|1|
|Click - GA Event - product page - info tabs - Click Text|All Elements|Click Element matches CSS selector .accordion, .accordion *|1|
|Click - GA Event - product page - previous or next - Click URL|All Elements|Click Element matches CSS selector .page-navigation-arrows, .page-navigation-arrows *|1|
|Click - GA Event - search - onsite search|All Elements|Click Element matches CSS selector .header__inner-content > .header__search, .header__inner-content > .header__search *|1|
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
"|Form - Email Signup - Customer ID known|Form Submission|Form ID equals newsletter_form
dlv - Customer ID does not equal undefined|1|"
"|Form Trigger - GA Event - email signup - customer create account - Click Text|Form Submission|Form Element matches CSS selector #create_customer, #create_customer *
Page Path equals /account/register|1|"
"|Form Trigger - GA Event - email signup - customer login - Click Text|Form Submission|Form Element matches CSS selector #customer_login, #customer_login *
Page Path equals /account/login|1|"
|GA4 Events - Facebook|Custom Event|-|0|
|Page View - GA Event - cart page - pageview|Page View|Page Path equals /cart|1|
|Page View - GA Event - collection page - pageview|Page View|Page URL matches RegEx (ignore case) /collections|1|
|Pageview - Cart Page|Window Loaded|Page Path matches RegEx \/cart|0|
"|Pageview - Collections|Window Loaded|Page Path matches RegEx (ignore case) \/collections\/
Page Path does not match RegEx (ignore case) \/products\/|0|"
"|Pageview - Initiate Checkout|Window Loaded|Page Path does not match RegEx (ignore case) checkouts.*\/thank_you|shipping|payment
Page URL contains checkout|0|"
|Pageview - Products|Window Loaded|Page Path matches RegEx (ignore case) \/products\/|0|
|Pageview - Thank You Page|Window Loaded|Page Path matches RegEx order|thanks|thank_you|thank-you|1|
|Scroll Depth - 10,25,50,75,90|Scroll Depth|-|1|
|Timer - 10 Seconds|Timer|-|1|
|Timer - Every Second for 10 Secs|Timer|-|0|
|Visible - GA Event - global feature - mini cart visible|Element Visibility|-|1|
|Visible - GA Event - home page - testimonials visible|Element Visibility|Page Path equals /|1|

#### Events
* Example
* Example

#### Variables
##### Auto-Event Variables
|Variable Names |Variable Type
|-|-|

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
