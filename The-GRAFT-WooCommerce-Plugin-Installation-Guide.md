# The GRAFT WooCommerce Plugin Installation Guide
** (Manual Installation instructions) **

_**The GRAFT WooCommerce Plugin**_ - allows WooCommerce stores to accept CryptoCurrency (Bitcoin, Ethereum and GRFT) payments.

## Prerequisites:
- Your online store based on WordPress (you have to do it yourself)
- SMTP Server credentials (you have to do it yourself)
- GRAFT Node instance (you have to do it with: https://github.com/graft-project/graft-ng/wiki/Alpha-RTA-Testnet-Install-&-Usage-Instruction)
> You don't need this step if you installed  it  for Exchange Broker
- Exchange Broker (you have to do it with:  https://github.com/graft-project/exchange-broker/blob/master/README.md)
- Payment Gateway (you have to do it with: https://github.com/graft-project/payment-gateway/blob/master/README.md )

## Installation

### 1. Install plugin:
1.1. Plugin for WooCommerce is in  directory  src/payment-gateway/PaymentGateway/Plugins/WooCommercePlugin.zip 
1.2. Download plugin - you can download plugin two ways

**Via FTP**

1.2.1. Upload the WooCommercePlugin.zip  to the /wp-content/plugins/ directory located on your server.

**Via Wordpress Dashboard**

1.2.2.  Log into your WordPress dashboard
1.2.3. Go to  WordPress Dashboard.
1.2.4. Enter menu  Plugins -> Add New(Pic.2):


Pic.2

1.2.5. Navigate ADD Plugins -> Add Plugin(Pic.3,1):


Pic.3

1.3. Choose (Pic.4,[3]) the WooCommercePlugin.zip file and press button “Install Now” (Pic.4,[4]):


Pic.4

### 2. Activate plugin
2.1. Press button “Activate Plagin” (Pic.5,[1]):


Pic.5


2.2. Plugin is activated if you can see screen(Pic.6,[1]):


Pic.6

### 3. Configure API key and Secret Key:
3.1. Go to Payment Gateway terminal and Login as Merchant ().
3.2. Create a new online story in Payment Gateway 
3.3. Create new API key.
3.3.  Press button “Detail” on the record of new API Key and save API key and Secret Key.

### 4. Configure setting:
4.1 Go to menu WooCommerce > Settings (Pic.7):


Pic.7

4.2. Press bookmark “Payments” (Pic.8):

Pic.8

4.3. Select row GRAFT (Pic.8,[1]) and press button Manage (Pic.8,[2]) 
4.3. Enter API credentials (Pic.9): 

Pic.9
where:
API Key (Pic.9,[1]) - API key from PaymentGateway
API Secret (Pic.9,[2]) - API Secret from PaymentGateway.

For saving information  enable the plugin and press button “Save changes”(Pic.9,[3]).

4.4. Go to menu WooCommerce > Settings (Pic.7) again, press bookmark “Payment” (Pic.10):

Pic.10

Plugin is installed successfully if you can see on the screen record (Pic.10,[1]) and on the button Manage you can see filled API credentials (Pic.9).

