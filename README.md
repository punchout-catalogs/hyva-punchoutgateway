# Hyva Compatibility Module for Punchout_Gateway


## Installation Via Composer

Releases after 1.0.5 require PHP 8.2 to 8.5. Stores on older PHP versions stay on 1.0.5 or earlier.

```bash
composer require punchout-catalogs/hyva-punchoutgateway
php bin/magento module:enable Hyva_PunchoutGateway
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy
php bin/magento cache:flush
```


## Support

For Hyva_PunchoutGateway or Punchout_Gateway issues, please reach out to customer.service@punchoutcatalogs.com.

For Hyva-specific issues, consult the [Hyva Documentation](https://docs.hyva.io/) or [Hyva Slack Community](https://hyva.io/slack).


## License

OSL-3.0 / AFL-3.0
