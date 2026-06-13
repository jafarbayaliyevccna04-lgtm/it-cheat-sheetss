# 📑 IT Cheat Sheets (Komanda Şparqalkası)

Bu qovluqda Şəbəkə inzibatçılığı və Linux sistemlərində ən çox istifadə olunan əsas komandaları toplamışam.

---

## 🌐 1. Cisco IOS Əsas Komandaları

Şəbəkə cihazlarını (Router və Switch) sazlamaq üçün istifadə olunan ilkin komandalar:

| Komanda | Nə işə yarayır? |
| :--- | :--- |
| `enable` | İstifadəçi rejimindən imtiyazlı (Privileged) rejimə keçir. |
| `configure terminal` | Qlobal konfiqurasiya rejiminə daxil olur. |
| `interface [ad]` | Müəyyən bir portun (məs: FastEthernet 0/1) içinə daxil olur. |
| `ip address [IP] [Mask]` | Porta IP ünvanı təyin edir. |
| `no shutdown` | Portu aktivləşdirir (yandırır). |
| `show ip interface brief` | Bütün portların vəziyyətini və IP-lərini qısa şəkildə göstərir. |
| `write memory` və ya `copy run start` | Edilən dəyişiklikləri cihazın yaddaşında saxlayır. |

---

## 🐧 2. Linux Terminal Əsas Komandaları

Linux və Kali Linux əməliyyat sistemində naviqasiya və idarəetmə komandaları:

| Komanda | Nə işə yarayır? |
| :--- | :--- |
| `pwd` | Hazırda hansı qovluğun (papkanın) içində olduğunu göstərir. |
| `ls` | Hazırkı qovluğun içindəki faylları siyahılayır. |
| `cd [qovluq_adı]` | Göstərilən qovluğun içinə daxil olur. |
| `mkdir [ad]` | Yeni bir qovluq yaradır. |
| `touch [fayl_adı]` | Yeni və boş bir mətn faylı yaradır. |
| `sudo su` | Sistemdə tam idarəçi (Root / Administrator) rejiminə keçir. |
| `ifconfig` və ya `ip a` | Kompyuterin şəbəkə kartlarını və IP ünvanlarını göstərir. |

---

## 🛠️ İstifadə Qaydası
Bu komandalar laboratoriya işləri zamanı cihazları sürətli şəkildə sazlamaq və yoxlamaq üçün istifadə olunur.
