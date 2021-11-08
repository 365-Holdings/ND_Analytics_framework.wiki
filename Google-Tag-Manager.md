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
|Custom Event 1001 |Custom Event |<ul><li>_event matches RegEx (.*)</li><li>URL - URL 1005 contains (/checkout/onepage/success/)</li><li>URL - HOST 1002 does NOT match RegEx (wholesale\.culturesforhealth\.com)</li></ul> |<ul><li>Custom HTML Tag 21</li><li>Custom HTML Tag 22</li> <li>Custom HTML Tag 25</li><li>Google Ads Conversion Tracking Tag 28</li><li>Universal Analytics Tag 14</li></ul>|
|Page View 1000|Page View|All Page Views|<ul><li>Custom HTML Tag 21</li><li>Custom HTML Tag 24</li><li>Universal Analytics Tag 1</li></ul>|
|Page View 1002|Page View|URL - Host 1002(contains culturesforhealth)|Google Ads Remarketing Tag 15|
|Page View 1003|Page View|URL - Host 1002 (matches RegEx wholesale \.culturesforhealth\.com)|<ul><li>Universal Analytics Tag 1</li><li>Universal Analytics Tag 14</li><li>Universal Analytics Tag 29</li></ul>|
|Page View 1004|Page View|URL - Host 1002 (matches RegEx wholesale \.culturesforhealth\.com);  URL - URL 1005|Universal Analytics Tag 30|
|Page View 1005|Page View|URL - URL 1005 (matches RegEx (checkout/cart&#124;firecheckout&#124;contact-us))|Custom HTML Tag 23|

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
