# pfSense ile Üç Bölgeli Kurumsal Ağ Tasarımı ve Güvenlik Mimarisi

Bu proje, açık kaynaklı **pfSense CE 2.9.2** güvenlik duvarı merkez alınarak VMware Workstation üzerinde kurgulanmış **WAN / LAN / DMZ** üç bölgeli izole kurumsal ağ mimarisini, NAT yapılandırmalarını, durumlu (stateful) güvenlik duvarı kurallarını ve doğrulama testlerini içermektedir.

## Ağ Topolojisi ve IP Planı

| Bölge (Zone) | VMware Ağı | Alt Ağ (Subnet) | pfSense Arayüzü | Bağlı Cihaz / Rol | IP Adresi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN** | `VMnet8 (NAT)` | `192.168.111.0/24` | `em0` (`192.168.111.135`) | Kali Linux (Dış Test) | `192.168.111.132` |
| **LAN** | `VMnet2 (Host-only)` | `192.168.10.0/24` | `em1` (`192.168.10.1`) | Clone Kali (`LAN-Client`) | `192.168.10.50` (DHCP) |
| **DMZ** | `VMnet3 (Host-only)` | `172.16.10.0/24` | `em2` (`172.16.10.1`) | Ubuntu Server (`dmzweb`) | `172.16.10.10` (DHCP Static Mapping) |

## Bölge ve Akış Matrisi

| Kaynak Bölge | Hedef Bölge | Protokol / Port | Eylem (Action) | Güvenlik Gerekçesi |
| :--- | :--- | :--- | :--- | :--- |
| **WAN** | **DMZ** (`172.16.10.10`) | TCP `80` (HTTP), `443` (HTTPS) | **PASS** (Port Forward) | Dış kullanıcıların kurumsal web sunucusuna erişimi |
| **WAN** | **LAN** (`192.168.10.0/24`) | Tüm Portlar (`Any`) | **BLOCK** (Varsayılan) | Dış ağdan iç ağa doğrudan erişimin engellenmesi |
| **DMZ** | **LAN** (`192.168.10.0/24`) | Tüm Portlar (`Any`) | **BLOCK** (Açık Kural) | Ele geçirilen web sunucusunun iç ağa yatay geçişinin önlenmesi |
| **DMZ** | **WAN** (İnternet) | TCP/UDP `80, 443, 53` | **PASS** | Web sunucusunun paket güncellemeleri ve DNS sorguları |
| **LAN** | **DMZ** (`172.16.10.10`) | TCP `22` (SSH), `80, 443` | **PASS** | Ağ yöneticisinin DMZ sunucusunu güvenli yönetimi |
| **LAN** | **WAN** (İnternet) | Tüm Portlar (`Any`) | **PASS** | İç ağ kullanıcılarının standart internet erişimi |

## Öne Çıkan Teknik Özellikler
- **Ağ Segmentasyonu:** VMware `VMnet8`, `VMnet2` ve `VMnet3` üzerinde üç izole bölge.
- **NAT Yapılandırması:** Port Forwarding (`TCP 80/443 -> 172.16.10.10`) ve 1:1 NAT (`192.168.111.200 <-> 172.16.10.10`).
- **Durumlu (Stateful) Güvenlik Duvarı:** `DMZ -> LAN` izolasyon blok kuralı (loglama aktif) ve kontrollü `80/443/53` çıkışı.
- **DHCP & DNS:** MAC tabanlı DHCP Static Mapping (`00:0c:29:de:63:a6 -> 172.16.10.10`) ve Unbound DNS Resolver (`kurumsal.local -> 172.16.10.10`).

## Doğrulama Testleri Özeti
- **T-01 & T-02 (WAN → DMZ Nmap & Curl):** `80/tcp open`, `443/tcp closed` (NAT açık, SSL servisi yok), `22/3389 filtered` ve `HTTP/1.1 200 OK` (Nginx/1.28.3).
- **T-03 (DMZ → LAN İzolasyon Testi):** `ping -c 4 192.168.10.50` → `%100 packet loss` ve pfSense Firewall Logs üzerinde `DMZ to LAN Isolation Block` kaydı.
- **T-04 (LAN → DMZ Yönetim & State Table):** `ssh elmassarvan@kurumsal.local` oturumu pfSense *States* tablosunda `ESTABLISHED:ESTABLISHED`.
- **T-05 (Packet Capture):** DMZ arayüzünde (`em2`) yakalanan HTTP trafiği `packetcapture-em2-20261210204724.pcap` olarak kaydedildi.

## Repo İçeriği
- `pfSense_Uc_Bolgeli_Kurumsal_Ag_Tasarimi_Raporu.docx` — Proje final raporu
- `pfSense_Canli_Demo_Komut_Rehberi.docx` — Canlı demo komut seti
- `pfsense_juri_soru_cevap.pdf` — Jüri / sunum soru-cevap hazırlığı
- `packetcapture-em2-20261210204724.pcap` — DMZ arayüzü paket yakalama kanıtı
- `screenshots/` — Topoloji, pfSense kuralları, Nmap, SSH, States ve log ekran görüntüleri

## Hazırlayan
**Elmas Sarvan** (234410127) — Kastamonu Üniversitesi, Bilgisayar Mühendisliği Bölümü  
E-posta: `elmas_sarvan@outlook.com`
