# Лабораторная работа: Конфигурация безопасности коммутатора

## Цель работы
Настройка основных параметров сетевого устройства, конфигурация VLAN и реализация функций безопасности уровня 2 (port-security, DHCP snooping, PortFast, BPDU Guard).

## Топология сети
<img width="249" height="357" alt="image" src="https://github.com/user-attachments/assets/c0a9d385-cefc-4378-903a-808b94893255" />

## Таблица адресации
| Устройство | Интерфейс/VLAN | IP-адрес       | Маска подсети   |
|------------|----------------|----------------|-----------------|
| R1 | G0/0/1 | 192.168.10.1 | 255.255.255.0 |
| R1 | Loopback 0 | 10.10.1.1 | 255.255.255.0 |
| S1 | VLAN 10 | 192.168.10.201 | 255.255.255.0 |
| S2 | VLAN 10 | 192.168.10.202 | 255.255.255.0 |
| PC-A | NIC | DHCP | 255.255.255.0 |
| PC-B | NIC | DHCP | 255.255.255.0 |

## Выполнение работы

### Часть 1. Настройка основного сетевого устройства

#### 1.1 Настройка маршрутизатора R1
На R1 введены следующие команды:

```
enable
configure terminal
hostname R1
no ip domain lookup
!
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.10.201 192.168.10.202
ip dhcp relay information trust-all
!
ip dhcp pool Students
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 domain-name CCNA2.Lab-11.6.1
!
interface Loopback0
 ip address 10.10.1.1 255.255.255.0
!
interface GigabitEthernet0/0/1
 description Link to S1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
line con 0
 logging synchronous
 exec-timeout 0 0
end
```

Проверка состояния интерфейсов:

<img width="575" height="102" alt="image" src="https://github.com/user-attachments/assets/1095e091-eee4-49be-9ae8-e0e2da0d0381" />

#### 1.2 Базовая настройка коммутаторов S1 и S2
S1:
```
enable
configure terminal
hostname S1
no ip domain lookup
!
interface FastEthernet0/1
 description Link to S2
!
interface FastEthernet0/5
 description Link to R1
!
interface FastEthernet0/6
 description Link to PC-A
!
ip default-gateway 192.168.10.1
end
```

S2:
```
enable
configure terminal
hostname S2
no ip domain lookup
!
interface FastEthernet0/1
 description Link to S1
!
interface FastEthernet0/18
 description Link to PC-B
!
ip default-gateway 192.168.10.1
end
```

### Часть 2. Настройка VLAN на коммутаторах

#### 2.1 Создание VLAN 10 (Management)

На S1 и S2:
```
vlan 10
name Management
```

#### 2.2 Настройка SVI для VLAN 10

S1:
```
interface vlan 10
ip address 192.168.10.201 255.255.255.0
description Management Interface
no shutdown
```

S2:
```
interface vlan 10
ip address 192.168.10.202 255.255.255.0
description Management Interface
no shutdown
```

#### 2.3 Создание дополнительных VLAN
Native VLAN 333:
```
vlan 333
name Native
```

ParkingLot VLAN 999:
```
vlan 999
name ParkingLot
```

#### 2.4 Безопасность неиспользуемых портов
На S1 переведены в VLAN 999 и выключены порты F0/2-4, F0/7-24, G0/1-2.
```
interface range f0/2-4, f0/7-24, g0/1-2
switchport access vlan 999
shutdown
```
<img width="561" height="390" alt="image" src="https://github.com/user-attachments/assets/138b8ff5-d1e2-4e72-8ade-78e43ba5f8c0" />

На S2 аналогично для всех портов кроме F0/1 и F0/18.
```
interface range f0/2-17, f0/19-24, g0/1-2
switchport access vlan 999
shutdown
```
<img width="559" height="395" alt="image" src="https://github.com/user-attachments/assets/7959c493-3ed9-4816-9534-43365e26d36c" />


Проверка созданных VLAN:
```
show vlan brief
```
<img width="558" height="237" alt="image" src="https://github.com/user-attachments/assets/63328ffd-9df7-4f49-99cf-1aa0600ecf94" />

### Часть 3. Настройки безопасности коммутатора

#### 3.1 Реализация магистральных соединений 802.1Q

Настройка транка F0/1 на S1 и S2 с native VLAN 333 и отключением DTP:

S1 и S2:
```
interface f0/1
switchport trunk native vlan 333
switchport mode trunk
switchport nonegotiate
```

Проверка:
```
show interface trunk
```
S1:

<img width="475" height="168" alt="image" src="https://github.com/user-attachments/assets/324ca981-374a-4567-8c8b-5b42da89814c" />

S2:

