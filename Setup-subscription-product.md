**Please note:** you will need a fully configured NetLicensing product. Please refer to [[NetLicensing setup|NetLicensing-setup]] section.

#### 1. Create new or select an existing one FastSpring product
Go to _SpringBoard Store Home » Products and Pages_ and select _Create Product_.
![Figure s01](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s01-create-product.png)

#### 2. Product fulfillment action setup
Click to _Add_ link in the _Fulfillment Actions_ section.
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
Select _Send Email » Show Web Notification_ and click _Next_.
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

... define name of the custom field as `custom_referrer`.
![Figure s10](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s10-add-custom-referrer.png)

... enter a public display name and click on _Add Field_ to define _Active Form Fields_.
![Figure s11](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s11-add-custom-referrer-display.png)

... define name as `custom_referrer` and enter _Question Text_.
![Figure s12](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s12-add-custom-referrer-question.png)

... save custom field.
![Figure s13](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s13-add-custom-referrer-save.png)

#### 10. Add Custom Field Condition

Click on _Edit_ in _Conditions_ section to add new condition to the custom field.
![Figure s14](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s14-add-custom-referrer-condition.png)

Select _Order Environment Condition_ option and click on _'Next'_.
![Figure s15](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s15-add-custom-referrer-condition-env.png)

Define _Environment Tag_ as `licensee_number`.
![Figure s16](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s16-add-custom-referrer-condition-env-tag.png)

#### 11. Test FastSpring ordering process
Proceed to _Store Testing_ console and enter `licensee_number` as a tag. Open _Cart_.
![Figure s17](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s17-store-testing-tag.png)

... click on _Add to Order_.
![Figure s18](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s18-store-testing-cart.png)

... click on _Order Now_.
![Figure s19](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s19-store-testing-ordernow.png)

Select _Licensee Number_ from _Operate » Licensees_ view.
![Figure s20](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s20-netlicensing-licensee-number.png)

Enter _Licensee Number_ in defined field and click on _Complete Order_.
![Figure s21](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s21-store-testing-complete-order.png)

_Order Confirmation_ view will confirm successfully acquisition.
![Figure s22](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s22-store-testing-order-confirmation.png)

#### 12. Verify created license
After order completion, acquired _License_ will be created.
Go to _Manage » Licenses_ and locate created _License_ by _Licensee Number_.

**Tip:** for your convenience you can filter licenses list by _Licensee_ using _Filter By_ functionality.

![Figure s23](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s23-netlicensing-license-create.png)

Open _License_ details. _FastSpringSubscriptionReference_ and _FastSpringProduct_ are defined as a reference to FastSping order.
![Figure s24](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s24-netlicensing-license-detail.png)

Verify validation response using [NetLicensing API](https://www.labs64.de/confluence/x/pwCo).
![Figure s25](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/s25-netlicensing-licensee-validation.png)