<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# مجاميع تحقق

**مجاميع التحقق CRC-32 وCRC-64 وأدلر-32**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تكشف مجاميع التحقق التلف العارض للبيانات في التخزين أو النقل. وتحسب الثلاثة على بيانات في الذاكرة، ويحسب CRC أيضا على بيانات تصل قطعة بعد قطعة.

## الميزات

- CRC-32 المستعمل في زيب وجي زيب وPNG
- CRC-64 المستعمل في إكس زد
- أدلر-32 المستعمل في صيغة zlib (RFC 1950)
- تحديث تدريجي لـ CRC-32 وCRC-64

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add checksum
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `مجاميع_تحقق` | `checksum` | المجاميع الثلاثة |

## ملاحظات

- لا يحمي مجموع التحقق من التغيير المتعمد. ولذلك استعمل دالة تجزئة من `crypto`.

## الترخيص

[MIT](LICENSE)

</div>
