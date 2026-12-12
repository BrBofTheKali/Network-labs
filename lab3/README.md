# 🏢 Enterprise Network Design — Корпоративная сетевая инфраструктура

Учебно-проектная работа по проектированию и реализации отказоустойчивой сетевой инфраструктуры предприятия из двух филиалов.

> **Статус:** завершен

---

## 🛠 Стек технологий

| Категория | Технологии |
|---|---|
| **Маршрутизация** | IS-IS (L1/L1-L2), BGP (eBGP, ECMP, PBR), Static Routing |
| **Коммутация** | VLAN (802.1Q, QinQ), LACP, VRF, DHCP Relay, SLAAC |
| **Безопасность** | GRE over IPsec (IKEv2, ESP), 802.1X, FreeRADIUS, DHCP Snooping, AAA, ACL, SSH key-only |
| **QoS** | DSCP, CIR/PIR, Tree Queues (MikroTik Mangle), Class-map / Scheduler (EcoRouter) |
| **Отказоустойчивость** | BFD, Dual-WAN, резервирование провайдеров |
| **Удалённый доступ** | Bastion-хост (Jump Server) на базе **Tailscale** + Subnet Routers |
| **Серверная инфраструктура** | Debian 13, FreeIPA, Kerberos, TrueNAS (NFS), FreeRADIUS, Docker |
| **Адресация** | Dual-stack: IPv4 (RFC 1918) + IPv6 ULA (RFC 4193), публичные — RFC 5737 |
| **Оборудование** | Cisco, MikroTik (RouterOS v7), Huawei, EcoRouter (EcoRouterOS), ZyXeel |

---

## 🏗 Архитектура сети

### Топология
- **Два филиала**, соединённых защищённым туннелем **GRE over IPsec (IKEv2, ESP)** по публичным адресам на loopback.
- Внутри каждого офиса — трёхуровневая иерархия: **Access → Core (L3) → Edge**.
- Агрегация каналов между Core и Edge через **LACP** (до 2 Гбит/с) в 1 офисе.
- **Dual-WAN**: два провайдера с резервированием через BGP + BFD.
- **Настройка** приоритетного маршрута к 1 провайдеру.

### Сегментация (VRF)
Для изоляции трафика используются три независимые таблицы маршрутизации:
- **Global VRF** — основной корпоративный трафик (инженеры, администрация, тестирование, серверная).
- **MGMT VRF** — управление сетевыми устройствами (изолирован, без выхода в интернет, доступ только через Bastion).
- **Wi-Fi VRF** — гостевой Wi-Fi (изолирован, выход в интернет только через основного провайдера).

### Межофисная связность
- **MGMT-сегмент** соединяется через **L3 VPN от провайдера** (отдельные VLAN 55/65 и 66/75).
- **Основной трафик** — через собственный GRE over IPsec туннель с IS-IS внутри.
- **Wi-Fi** — без межофисной связности по архитектуре.

---

## 🔐 Безопасность и удалённый доступ (Bastion)

Одна из ключевых архитектурных решений проекта — **Bastion-хост (Jump Server)**:

- Все сетевые устройства (Cisco, MikroTik, Huawei, EcoRouter) доступны по SSH **только** через Bastion.
- Доступ к `MGMT`-подсетям с рядовых рабочих станций **невозможен**.
- Аутентификация — **централизованная через FreeRADIUS + FreeIPA**, локальные учётки только как fallback.
- Вход — **исключительно по SSH-ключам**, парольная аутентификация и root-login отключены.
- Вместо сложной настройки firewall и ACL для удалённого администратора используется **Tailscale** с функцией **Subnet Routers** — это даёт безопасный доступ к внутренним подсетям без проброса портов наружу.
- На коммутаторах Cisco включён **DHCP Snooping** для защиты от подмены DHCP-сервера.
- На портах доступа — **802.1X** (EAP-MD5)

---

## 📦 Оборудование

| Устройство | Модель | Роль |
|---|---|---|
| Access-свитчи | Cisco Catalyst 2960X-24PD-L / 2960X-48LPS-L | L2, 802.1X, DHCP Snooping |
| Core (офис 1) | MikroTik CRS112-8P-4S-IN | L3-коммутация, VLAN, IS-IS, QoS (Mangle) |
| Core (офис 2) | Huawei AR6140-16G4XG | L3-маршрутизация, IS-IS, VRF |
| Edge (оба офиса) | EcoRouter ER-406 | BGP, GRE over IPsec, BFD, PBR, QoS |
| Сервер | Dell PowerEdge R640 | FreeIPA, FreeRADIUS, DHCP |
| NAS | TerraMaster T12-423 | Файловое хранилище, NFS, интеграция с FreeIPA |

---

## 🌐 IP-адресация

**IPv4** построен на базе `10.0.0.0/8`:
- 2-й октет — номер офиса (`1` или `2`)
- 3-й октет — номер VLAN
- 4-й октет — адрес хоста
- P2P-линки: `10.255.255.0/31` (офис 1), `10.254.254.0/31` (офис 2), `10.250.250.0/31` (туннель)
- Публичные интерфейсы — из RFC 5737 (`203.0.113.0/24`)

**IPv6** — ULA-адреса `fd7a:bbaa:4c85::/48` с 16-битной нарезкой на подсети (65536 сегментов).

---

## 📂 Структура репозитория  

📂 Структура репозитория  
├── 📄 [README.md](lab3/README.MD)                            # Этот файл  
├── 📁 [docs/](lab3/docs)  
│   └── 📄 [CoursePJ.pdf](lab3/docs/CoursePJ.pdf)             # Файл с подробным ходом настройки с нуля  
├── 📁 [configs/](lab3/configs)                               # Листинг всех конфигов  
│   ├── 📁 [cisco/](lab3/configs/cisco)                       # Access-свитчи  
│   ├── 📁 [mikrotik/](lab3/configs/mikrotik)                 # Core: Bridge, VLAN, IS-IS, Mangle (QoS)  
│   ├── 📁 [huawei/](lab3/configs/huawei)                     # Core: VRF, IS-IS  
│   ├── 📁 [ecorouter/](lab3/configs/ecorouter)               # Edge: BGP, GRE over IPsec, BFD, PBR, QoS  
│   ├── 📁 [bastion/](lab3/configs/bastion)                   # Tailscale, SSH key-only, Subnet Routers  
│   └── 📁 [server/](lab3/configs/server)                     # FreeIPA, FreeRADIUS, DHCP, TrueNAS  
└── 📁 [diagrams/](lab3/configs/diagrams)  
    └── 🖼️ [L1_topology.png](lab3/diagrams/L1_topology.png)   # L1-схема предприятия    


