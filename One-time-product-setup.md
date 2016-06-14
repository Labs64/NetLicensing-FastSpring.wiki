**Please note:** you will need a fully configured NetLicensing product. Please refer to [[NetLicensing setup|NetLicensing-setup]] section.

#### 1. Create new or select an existing one FastSpring product
Go to _SpringBoard Store Home » Products and Pages_ and select _Create Product_.
![Figure p01](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p01-create-product.png)

#### 2. Product fulfillment action setup
Click to _Add_ link in the _Fulfillment Actions_ section.
![Figure p02](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p02-add-fulfillment.png)

#### 3. Choose fulfillment action
Select _Generate a License_ and then choose _Script (PHP or JavaScript)_ from the drop-down menu. Click _Next_.
![Figure p03](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p03-generate-license-php-01.png)

#### 4. Generate a license - Script Type
Select _Script Type_ - PHP and click on _Create_.
![Figure p04](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p04-generate-license-php-02.png)

#### 5. Script source code
Insert [netlicensing-license-generator.php](https://github.com/Labs64/NetLicensing-FastSpring/blob/master/netlicensing-license-generator.php) script into the _Script Source Code (PHP)_ textbox and customize following variables:
- **productType**           - FastSpring product type; e.g. one-time or subscription
- **productNumber**         - NetLicensing product number
- **licenseTemplateNumber** - NetLicensing license template number
- **nlicUsername**          - NetLicensing username
- **nlicPassword**          - NetLicensing password
![Figure p05](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p05-generate-license-php-03.png)

#### 6. Setup eMail/Web notification
Select _Send Email » Show Web Notification_ and click _Next_.
![Figure p06](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p06-add-fulfillment-notification.png)

#### 7. Define Email contents
Provide _Email (Text)_ and _Email (HTML)_ content using [Common Email / Web Template Variables](https://support.fastspring.com/hc/en-us/articles/207439106-Common-Email-Web-Template-Variables).

e.g.

    Licensee Number: #{orderItem.fulfillment.license.licenses[0]}

![Figure p07](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p07-add-fulfillment-email.png)

#### 8. Define Web contents
Provide _Web Title_ and _Web Contents_ which will be displayed on order completion page. Refer to [Common Email » Web Template Variables](https://support.fastspring.com/hc/en-us/articles/207439106-Common-Email-Web-Template-Variables) for the variables list.
![Figure p08](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p08-add-fulfillment-web.png)

#### 9. Test FastSpring ordering process
After order completion, NetLicensing _Licensee_ will be created along with the acquired _Licenses_. Licensee Number will be displayed on the order confirmation page.
![Figure p09](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p09-shop-order-confirmation.png)

#### 10. Verify created licensee
Go to _Manage » Licensees_ and locate created licensee by _Licensee Number_.

**Tip:** for your convenience you can filter licensees list by product number using _Filter By_ functionality.

![Figure p10](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/n04-licensees-list.png)

#### 11. Verify created license
Go to _Manage » Licenses_ and filter all created licenses by _Licenses Number_ using _Filter By_ functionality.
![Figure p11](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/n05-licenses-list.png)

Open License details. _FastSpringReference_ and _FastSpringProduct_ are defined as a reference to FastSping order.
![Figure p11](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p10-netlicensing-license-detail.png)