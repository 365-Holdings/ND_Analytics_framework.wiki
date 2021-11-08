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
|Universal Analytics Tag 1|Page View 1000|Page View|GA Settings 1004|Field Name: allowLinker;  Value: true|Index: 1; Content Group: Data Layer Var - pageType 1003|TRUE|:heavy_check_mark:|Page View 1003|<ul><li> Auto Link Domains: shop.culturesforhealth.com, culturesforhealth.com, cfh-wp.testandgo.io; <li> Use Hash as delimiter: FALSE; <li> Decorate Forms: TRUE; <li> Use Debug Version: FALSE; <li> Enable Enhanced Link Attribution: FALSE|
|Universal Analytics 14|Page View 1001|Transaction|GA Settings 1004|N/A|N/A|TRUE|:heavy_check_mark:|Page View 1003||N/A||||
|Universal Analytics Tag 29|Page View 1003|Page View|GA Settings 1009|N/A|N/A|FALSE|N/A|N/A|N/A|N/A|N/A|N/A|
|Universal Analytics Tag 30|Page View 1004|Transaction|GA Settings 1009|N/A|N/A|FALSE|:heavy_check_mark:|N/A|N/A|N/A|N/A|N/A|N/A|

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
