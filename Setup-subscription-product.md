**Please note:** you will need a fully configured NetLicensing product. Please refer to [[NetLicensing setup|NetLicensing-setup]] section.

#### 1. Create new or select an existing one FastSpring product
Go to _SpringBoard Store Home » Products and Pages_ and select _Create Product_.
![Figure s01](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s01-create-product.png)

#### 2. Product fulfillment action setup
Click to _Add_ link next to the _"Fulfillment Actions"_.
![Figure s02](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s02-add-fulfillment.png)

#### 3. Choose fulfillment action
Select _Generate a License_ and then choose _Script (PHP or JavaScript)_ from the drop-down menu. Click _Next_.
![Figure s03](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s03-generate-license-php-01.png)

#### 4. Generate a license - Script Type
Select _Script Type_ - PHP and click on _Create_
![Figure s04](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s04-generate-license-php-02.png)

#### 5. Script source code
Insert [netlicensing-license-generator.php](https://github.com/Labs64/NetLicensing-FastSpring/blob/master/netlicensing-license-generator.php) script into the _Script Source Code (PHP)_ textbox and customize following variables:
- **productType**           - FastSpring product type; e.g. one-time or subscription
- **productNumber**         - NetLicensing product number
- **licenseTemplateNumber** - NetLicensing license template number
- **nlicUsername**          - NetLicensing username
- **nlicPassword**          - NetLicensing password
![Figure s05](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s05-generate-license-php-03.png)

#### 6. Setup eMail/Web notification
Select _Send Email / Show Web Notification_ and click _Next_.
![Figure s06](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s06-add-fulfillment-notification.png)

#### 7. Define Email contents
Provide _Email (Text)_ and _Email (HTML)_ content using [Common Email / Web Template Variables](https://support.fastspring.com/hc/en-us/articles/207439106-Common-Email-Web-Template-Variables).

e.g.

    Licensee Number: #{orderItem.fulfillment.license.licenses[0]}

![Figure s07](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s07-add-fulfillment-email.png)

#### 8. Define Web contents
Provide _Web Title_ and _Web Contents_ which will be displayed on order completion page. Refer to [Common Email / Web Template Variables](https://support.fastspring.com/hc/en-us/articles/207439106-Common-Email-Web-Template-Variables) for the variables list.
![Figure s08](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p08-add-fulfillment-web.png)

#### 9. Add Custom Field
![Figure s09](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s09-add-custom-fields.png)

... define name of the custom field as `custom_referrer`
![Figure s10](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s10-add-custom-referrer.png)

... enter a public display name and click on _'Add Field'_ to define _'Active Form Fields'_
![Figure s11](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s11-add-custom-referrer-display.png)

... define name as `custom_referrer` and enter _Question Text_
![Figure s12](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s12-add-custom-referrer-question.png)

... save custom field
![Figure s13](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s13-add-custom-referrer-save.png)

***

> WORK-IN-PROGRESS

***

![Figure s14](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s14-add-custom-referrer-condition.png)
![Figure s15](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s15-add-custom-referrer-condition-env.png)
![Figure s16](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s16-add-custom-referrer-condition-env-tag.png)

***

#### 9. Test FastSpring order process
After order completion, NetLicensing _Licensee_ will be created along with the acquired _Licenses_. Licensee Number will be displayed on the order confirmation page.
![Figure s09](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p09-shop-order-confirmation.png)

#### 10. Verify created licensee
Go to _Manage » Licensees_ and locate created licensee by Licensee Number.

**Tip:** for your convenience you can filter licensees list by product number using _Filter By_ functionality.

![Figure s10](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/n04-licensees-list.png)

#### 11. Verify created license
Go to _Manage » Licenses_ and filter all created licenses by Licenses Number using _Filter By_ functionality.
![Figure s11](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/n05-licenses-list.png)

***

#### 12. Return to home screen, choose "Custom Fields" and add a new one

#### 13. Name the new field "custom_referrer", click "Next"

#### 14. Set "Display name" and add new "Active Form Field"

#### 15. Fill the next form as in the screenshot and save the new field and the form design

#### 16. Edit "Conditions", set to "Order Environment Condition", set "Applies When" -> "Environment Tag Exists" to "licensee_number"