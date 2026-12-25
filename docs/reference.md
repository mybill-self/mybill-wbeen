# WBeen integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `wbeen`
- Class: `Modules\DomainProviders\Wbeen\WbeenRegistrar`
- Installed path: `modules/domain_providers/wbeen/WbeenRegistrar.php`

## Capabilities reported to MyBill

- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy
- `pricing` — import TLD pricing

## Settings

- `email` (text), required — Account Email. The email address of your WBeen reseller account.
- `api_key` (password), required — API Key. From your WBeen reseller account.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
