# DrTechno Guest Order Assignment

![DrTechno Guest Order Assign - Povežite porudžbine gostiju sa Magento 2 nalozima](docs/images/readme-banner-sr.png)

[![Version](https://img.shields.io/badge/version-1.1.2-0A66C2.svg)](https://github.com/marvikonvic/DrTechno_GuestOrderAssign-Public)
[![Magento](https://img.shields.io/badge/Magento-2.4.6--2.4.9-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/DrTechno_GuestOrderAssign-Public)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MB%20Perpetual%20Module%20License-6F42C1.svg)](LICENSE.md)

**Srpski** · [English](README.md)

`DrTechno_GuestOrderAssign` povezuje postojeće guest porudžbine sa registrovanim customer nalozima. Automatski tok radi pri kreiranju novog naloga i povezuje porudžbine prema email adresi. Administrator može ručno povezati pojedinačnu guest porudžbinu unosom email adrese ili customer ID-a.

Javna dokumentacija i snimci ekrana modula.

## Sadržaj

- [1. O modulu](#drtechno-guest-order-assignment)
- [2. Šta je novo](#2-šta-je-novo)
- [3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost](#3-ključne-funkcije-tehnologije-preduslovi-i-kompatibilnost)
  - [3.1 Zašto je modul koristan za kupce i administratore porudžbina?](#31-zašto-je-modul-koristan-za-kupce-i-administratore-porudžbina)
  - [Ključne funkcije](#ključne-funkcije)
  - [Tehnologije](#tehnologije)
  - [Kompatibilnost](#kompatibilnost)
- [7. Upotreba](#7-upotreba)
  - [Automatski assignment](#automatski-assignment)
  - [Ručni Admin assignment](#ručni-admin-assignment)
- [8. Konfiguracija](#8-konfiguracija)
- [9. Snimci ekrana](#9-snimci-ekrana)
  - [Dugme na guest porudžbini](#dugme-na-guest-porudžbini)
  - [Forma za ručni assignment](#forma-za-ručni-assignment)
  - [Pregled pronađenog kupca](#pregled-pronađenog-kupca)
  - [Uspešno povezana porudžbina](#uspešno-povezana-porudžbina)
- [11. Dokumentacija](#11-dokumentacija)
- [12. Licenca](#12-licenca)

## 2. Šta je novo

Verzija modula 1.1.2 menja naziv licence i oznaku nosioca autorskih prava u MB.

## 3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost

### 3.1 Zašto je modul koristan za kupce i administratore porudžbina?

Kupci mogu da vide kupovine pre registracije, a administratori mogu da povežu pojedinačne porudžbine kroz Magento Admin.

### Ključne funkcije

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

### Tehnologije

Magento evidencija kupaca i porudžbina, Admin akcije i Order History.

### Kompatibilnost

- Magento Open Source i Adobe Commerce 2.4.6–2.4.9
- PHP 8.2+ (PHP 8.x)
- Magento Admin

Budući da modul nema storefront template, CSS niti JavaScript zavisnosti, nezavisan je od aktivne storefront teme i ne zahteva poseban compatibility modul.

Modul je uspešno testiran u Magento staging okruženju sa Magento Open Source 2.4.7-p3 i PHP 8.3.33.

## 7. Upotreba

### Automatski assignment

1. Uključite **Enable Automatic Assignment**.
2. Kupac kreira novi nalog koristeći email adresu prethodnih guest porudžbina.
3. Odgovarajuće guest porudžbine automatski se povezuju sa novim nalogom.
4. Rezultat je zabeležen u Order History.

### Ručni Admin assignment

1. Otvorite guest porudžbinu u `Sales > Orders`.
2. Kliknite **Assign to Customer**.
3. Unesite tačan customer email ili numerički customer ID.
4. Kliknite **Find Customer** i proverite prikazane podatke.
5. Kliknite **Assign Order** i potvrdite operaciju.

Ručni assignment radi nezavisno od podešavanja automatskog assignmenta.

## 8. Konfiguracija

Otvorite:

`Stores > Configuration > Sales > Guest Order Assignment`

- **Enable Automatic Assignment** — uključuje automatsko povezivanje; podrazumevano je isključeno.
- **Restrict Matching to Customer Website** — u Global customer-sharing režimu ograničava automatski matching na website kupca.

Kada Magento koristi **Per Website** customer sharing, isti website je obavezan i za automatski i za ručni assignment.

## 9. Snimci ekrana

### Dugme na guest porudžbini

![Assign to Customer button](docs/images/guest-order-action.png)

### Forma za ručni assignment

![Manual assignment form](docs/images/manual-assignment-form.png)

### Pregled pronađenog kupca

![Selected customer preview](docs/images/customer-preview.png)

### Uspešno povezana porudžbina

![Successful guest order assignment](docs/images/assignment-success.png)

## 11. Dokumentacija

[Istorija verzija modula](CHANGELOG.md).

[Prijava bezbednosnog problema](SECURITY.md).

Admin akcije koriste zaštitu ključem formulara tamo gde je primenljiva i zahtevaju Full Access (`Magento_Backend::all`). Dostupni su engleski i srpski latinični tekstovi interfejsa.

## 12. Licenca

Modul se distribuira pod vlasničkom [MB trajnom licencom za modul](LICENSE.md). Licenca dozvoljava trajno korišćenje na neograničenom broju Magento instalacija i domena koji su u vlasništvu ili pod neposrednom kontrolom istog kupca.

Modul trenutno nije ponuđen za komercijalnu prodaju.
