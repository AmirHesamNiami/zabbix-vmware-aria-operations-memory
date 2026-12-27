# دریافت مصرف دقیق مموری ماشین‌های مجازی از VMware Aria Operations در زبیکس

[![Zabbix](https://img.shields.io/badge/Zabbix-7.0%20%7C%207.x%20%7C%208.0-red.svg)](https://www.zabbix.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

> 🇬🇧 **English Documentation:** [README.md](./README.md)

یک تمپلیت سبک و **بدون نیاز به Agent یا اسکریپت خارجی** برای زبیکس که مصرف واقعی مموری ماشین‌های مجازی (معادل `htop` در لینوکس و بخش **In Use** در Task Manager ویندوز) را مستقیماً از REST API سرویس **VMware Aria Operations (vROps)** می‌خواند.

> 📊 **داشبورد گرافانای مکمل:** این ریپازیتوری پیش‌نیاز نسخه **Better** در [`grafana-zabbix-vcenter-folder-dashboard`](https://github.com/AmirHesamNiami/grafana-zabbix-vcenter-folder-dashboard) است.


![دریافت مصرف دقیق مموری ماشین‌های مجازی از VMware Aria Operations در زبیکس](./docs/images/banner.jpg)

---

## چرا Aria Operations به جای متریک پیش‌فرض vCenter؟

متریک‌های پیش‌فرض vCenter در تمپلیت `VMware Guest` دقیقاً با مصرف داخل سیستم‌عامل یکی نیستند:
- **`Guest memory usage` (Active Memory):** فقط حافظه‌ای را نشان می‌دهد که در ~۲۰ ثانیه اخیر لمس شده است (معمولاً خیلی کمتر از عدد واقعی).
- **`Host memory usage` (Consumed Memory):** شامل Page Cache سیستم‌عامل نیز می‌شود (معمولاً خیلی بیشتر از عدد واقعی).

**Aria Operations** متریک `guest|mem.needed_latest` را از طریق VMware Tools جمع‌آوری می‌کند که دقیقاً معادل مصرف واقعی مموری (`htop` / Task Manager) است.

---

## آیتم‌های تمپلیت

| نام آیتم | کلید زبیکس (Key) | نوع | واحد |
| :--- | :--- | :--- | :--- |
| **Aria Memory Raw** | `aria.vm.memory.raw[{$VMWARE.VM.UUID}]` | Script (Master) | JSON |
| **Used Memory In GB** | `aria.vm.memory.needed-htop[{$VMWARE.VM.UUID}]` | Dependent | `B` |
| **Used Memory In Percent** | `aria.vm.memory.used.percent[{$VMWARE.VM.UUID}]` | Dependent | `%` |

- توکن احراز هویت در هر اجرا دریافت و در بلاک `finally` به‌صورت خودکار Release می‌شود تا سشن باز باقی نماند.

---

## نحوه نصب و راه‌اندازی

1. فایل [`zabbix/zbx-template-aria-operations-vm-memory.yaml`](./zabbix/zbx-template-aria-operations-vm-memory.yaml) را در زبیکس ایمپورت کنید (**Data collection → Templates → Import**).
2. چهار ماکروی زیر را (در سطح Global یا روی تمپلیت) مقداردهی کنید:
   - `{$ARIA.URL}`: آدرس سرور Aria Operations (مثلاً `https://aria-ops.example.com`)
   - `{$ARIA.USER}`: نام کاربری Read-Only
   - `{$ARIA.PASS}`: رمز عبور (نوع Secret Text)
   - `{$ARIA.AUTH}`: منبع احراز هویت (مثلاً `Local` یا نام AD/LDAP)
3. تمپلیت **`VMware Aria Operations VM Memory Add-on`** را به تمپلیت `VMware Guest` (یا Host Prototype مربوط به VMware VM discovery) لینک کنید.

---

## لایسنس و سازنده

منتشر شده تحت لایسنس **MIT** ([LICENSE](./LICENSE)).
**سازنده:** [AmirhesamNiami](https://github.com/AmirHesamNiami)
