# WBeen for MyBill

Domain reseller API from WBeen. Register, transfer and renew domains, manage nameservers, registrar lock, ID protection and EPP codes, and import TLD pricing, paid from your WBeen credit balance.

This is the official WBeen domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- WBeen website: https://secure.wbeen.com

## What it does

- Register domains
- Transfer domains
- Renew domains
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Import TLD pricing

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **WBeen** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the WBeen credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Account Email | text | Yes |
| API Key | password | Yes |

- **Account Email** — The email address of your WBeen reseller account.
- **API Key** — From your WBeen reseller account.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-wbeen/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
