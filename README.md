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

## Использование файлов .dat :// Скачивание

### Рекомендуемый способ: Использование .dat файлов

#### Скачивание:

```bash
# Базовый (без региональных доменов)

wget https://raw.githubusercontent.com/UnRKN/ru-blocklist/refs/heads/main/ru-blocklist-domain.dat

# ⭐ Расширенный (с региональными доменами)

wget https://raw.githubusercontent.com/UnRKN/ru-blocklist/refs/heads/main/ru-blocklist-extended-domain.dat
```

### ⚙️ Пример использования (в конфиге XRAY)

#### Пример 1:

Используйте формат `ext:file://` с файлами `.dat` в формате geosite:

```json
{
  "routing": {
    "rules": [
      {
        "type": "field",
        "domain": ["ext:file:///etc/xray/ru-blocklist-extended-domain.dat:RU"],
        "outboundTag": "block"
      }
    ]
  }
}
```

#### Пример 2 (в данном примере файл был скопирован прямо в /root/)

```json
  "routing": {
    "rules": [
      {
        "type": "field",
        "domain": [
          "ext:ru-blocklist-extended-domain.dat:RU"
        ],
        "outboundTag": "BLOCK"
      }
    ]
  }
```

**Формат:** `ext:файл:тег`

- `ext:` — префикс (всегда в нижнем регистре)
- `файл` — путь к .dat файлу в директории ресурсов
- `тег` — название тега в файле – `RU`

> Файл хранится в каталоге ресурсов XRay, обычно `/etc/xray/` на Linux или `C:\Program Files\xray\` на Windows.

# 📁 Какие есть файлы?

| Файлы | Набор | Доменов | Формат TXT |
| --- | --- | ---: | --- |
| `ru-blocklist.txt`, `ru-blocklist.dat` | Базовый | 597 | `example.ru` |
| `ru-blocklist-domain.txt`, `ru-blocklist-domain.dat` | Базовый | 597 | `domain:example.ru` |
| `ru-blocklist-ext.txt`, `ru-blocklist-ext.dat` | Расширенный | 715 | `example.ru` |
| `ru-blocklist-extended-domain.txt`, `ru-blocklist-extended-domain.dat` | Расширенный | 715 | `domain:example.ru` |

Файлы `.dat` содержат правила Xray GeoSite с тегом `RU`. Правило для домена также охватывает его поддомены. Расширенный набор дополнительно включает региональные домены.

Обновление от 5 декабря 2026 года добавило **67 новых доменных имён** из сетевых запросов Дневника МЭШ, Т-Банка, Яндекс Карт и Яндекс Почты. В списки входят хосты API, CDN и сторонних служб, которые встречались в записях. IP-адреса и адреса без доменной зоны исключены.

## Проекты на основе ru-blocklist

- [ru-brownlist](https://github.com/IvanTrifonoff/ru-brownlist) — форк со списками доменов и IP-адресов российских сервисов.
- [ru-blocklist-adguard](https://github.com/s3ths1/ru-blocklist-adguard) — версия списка для AdGuard.

## Вклад из ru-brownlist

[**@IvanTrifonoff**](https://github.com/IvanTrifonoff) — контрибьютор доменных списков и автор форка [ru-brownlist](https://github.com/IvanTrifonoff/ru-brownlist). Сверка с его форком добавила 50 доменных правил в базовый и расширенный списки.

Исходные файлы в ревизии [`f5330b5`](https://github.com/IvanTrifonoff/ru-brownlist/commit/f5330b592be980d891a42a0cf2d1e4ddd12170dc): [домены](https://github.com/IvanTrifonoff/ru-brownlist/blob/f5330b592be980d891a42a0cf2d1e4ddd12170dc/ru-brownlist-domain.txt) и [IP-адреса](https://github.com/IvanTrifonoff/ru-brownlist/blob/f5330b592be980d891a42a0cf2d1e4ddd12170dc/ru-brownlist-ip.txt).

[`ru-blocklist-ip.txt`](ru-blocklist-ip.txt) содержит 80 уникальных публичных IP-адресов из списка Ивана Трифонова (78 IPv4 и 2 IPv6). В файле по одному адресу на строку. Адреса можно использовать в поле `ip` правил маршрутизации Xray. Сведения о провайдерах и пометки о проверке доступны в исходном списке.

<div align="center">
created by UnRKN, Grok, Claude & Codex with ❤️
<div>
