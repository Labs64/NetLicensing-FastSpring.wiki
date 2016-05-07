## Configure your product within FastSpring

To integrate for one-time product purchase (Licensing Model _"..."_), follow these steps:

### 1. Add a new "Fulfillment Action" to the product
![Figure p01](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p01.png)

### 2. Choose "Generate a License" -> "Script (PHP or JavaScript)"
![Figure p02](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p02.png)

### 3. On the next step for "Script Type" choose "PHP", leave other parameters unchanged, click "Create"
![Figure p03](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p03.png)

### 4. Paste content of the file "netlicensing-license-generator.php" to the opened text field "Script Source Code (PHP)"
![Figure p04](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p04.png)

### 5. At the top of the script edit "user configuration" section
![Figure p05](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p05.png)

### 6. Save Fulfillment Action
![Figure p06](https://raw.githubusercontent.com/Labs64/NetLicensingClient-FastSpring/master/images/p06.png)
