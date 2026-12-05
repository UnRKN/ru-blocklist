<img width="1280" height="640" alt="Frame 1" src="https://github.com/user-attachments/assets/f43ea41f-a562-4af7-ad4d-389c2389096b" />

# Список РУ-доменов для блокировки и роутинга в VPN

Актуальный список доменов российских сервисов, сливающих информацию об использовании VPN

Будет пополняться и исправляться. Открыт к любым дополнениям, критике и пожеланиям.

**⭐ Если помогло — поделитесь репозиторием и поставьте звезду**

> *⚠️ Дисклеймер: проект создан в информационных целях. Используйте ответственно и согласно законодательству.*

- [Быстрый старт](https://github.com/UnRKN/ru-blocklist#-%D0%B1%D1%8B%D1%81%D1%82%D1%80%D1%8B%D0%B9-%D1%81%D1%82%D0%B0%D1%80%D1%82)
- [Какие есть файлы?](https://github.com/UnRKN/ru-blocklist#-%D0%BA%D0%B0%D0%BA%D0%B8%D0%B5-%D0%B5%D1%81%D1%82%D1%8C-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B)

---

# 🚀 Быстрый старт

> Вы можете просто скопировать всё содержимое из файлов .txt и вставить в Ваш роутинг / конфиг XRAY, а можете использовать файлы .dat

```bash
# ⭐ Скачать расширенный .dat (с региональными доменами типа yandex.kz)

wget https://raw.githubusercontent.com/UnRKN/ru-blocklist/refs/heads/main/ru-blocklist-extended-domain.dat
```

```bash
# Скачать базовый .dat (без региональных доменов)

wget https://raw.githubusercontent.com/UnRKN/ru-blocklist/refs/heads/main/ru-blocklist-domain.dat
```

# 📁 Какие есть файлы?

| Файлы | Набор | Доменов | Формат TXT |
| --- | --- | ---: | --- |
| `ru-blocklist.txt`, `ru-blocklist.dat` | Базовый | 1077 | `example.ru` |
| `ru-blocklist-domain.txt`, `ru-blocklist-domain.dat` | Базовый | 1077 | `domain:example.ru` |
| `ru-blocklist-ext.txt`, `ru-blocklist-ext.dat` | Расширенный | 1526 | `example.ru` |
| `ru-blocklist-extended-domain.txt`, `ru-blocklist-extended-domain.dat` | Расширенный | 1526 | `domain:example.ru` |

Файлы `.dat` содержат правила Xray GeoSite с тегом `RU`. Правило для домена также охватывает его поддомены. Расширенный набор дополнительно включает региональные домены.

## Источники пополнения доменов

5 декабря 2026 года добавили 480 правил в базовый набор и 811 в расширенный. Новые правила, уже покрытые существующим доменным суффиксом, пропущены. Из внешних GeoSite-списков взяты доменные суффиксы. Правила точного совпадения и регулярные выражения не переносились.

| Источник и ревизия | Базовый | Расширенный |
| --- | ---: | ---: |
| `v2fly/domain-list-community` · [банки](https://github.com/v2fly/domain-list-community/blob/3b638b55da25c985a89e9e00fe124030dea87eab/data/category-bank-ru), [Сбер](https://github.com/v2fly/domain-list-community/blob/3b638b55da25c985a89e9e00fe124030dea87eab/data/sberbank), [Т-Банк](https://github.com/v2fly/domain-list-community/blob/3b638b55da25c985a89e9e00fe124030dea87eab/data/tbank-ru), [госресурсы](https://github.com/v2fly/domain-list-community/blob/3b638b55da25c985a89e9e00fe124030dea87eab/data/category-gov-ru) · [лицензия MIT](LICENSE-v2fly) | 385 | 714 |
| `farestz/whitelists` · [собственные дополнения `lists/domains-custom.txt`](https://github.com/farestz/whitelists/blob/7cdff63d279ceb75fe8b10b23368e7530526ebea/lists/domains-custom.txt) | 24 | 24 |
| `kirilllavrov/RU-domain-list-for-whitelist` · [файлы отдельных сервисов в `domains/ru/`](https://github.com/kirilllavrov/RU-domain-list-for-whitelist/tree/a4b4b032ce362c65c895546e826b720aa639709c/domains/ru) | 71 | 73 |

Разница между наборами в этом обновлении — 331 дополнительное правило из списков госресурсов. HAR-захваты Дневника МЭШ, Т-Банка, Яндекс Карт и Яндекс Почты тоже сверены. Подходящие хосты из них уже покрыты списками. В `ru-brownlist` после ранее проверенной ревизии `f5330b5` новых изменений не было.

## ❤️ Полезные проекты

- [ru-brownlist](https://github.com/IvanTrifonoff/ru-brownlist) — форк с дополненными списками доменов и IP-адресами российских сервисов.
- [ru-blocklist-adguard](https://github.com/s3ths1/ru-blocklist-adguard) — версия списка для AdGuard. Для использования в AdGuard Home

## ❤️ Вклад [ru-brownlist](https://github.com/IvanTrifonoff/ru-brownlist)

[**@IvanTrifonoff**](https://github.com/IvanTrifonoff) — контрибьютор доменных списков и автор форка [ru-brownlist](https://github.com/IvanTrifonoff/ru-brownlist). Из его форка были добавлены 50 доменных правил в базовый и расширенный списки, а также 80 IP-адресов в `ru-blocklist-ip.txt`.

Исходные файлы в ревизии [`f5330b5`](https://github.com/IvanTrifonoff/ru-brownlist/commit/f5330b592be980d891a42a0cf2d1e4ddd12170dc): [домены](https://github.com/IvanTrifonoff/ru-brownlist/blob/f5330b592be980d891a42a0cf2d1e4ddd12170dc/ru-brownlist-domain.txt) и [IP-адреса](https://github.com/IvanTrifonoff/ru-brownlist/blob/f5330b592be980d891a42a0cf2d1e4ddd12170dc/ru-brownlist-ip.txt).

## IP-адреса для маршрутизации

[`ru-blocklist-ip.txt`](ru-blocklist-ip.txt) содержит 91 уникальный публичный адрес (89 IPv4 и 2 IPv6). В файле по одному адресу на строку. Адреса можно использовать в поле `ip` правил маршрутизации Xray.

- **80 адресов** (78 IPv4 и 2 IPv6) взяты из [ru-brownlist Ивана Трифонова, ревизия `f5330b5`](https://github.com/IvanTrifonoff/ru-brownlist/blob/f5330b592be980d891a42a0cf2d1e4ddd12170dc/ru-brownlist-ip.txt). Сведения о провайдерах и пометки о проверке доступны в исходном списке.
- **11 IPv4-адресов** получены 5 декабря 2026 года из записей `A` доменов, уже входящих в ru-blocklist. Каждый адрес присутствовал в ответах обоих резолверов DNS-over-HTTPS, [Google Public DNS](https://dns.google/) и [Cloudflare](https://cloudflare-dns.com/). DNS-ответы могут меняться со временем и отличаться в разных сетях.

| Домен | Добавленные IPv4-адреса |
| --- | --- |
| `mos.ru` | `94.79.51.135` |
| `mosreg.ru` | `185.169.155.145` |
| `nalog.gov.ru` | `195.208.66.236` |
| `pochta.ru` | `212.164.140.129`, `212.164.140.151`, `212.164.140.153` |
| `sberbank.ru` | `84.252.149.206` |
| `tbank.ru` | `132.243.177.54` |
| `tinkoff.ru` | `178.130.128.27` |
| `vtb.ru` | `195.242.82.13`, `195.242.83.13` |

<div align="center">
created by UnRKN, Grok, Claude & Codex with ❤️
<div>
