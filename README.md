# sysmon-config

![License](https://img.shields.io/github/license/svetlyobg/sysmon-config)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/sysmon-config)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/sysmon-config)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/sysmon-config)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/sysmon-config)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/sysmon-config)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Шаблон за конфигурация на **Microsoft Sysinternals Sysmon** ([`sysmonconfig-export.xml`](sysmonconfig-export.xml)) с високосигнално регистриране на събития и подробни коментари за лесна персонализация. Форк на [`SwiftOnSecurity/sysmon-config`](https://github.com/SwiftOnSecurity/sysmon-config) (изходна версия `74`, схема `4.50`).

### Какво прави

Конфигурацията служи като отправна точка за наблюдение на системни промени в Windows чрез Sysmon, като филтрира рутинния шум директно на клиента и запазва важните за разследване на инциденти събития.

### Възможности

- **Хеширане и проверка на подписи:** изчислява `MD5`, `SHA256` и `IMPHASH` (`<HashAlgorithms>md5,sha256,IMPHASH</HashAlgorithms>`) и проверява за отнети сертификати на драйвери (`<CheckRevocation/>`).
- **Мониторинг на процеси (Event ID 1, 5, 8):** регистрира стартиране на процеси (с изключен системен шум), прекратяване на процеси от `C:\Users` и устройства/VSC, както и създаване на отдалечени нишки (`CreateRemoteThread`).
- **Файлова система и ADS (Event ID 2, 11, 15):** засича timestomping, създаване на изпълними файлове, скриптове, макроси, драйвери, задачи в Startup/Tasks/WMI и NTFS Alternate Data Streams.
- **Мрежа и DNS (Event ID 3, 22):** проследява мрежови връзки от потребителски и временни папки, LOLBAS/Windows инструменти, подозрителни портове (SSH, RDP, VNC, прокси, Tor, Metasploit `4444`) и DNS заявки (с изключения за Microsoft, CDN, реклами и OCSP).
- **Драйвери, регистър, named pipes и WMI (Event ID 6, 12–14, 17–18, 19–21):** следи зареждане на неподписани/трети драйвери, ключове за автостартиране, услуги, RDP, COM/CLSID, опити за манипулиране на Windows Defender/UAC/Firewall/IFEO, известни named pipes (вкл. Cobalt Strike) и постоянна WMI персистентност.
- **Изключени или коментирани по подразбиране:** Event ID `7` (`ImageLoad`), `9` (`RawAccessRead`) и `10` (`ProcessAccess`) са изключени заради натоварване; Event ID `23` (`FileDelete`), `24` (`ClipboardChange`) и `25` (`ProcessTampering`) са включени като коментирани примери.

### Структура на хранилището

```text
sysmon-config/
├── .gitignore               # Игнорирани бинарни файлове, резервни копия и логове
├── CLAUDE.md                # Насоки за редактиране и валидиране на XML конфигурацията
├── LICENSE                  # Лиценз Creative Commons Attribution 4.0 International
├── README.md                # Документация на български и английски
└── sysmonconfig-export.xml  # Конфигурация за Sysmon (схема 4.50, версия 74)
```

### Изисквания

- Windows с администраторски права.
- **Sysmon версия 13 или по-нова** ([Microsoft Sysinternals](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)).
- Текстов редактор с поддръжка на UNIX (`LF`) нови редове и XML подсветка (напр. [Notepad++](https://notepad-plus-plus.org/) или VS Code) — вграденият Notepad не се препоръчва.

### Употреба

Изпълнете командите с **администраторски права**:

```cmd
:: Инсталиране на Sysmon с конфигурацията
sysmon.exe -accepteula -i sysmonconfig-export.xml

:: Обновяване на вече инсталирана конфигурация
sysmon.exe -c sysmonconfig-export.xml

:: Деинсталиране на Sysmon
sysmon.exe -u
```

#### Параметри на `sysmon.exe`

| Параметър | Описание |
| --- | --- |
| `-accepteula` | Приема лицензионното споразумение на Sysinternals без интерактивен прозорец. |
| `-i <файл>` | Инсталира услугата Sysmon и прилага посочения XML конфигурационен файл. |
| `-c <файл>` | Обновява конфигурацията на вече инсталиран Sysmon (генерира Event ID 16 при промяна на хеша). |
| `-u` | Деинсталира услугата и драйвера на Sysmon. |
| `-u force` | Принудително почистване при проблеми с вторична или блокирала инсталация. |
| `-?` | Показва вградената справка за параметрите и конфигурацията на Sysmon. |

### Предупреждения и персонализация

- **Адаптиране към средата:** тествайте и прегледайте логовете преди масово внедряване. Почти винаги е необходимо да добавите изключения за антивирусния си софтуер.
- **Системни инсталации:** конфигурацията очаква приложения като Chrome и OneDrive да са инсталирани системно (per-machine), а не в `C:\Users`, за да не генерират излишен шум.
- **DNS логове (Event ID 22):** активирани са по подразбиране и генерират голям обем събития. Можете да премахнете секцията `DnsQuery` или да скриете събитията в Event Viewer с филтър `-22`.
- **Лични и чувствителни данни в логовете:** събитията в `Microsoft-Windows-Sysmon/Operational` съдържат командни редове, файлови пътища, потребителски имена и DNS заявки. Преглеждайте и анонимизирайте експортираните логове (`.evtx`) преди споделяне.
- **Допълнение, не заместител:** Sysmon допълва стандартните Windows Event логове (като удостоверяване и одит) и не замества антивирус или HIDS решение.
- **Ограничения на XML синтаксиса:** знакът `&` трябва да се изписва като `&amp;`; Sysmon не поддържа wildcards (`*`) и регулярни изрази (RegEx).

### Полезни ресурси

- [`sysmon-modular`](https://github.com/olafhartong/sysmon-modular) от `@olafhartong` — модулен подход и разширение за Sysmon.
- [MalwareArchaeology Logging Cheat Sheets](https://www.malwarearchaeology.com/cheat-sheets) — насоки за настройка на Windows одита.
- [Windows Event Forwarding (WEF)](https://aka.ms/WEF) — централизирано събиране на Sysmon логове.

### Лиценз и авторство

Базирано на [`SwiftOnSecurity/sysmon-config`](https://github.com/SwiftOnSecurity/sysmon-config). Разпространява се под лиценз **Creative Commons Attribution 4.0 International (CC BY 4.0)** — вижте [`LICENSE`](LICENSE).

---

## English

A **Microsoft Sysinternals Sysmon** configuration file template ([`sysmonconfig-export.xml`](sysmonconfig-export.xml)) with high-signal default event tracing and inline comments for straightforward customization. Forked from [`SwiftOnSecurity/sysmon-config`](https://github.com/SwiftOnSecurity/sysmon-config) (source version `74`, schema `4.50`).

### What It Does

This configuration provides a self-contained starting point for Windows system change monitoring with Sysmon, front-loading noise reduction on the endpoint so anomalous activity stands out quickly during incident investigation.

### Features

- **Hashing & revocation checks:** Computes `MD5`, `SHA256`, and `IMPHASH` (`<HashAlgorithms>md5,sha256,IMPHASH</HashAlgorithms>`) and checks driver certificates for revocation (`<CheckRevocation/>`).
- **Process monitoring (Event IDs 1, 5, 8):** Logs process creation (excluding routine OS/app noise), process termination for `C:\Users` and device/VSC paths, and remote thread injection (`CreateRemoteThread`).
- **Filesystem & ADS (Event IDs 2, 11, 15):** Tracks timestomping, creation of executables, scripts, macros, drivers, Startup/Tasks/WMI persistence artifacts, and NTFS Alternate Data Streams.
- **Network & DNS (Event IDs 3, 22):** Monitors outbound connections from user/temp directories, LOLBAS/Windows utilities, suspicious ports (SSH, RDP, VNC, proxy, Tor, Metasploit `4444`), and DNS queries (with Microsoft, CDN, ad, and OCSP exclusions).
- **Drivers, registry, named pipes & WMI (Event IDs 6, 12–14, 17–18, 19–21):** Captures non-Microsoft/Intel kernel drivers, autoruns, services, RDP, COM/CLSID hijacking, Defender/UAC/Firewall/IFEO tampering, known malicious/RCE named pipes (including Cobalt Strike), and permanent WMI persistence.
- **Disabled or commented-out by default:** Event IDs `7` (`ImageLoad`), `9` (`RawAccessRead`), and `10` (`ProcessAccess`) are disabled due to system load; Event IDs `23` (`FileDelete`), `24` (`ClipboardChange`), and `25` (`ProcessTampering`) are included as commented examples.

### Repository Structure

```text
sysmon-config/
├── .gitignore               # Ignored binaries, backups, and exported log files
├── CLAUDE.md                # Guidelines for editing and validating the XML config
├── LICENSE                  # Creative Commons Attribution 4.0 International license
├── README.md                # Bilingual documentation (Bulgarian and English)
└── sysmonconfig-export.xml  # Sysmon configuration file (schema 4.50, version 74)
```

### Requirements

- Windows with Administrator privileges.
- **Sysmon version 13 or higher** ([Microsoft Sysinternals](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)).
- An editor that supports UNIX (`LF`) newlines and XML syntax highlighting (such as [Notepad++](https://notepad-plus-plus.org/) or VS Code) — built-in `notepad.exe` is not recommended.

### Usage

Run from an **elevated (Administrator)** command prompt:

```cmd
:: Install Sysmon with this configuration
sysmon.exe -accepteula -i sysmonconfig-export.xml

:: Update an existing Sysmon configuration
sysmon.exe -c sysmonconfig-export.xml

:: Uninstall Sysmon
sysmon.exe -u
```

#### `sysmon.exe` Parameters

| Parameter | Description |
| --- | --- |
| `-accepteula` | Accepts the Sysinternals EULA without an interactive prompt. |
| `-i <file>` | Installs the Sysmon service and loads the specified XML configuration file. |
| `-c <file>` | Updates the active Sysmon configuration (logs Event ID 16 when the config hash changes). |
| `-u` | Uninstalls the Sysmon service and driver. |
| `-u force` | Forces cleanup when removing a stuck or duplicate Sysmon instance. |
| `-?` | Displays Sysmon's built-in CLI and configuration reference. |

### Caveats & Customization

- **Tune for your environment:** Deploy on test machines and observe log volume before rolling out widely. You will typically need to exclude your antivirus software to avoid noisy logs.
- **Per-machine installs:** Designed for system-wide installations of software such as Chrome and OneDrive rather than `C:\Users` user-profile installs.
- **DNS logging (Event ID 22):** Enabled by default and can be very noisy. Remove the `DnsQuery` section if not needed, or filter it out in Event Viewer using `-22`.
- **Sensitive data in logs:** Events in `Microsoft-Windows-Sysmon/Operational` capture command lines, file paths, usernames, and DNS queries. Review and sanitize exported logs (`.evtx`) before sharing.
- **Complement, not replacement:** Sysmon complements native Windows Event Logs (such as authentication auditing) and is not a whitelist solution or HIDS.
- **XML syntax limits:** Escape `&` as `&amp;`; Sysmon matches values literally and does not support wildcards (`*`) or RegEx.

### Additional Resources

- [`sysmon-modular`](https://github.com/olafhartong/sysmon-modular) by `@olafhartong` — modular, more exhaustive Sysmon configuration framework.
- [MalwareArchaeology Logging Cheat Sheets](https://www.malwarearchaeology.com/cheat-sheets) — guidance on native Windows audit logging.
- [Windows Event Forwarding (WEF)](https://aka.ms/WEF) — centralized collection for Sysmon logs.

### License & Attribution

Forked from [`SwiftOnSecurity/sysmon-config`](https://github.com/SwiftOnSecurity/sysmon-config). Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [`LICENSE`](LICENSE).