<img width="468" height="166" alt="image" src="https://github.com/user-attachments/assets/5df8ee6a-e0ac-4f08-91e2-ab3d80503571" />

Убедимся, что DTP отключён:
```
show interfaces f0/1 switchport | include Negotiation
```
<img width="286" height="31" alt="image" src="https://github.com/user-attachments/assets/504743e2-ed0e-4ffa-a574-bb9ae76f309b" />

#### 3.2 Настройка портов доступа

S1:
```
interface f0/5
switchport mode access
switchport access vlan 10
!
interface f0/6
switchport mode access
switchport access vlan 10
```

S2:
```
interface f0/18
switchport mode access
switchport access vlan 10
```

#### 3.3 Документирование и реализация функций безопасности порта
Настройка port-security на S1 F0/6

С учётом ограничений Packet Tracer (не поддерживается ```aging type inactivity```), настроены доступные параметры:
```
interface f0/6
switchport port-security
switchport port-security maximum 3
switchport port-security violation restrict
switchport port-security aging time 60
```

Проверка:
```
show port-security interface f0/6
```
<img width="330" height="183" alt="image" src="https://github.com/user-attachments/assets/4957b976-d56f-4e1d-84d2-b0cd3383ba46" />

```
show port-security address
```
<img width="548" height="136" alt="image" src="https://github.com/user-attachments/assets/9bb301ee-b4e7-43e3-b122-0b7d55fd4f05" />

Настройка port-security на S2 F0/18 с sticky-обучением
```
interface f0/18
switchport port-security
switchport port-security maximum 2
switchport port-security violation protect
switchport port-security mac-address sticky
switchport port-security aging time 60
```

Проверка:
```
show port-security interface f0/6
```
<img width="333" height="184" alt="image" src="https://github.com/user-attachments/assets/325ad728-9e6b-4bda-8235-edb20afe5f0e" />

```
show port-security address
```
<img width="545" height="139" alt="image" src="https://github.com/user-attachments/assets/b0bb258b-3e68-45f5-a458-9532c9a70818" />

#### 3.4 Реализация DHCP snooping
Настройка выполнена только на S2
```
ip dhcp snooping
ip dhcp snooping vlan 10
!
interface f0/1
 ip dhcp snooping trust
!
interface f0/18
 ip dhcp snooping limit rate 5
```

Проверка:

<img width="387" height="154" alt="image" src="https://github.com/user-attachments/assets/d786f667-354d-4296-9854-672f4199893c" />

На PC-B выполняем обновление IP:
```
ipconfig /release
ipconfig /renew
```

<img width="358" height="117" alt="image" src="https://github.com/user-attachments/assets/53a51069-af7c-44b2-84ec-31558485431d" />

После успешного получения адреса проверяем привязки:
```
show ip dhcp snooping binding
```
<img width="609" height="82" alt="image" src="https://github.com/user-attachments/assets/496781ac-f016-41f6-ab9b-1a28a7010c2e" />

#### 3.5 Реализация PortFast и BPDU Guard
Включение PortFast на портах доступа:

S1:
```
interface range f0/5-6
spanning-tree portfast
```

S2:
```
interface f0/18
spanning-tree portfast
```

Включение BPDU Guard только на портах к ПК (F0/6 на S1, F0/18 на S2):

S1:
```
interface f0/6
spanning-tree bpduguard enable
```

S2:
```
interface f0/18
spanning-tree bpduguard enable
```

Проверка на S1:
```
show spanning-tree interface f0/6 detail
sh running-config
```
<img width="437" height="188" alt="image" src="https://github.com/user-attachments/assets/41de96d1-fe08-4109-9e09-91b3c2df64c3" />

<img width="422" height="168" alt="image" src="https://github.com/user-attachments/assets/71f5c735-5b77-4518-acf6-b4a6dcb79c3d" />


#### 3.6 Проверка сквозной связности
Выполнена проверка связи ping между всеми устройствами:

PC-A (192.168.10.10) → R1 (192.168.10.1), S1 (192.168.10.201), S2 (192.168.10.202), PC-B (192.168.10.11)

<img width="405" height="772" alt="image" src="https://github.com/user-attachments/assets/416fa6e3-1736-4e10-a20e-f376055143a9" />

PC-B → все устройства

<img width="402" height="771" alt="image" src="https://github.com/user-attachments/assets/7f0201e5-a793-4bad-8a69-160c2a349c56" />

### Заключение
В ходе лабораторной работы были настроены основные параметры маршрутизатора и коммутаторов, сконфигурированы VLAN, реализованы функции безопасности уровня 2: port-security, DHCP snooping, PortFast и BPDU Guard. Учтены ограничения симулятора Packet Tracer (отсутствие команды switchport port-security aging type). Все проверки выполнены, сквозная связность обеспечена.




