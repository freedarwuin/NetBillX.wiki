You can sell Plugin or Payment gateway at [Envato](https://author.envato.com)

Users can search from [codecanyon.net](https://codecanyon.net/category/php-scripts?term=phpnuxbill)

Make your item title like this:   
**Phpnuxbill Plugin** _Ticket Support_   
**Phpnuxbill Payment Gateway** _Paypal_
**Phpnuxbill Theme** _Techno_

PhpNuxBill will detect **Phpnuxbill**

Your zip file must have **plugin** or **paymentgateway** folder

Example structure for plugin.zip
```
├── plugin/
│   ├── plugin.php
│   └── ui/
│       └── plugin.tpl
├── changelog.txt
├── install.txt
└── license.txt
```
Example structure for paymentgateway.zip
```
├── paymentgateway/
│   ├── payment.php
│   └── ui/
│       └── payment.tpl
├── changelog.txt
├── install.txt
└── license.txt
```

Example structure for theme.zip
```
├── theme/
│   └── theme_name/
│       ├── home.tpl
│       └── order.tpl
├── changelog.txt
├── install.txt
└── license.txt
```

or you can make full package

Example structure for fullpackage.zip
```
├── theme/
│   └── theme_name/
│       ├── home.tpl
│       └── order.tpl
├── paymentgateway/
│   ├── payment.php
│   └── ui/
│       └── payment.tpl
├── plugin/
│   ├── plugin.php
│   └── ui/
│       └── plugin.tpl
├── changelog.txt
├── install.txt
└── license.txt
```

`install.txt` instruction to install manually   
`license.txt` is your license for the plugin

all the files inside folder **plugin** or **paymentgateway** will be move to PhpNuxBill system, and theme will be move to ui/themes