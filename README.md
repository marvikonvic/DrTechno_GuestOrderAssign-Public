# DrTechno_GuestOrderAssign

[![Version](https://img.shields.io/badge/version-1.1.2-0A66C2.svg)](https://github.com/marvikonvic/DrTechno_GuestOrderAssign-Public)
[![Magento](https://img.shields.io/badge/Magento-2.4.6--2.4.9-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/DrTechno_GuestOrderAssign-Public)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MB%20Perpetual%20Module%20License-6F42C1.svg)](LICENSE.md)

Magento 2 module for assigning guest orders to registered customer accounts automatically or from Admin.

[Srpski](#srpski) | [English](#english)

> **Public documentation repository:** This repository contains product documentation, screenshots, release information, and license terms only. It does not contain the Magento module source code or an installable package.

---

## Srpski

### O modulu

`DrTechno_GuestOrderAssign` povezuje postojeće guest porudžbine sa registrovanim customer nalozima. Automatski tok radi pri kreiranju novog naloga i povezuje porudžbine prema email adresi. Administrator može ručno povezati pojedinačnu guest porudžbinu unosom email adrese ili customer ID-a.

Modul je uspešno testiran u Magento staging okruženju sa Magento Open Source 2.4.7-p3 i PHP 8.3.33.

> **Status:** Modul trenutno nije ponuđen za komercijalnu prodaju.

Ovaj javni repozitorijum sadrži samo dokumentaciju, screenshots, informacije o verzijama i uslove licence. Source kod i instalacioni paket modula nisu javno objavljeni.

### Kompatibilnost

- Magento Open Source i Adobe Commerce 2.4.6–2.4.9
- PHP 8.2+ (PHP 8.x)
- Magento Admin

Budući da modul nema storefront template, CSS niti JavaScript zavisnosti, nezavisan je od aktivne storefront teme i ne zahteva poseban compatibility modul.

### Zašto koristiti ovaj modul

- kupac dobija pristup ranijim guest porudžbinama nakon registracije;
- automatski matching koristi isključivo normalizovanu email adresu;
- ručni Admin assignment prihvata email ili customer ID;
- Admin pre potvrde vidi ime, email, ID i website pronađenog kupca;
- poštuje Magento Global i Per Website customer-sharing režime;
- svaki automatski i ručni assignment ostavlja zapis u Order History;
- zaključavanje order reda sprečava paralelno prepisivanje assignmenta;
- automatski assignment je podrazumevano isključen i uključuje se po odluci administratora;
- Admin funkcije dostupne su samo Full Access administratorima.

Menjaju se samo `customer_id`, `customer_is_guest` i `customer_group_id`. Email porudžbine, adrese, stavke, cene, ukupni iznosi, plaćanje, status i podaci customer naloga ostaju nepromenjeni.

Modul nema cron, queue/consumer niti CLI retroaktivni assignment.

### Licenca

Modul se distribuira pod vlasničkom [MB trajnom licencom za modul](LICENSE.md). Licenca dozvoljava trajno korišćenje na neograničenom broju Magento instalacija i domena koji su u vlasništvu ili pod neposrednom kontrolom istog kupca.

### Dostupnost i instalacija

Modul trenutno nije dostupan za javno preuzimanje niti komercijalnu kupovinu. Ako vlasnik odobri privatnu distribuciju, ovlašćeni korisnik dobija pristup privatnom Composer paketu i odgovarajuće uputstvo za instalaciju.

### Konfiguracija

Otvorite:

`Stores > Configuration > Sales > Guest Order Assignment`

- **Enable Automatic Assignment** — uključuje automatsko povezivanje; podrazumevano je isključeno.
- **Restrict Matching to Customer Website** — u Global customer-sharing režimu ograničava automatski matching na website kupca.

Kada Magento koristi **Per Website** customer sharing, isti website je obavezan i za automatski i za ručni assignment.

### Kako se koristi

#### Automatski assignment

1. Uključite **Enable Automatic Assignment**.
2. Kupac kreira novi nalog koristeći email adresu prethodnih guest porudžbina.
3. Odgovarajuće guest porudžbine automatski se povezuju sa novim nalogom.
4. Rezultat je zabeležen u Order History.

#### Ručni Admin assignment

1. Otvorite guest porudžbinu u `Sales > Orders`.
2. Kliknite **Assign to Customer**.
3. Unesite tačan customer email ili numerički customer ID.
4. Kliknite **Find Customer** i proverite prikazane podatke.
5. Kliknite **Assign Order** i potvrdite operaciju.

Ručni assignment radi nezavisno od podešavanja automatskog assignmenta.

### Screenshots

#### Dugme na guest porudžbini

![Assign to Customer button](docs/images/guest-order-action.png)

#### Forma za ručni assignment

![Manual assignment form](docs/images/manual-assignment-form.png)

#### Pregled pronađenog kupca

![Selected customer preview](docs/images/customer-preview.png)

#### Uspešno povezana porudžbina

![Successful guest order assignment](docs/images/assignment-success.png)

---

## English

### About the module

`DrTechno_GuestOrderAssign` links existing guest orders to registered customer accounts. The automatic flow runs when a new customer account is created and matches orders by email address. An administrator can manually assign an individual guest order by entering a customer email address or customer ID.

The module has been successfully tested in a Magento staging environment with Magento Open Source 2.4.7-p3 and PHP 8.3.33.

> **Status:** The module is not currently offered for commercial sale.

This public repository contains documentation, screenshots, release information, and license terms only. The module source code and installable package are not publicly distributed.

### Compatibility

- Magento Open Source and Adobe Commerce 2.4.6–2.4.9
- PHP 8.2+ (PHP 8.x)
- Magento Admin

The module has no storefront template, CSS, or JavaScript dependencies, so it is independent of the active storefront theme and does not require a separate compatibility module.

### Why use this module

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

### Availability and installation

The module is not currently available for public download or commercial purchase. If private distribution is authorized by the owner, the authorized user receives access to the private Composer package and the corresponding installation instructions.

### Configuration

Open:

`Stores > Configuration > Sales > Guest Order Assignment`

- **Enable Automatic Assignment** — enables automatic assignment; disabled by default.
- **Restrict Matching to Customer Website** — in Global customer-sharing mode, limits automatic matching to the customer's website.

When Magento uses **Per Website** customer sharing, the same website is required for both automatic and manual assignment.

### How to use

#### Automatic assignment

1. Enable **Enable Automatic Assignment**.
2. The customer creates a new account using the email address from previous guest orders.
3. Matching guest orders are automatically linked to the new account.
4. The result is recorded in Order History.

#### Manual Admin assignment

1. Open a guest order under `Sales > Orders`.
2. Click **Assign to Customer**.
3. Enter the exact customer email address or numeric customer ID.
4. Click **Find Customer** and verify the displayed customer details.
5. Click **Assign Order** and confirm the operation.

Manual assignment remains available independently of the automatic-assignment setting.

### Screenshots

#### Guest order action

![Assign to Customer button](docs/images/guest-order-action.png)

#### Manual assignment form

![Manual assignment form](docs/images/manual-assignment-form.png)

#### Customer preview

![Selected customer preview](docs/images/customer-preview.png)

#### Successful assignment

![Successful guest order assignment](docs/images/assignment-success.png)

## Security and localization

- All Admin routes use POST/form-key protection where applicable.
- Admin access requires `Magento_Backend::all` (Full Access).
- Runtime source strings are in English.
- Serbian Latin translations are provided in `i18n/sr_Latn_RS.csv`.

## License

The module is distributed under the proprietary [MB Perpetual Module License](LICENSE.md). The license permits perpetual use on an unlimited number of Magento installations and domains owned or directly controlled by the same customer.
