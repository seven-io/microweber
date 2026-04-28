<p align="center">
  <img src="https://www.seven.io/wp-content/uploads/Logo.svg" width="250" alt="seven logo" />
</p>

<h1 align="center">seven SMS for Microweber</h1>

<p align="center">
  Bulk SMS for your <a href="https://microweber.com/">Microweber</a> users via the seven gateway.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-teal.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Microweber-admin%20module-blue" alt="Microweber admin module" />
  <img src="https://img.shields.io/badge/PHP-7.4%2B-purple" alt="PHP 7.4+" />
</p>

---

## Features

- **Bulk SMS to Users** - Compose a single message and broadcast to all users with a phone number - see [screenshot](_screenshots/sms_bulk.png)
- **Native Admin Module** - Lives next to the other Microweber admin modules under *Modules*

## Prerequisites

- [Microweber](https://microweber.com/) installation
- A [seven account](https://www.seven.io/) with API key ([How to get your API key](https://help.seven.io/en/developer/where-do-i-find-my-api-key))

## Installation

1. Unzip the [latest release](https://github.com/seven-io/microweber/releases/latest) into the admin modules folder:

   ```bash
   unzip -d /path/to/microweber/userfiles/modules/admin <archive_name>.zip
   ```

2. In the Microweber admin go to **Modules**, filter by *Admin modules* + *Uninstalled*, and install **Seven**.
3. Reload the page, click the new *Seven* module and paste your seven API key - see [screenshot](_screenshots/settings.png).

## Usage

Open **Modules > Seven** in the admin, compose your message, optionally filter the recipient list and click **Send**.

## Support

Need help? Feel free to [contact us](https://www.seven.io/en/company/contact/) or [open an issue](https://github.com/seven-io/microweber/issues).

## License

[MIT](LICENSE)
