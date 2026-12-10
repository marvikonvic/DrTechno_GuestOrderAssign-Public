# DrTechno Guest Order Assignment

![DrTechno Guest Order Assign - Link guest orders to Magento 2 accounts](docs/images/readme-banner-en.png)

[![Version](https://img.shields.io/badge/version-1.1.2-0A66C2.svg)](https://github.com/marvikonvic/DrTechno_GuestOrderAssign-Public)
[![Magento](https://img.shields.io/badge/Magento-2.4.6--2.4.9-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/DrTechno_GuestOrderAssign-Public)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MB%20Perpetual%20Module%20License-6F42C1.svg)](LICENSE.md)

[Srpski](README.sr.md) · **English**

`DrTechno_GuestOrderAssign` links existing guest orders to registered customer accounts. The automatic flow runs when a new customer account is created and matches orders by email address. An administrator can manually assign an individual guest order by entering a customer email address or customer ID.

Public product documentation and screenshots.

## Table of contents

- [1. Overview](#drtechno-guest-order-assignment)
- [2. What's new](#2-whats-new)
- [3. Key features, tech stack, prerequisites and compatibility](#3-key-features-tech-stack-prerequisites-and-compatibility)
  - [3.1 Why is the module useful for customers and order administrators?](#31-why-is-the-module-useful-for-customers-and-order-administrators)
  - [Key features](#key-features)
  - [Tech stack](#tech-stack)
  - [Compatibility](#compatibility)
- [7. Usage](#7-usage)
  - [Automatic assignment](#automatic-assignment)
  - [Manual Admin assignment](#manual-admin-assignment)
- [8. Configuration](#8-configuration)
- [9. Screenshots](#9-screenshots)
  - [Guest order action](#guest-order-action)
  - [Manual assignment form](#manual-assignment-form)
  - [Customer preview](#customer-preview)
  - [Successful assignment](#successful-assignment)
- [11. Documentation](#11-documentation)
- [12. License](#12-license)

## 2. What's new

Module version 1.1.2 updates the license name and copyright holder designation to MB.

## 3. Key features, tech stack, prerequisites and compatibility

### 3.1 Why is the module useful for customers and order administrators?

Customers can see purchases made before registration, and administrators can link individual orders through Magento Admin.

### Key features

- customers gain access to earlier guest orders after registration;
- automatic matching uses only the normalized email address;
- manual Admin assignment accepts an email address or customer ID;
- before confirmation, the Admin sees the matched customer's name, email, ID, and website;
- Magento Global and Per Website customer-sharing modes are respected;
- every automatic and manual assignment is recorded in Order History;
- order-row locking prevents concurrent assignment overwrites;
- automatic assignment is disabled by default and enabled by administrator choice;
- Admin features are available only to Full Access administrators.

Only `customer_id`, `customer_is_guest`, and `customer_group_id` are changed. The order email, addresses, items, prices, totals, payment, status, and customer-account data remain unchanged.

The module does not include cron, queue/consumer, or CLI retroactive assignment functionality.

### Tech stack

Magento customer and order records, Magento Admin actions and Order History.

### Compatibility

- Magento Open Source and Adobe Commerce 2.4.6–2.4.9
- PHP 8.2+ (PHP 8.x)
- Magento Admin

The module has no storefront template, CSS, or JavaScript dependencies, so it is independent of the active storefront theme and does not require a separate compatibility module.

The module has been successfully tested in a Magento staging environment with Magento Open Source 2.4.7-p3 and PHP 8.3.33.

## 7. Usage

### Automatic assignment

1. Enable **Enable Automatic Assignment**.
2. The customer creates a new account using the email address from previous guest orders.
3. Matching guest orders are automatically linked to the new account.
4. The result is recorded in Order History.

### Manual Admin assignment

1. Open a guest order under `Sales > Orders`.
2. Click **Assign to Customer**.
3. Enter the exact customer email address or numeric customer ID.
4. Click **Find Customer** and verify the displayed customer details.
5. Click **Assign Order** and confirm the operation.

Manual assignment remains available independently of the automatic-assignment setting.

## 8. Configuration

Open:

`Stores > Configuration > Sales > Guest Order Assignment`

- **Enable Automatic Assignment** — enables automatic assignment; disabled by default.
- **Restrict Matching to Customer Website** — in Global customer-sharing mode, limits automatic matching to the customer's website.

When Magento uses **Per Website** customer sharing, the same website is required for both automatic and manual assignment.

## 9. Screenshots

### Guest order action

![Assign to Customer button](docs/images/guest-order-action.png)

### Manual assignment form

![Manual assignment form](docs/images/manual-assignment-form.png)

### Customer preview

![Selected customer preview](docs/images/customer-preview.png)

### Successful assignment

![Successful guest order assignment](docs/images/assignment-success.png)

## 11. Documentation

[Module version history](CHANGELOG.md).

[How to report a security issue](SECURITY.md).

Admin actions use form-key protection where applicable and require Full Access (`Magento_Backend::all`). English and Serbian Latin interface text is available.

## 12. License

The module is distributed under the proprietary [MB Perpetual Module License](LICENSE.md). The license permits perpetual use on an unlimited number of Magento installations and domains owned or directly controlled by the same customer.

The module is currently unavailable for commercial sale.
