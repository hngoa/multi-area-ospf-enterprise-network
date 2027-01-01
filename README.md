# Thiết kế Mạng Doanh nghiệp sử dụng Định tuyến Động OSPF Đa vùng (HUKCARE)

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-Multi--Area%20OSPF-blue)
![Security](https://img.shields.io/badge/Security-OSPF%20MD5%20%7C%20Extended%20ACL-critical)
![Switching](https://img.shields.io/badge/Layer%202-LACP%20EtherChannel-success)
![Services](https://img.shields.io/badge/Services-DHCP%20Relay%20%7C%20NAT%2FPAT%20%7C%20DNS-orange)

Đồ án cuối kỳ môn **Mạng máy tính nâng cao (`505046`)** tại **Trường Đại học Tôn Đức Thắng (TDTU)** — xây dựng và mô phỏng hoàn chỉnh hạ tầng mạng doanh nghiệp phân cấp cho hệ thống bệnh viện **HUKCARE** sử dụng định tuyến động **Multi-Area OSPF** trên **Cisco Packet Tracer 9.0**.

> **File mô phỏng Cisco Packet Tracer 9.0:** [`File cấu hình.pkt`](File%20c%E1%BA%A5u%20h%C3%ACnh.pkt)

---

## Điểm nổi bật kỹ thuật

- **Kiến trúc Multi-Area OSPF 4 vùng (`Area 0`–`Area 3`):** Phân tách rõ vùng xương sống (Backbone), khu vực IT/Server, Phòng Tài chính và Phòng Hành chính nhằm thu nhỏ LSDB, cô lập miền lan truyền LSA và tăng tốc độ hội tụ.
- **Tối ưu bảng định tuyến bằng Route Summarization:** Cấu hình `area range` tại 3 ABR (`R1`, `R2`, `R3`) gom toàn bộ các mạng con về đúng **3 tuyến tổng hợp `/24` (`O IA`)** trên router biên `Edge`.
- **Bảo mật & Điều khiển OSPF trên Backbone:** Bật xác thực **OSPF MD5 Authentication** (`Key ID: 1`) trên toàn bộ Area 0 chống giả mạo LSA, đồng thời thiết lập `ip ospf priority 255` trên `Edge` để cố định vai trò **DR** (`R3` làm **BDR**).
- **Dự phòng Layer 2 & Layer 3:** Triển khai vòng 4 switch chạy **LACP EtherChannel (`mode active`)** tại khu vực Server (Area 1) và mô hình tam giác dự phòng `R4–R5–R6` tại Area 2 — khi ngắt liên kết chính `R4–R6`, hệ thống chỉ mất đúng **1 gói tin ICMP** trước khi tự động chuyển tuyến.
- **Dịch vụ mạng doanh nghiệp đồng bộ:**
  - **DHCP Server tập trung (`R10`) + DHCP Relay (`ip helper-address`)** trên 4 gateway (`R5`, `R6`, `R8`, `R9`) cấp IP động, Gateway và DNS cho toàn bộ người dùng Area 2 & Area 3.
  - **NAT / PAT Overload & Static NAT (Port Forwarding)** trên `Edge` cho phép mạng nội bộ ra Internet và public Web Server (`:80`), App Server (`:8080`) ra ngoài qua IP Public `203.0.113.1`.
  - **Extended ACL 100** trên `R1` bảo vệ khu vực Server (chặn ICMP từ Area 2 & 3 sang Area 1 nhưng vẫn cho phép HTTP port 80 vào Web Server).
  - **DNS nội bộ** phân giải tên miền `hukcare.com` → `172.16.1.3` cùng giao diện Web & App cho bệnh viện HUKCARE.

---

## Sơ đồ Topology & Phân vùng OSPF

![Sơ đồ tổng quan mô hình mạng doanh nghiệp sử dụng OSPF đa vùng](images/topology.png)

### Phân chia vùng OSPF (4 Areas)

| Vùng OSPF | Bộ phận / Chức năng | Thiết bị chính | Quy mô / Đặc điểm |
| :--- | :--- | :--- | :--- |
| **Area 0 (Backbone)** | Xương sống kết nối liên vùng & Internet | `Edge` (DR), `R1`, `R2`, `R3` (BDR), `S0` | Mạng `172.16.0.0/29`, xác thực MD5, WAN nối ISP `203.0.113.0/30` |
| **Area 1 (IT / Server)** | Khu vực quản trị & Server Farm | `R1` (ABR), `R10` (DHCP), `S1`–`S4`, DNS/Web/App Server | Mạng `172.16.1.0/27` (30 hosts), vòng 4 Switch chạy LACP EtherChannel |
| **Area 2 (Tài chính)** | Mạng người dùng phòng Tài chính | `R2` (ABR), `R4`, `R5`, `R6`, `Switch2`, `Switch3`, `PC0`–`PC3` | 2 LAN `/27` (60 hosts), liên kết tam giác `R4–R5–R6` dự phòng |
| **Area 3 (Hành chính)** | Mạng người dùng phòng Hành chính | `R3` (ABR), `R7`, `R8`, `R9`, `S7`, `S8`, `PC5`–`PC8` | 2 LAN `/27` (50 hosts), kết nối phân cấp `R3–R7–R8/R9` |

### Vai trò các Router trong hệ thống

| Router | Router ID | Vai trò chính |
| :--- | :--- | :--- |
| **Edge** | `4.4.4.4` | Router biên kết nối ISP; **DR** của Area 0 (`priority 255`); thực hiện PAT, Static NAT (port 80/8080) và quảng bá Default Route vào OSPF. |
| **R1** | `1.1.1.1` | **ABR** của Area 1; gateway khu vực Server/IT; thực hiện summarization `172.16.1.0/24` và áp dụng Extended ACL 100 bảo vệ Server. |
| **R2** | `2.2.2.2` | **ABR** của Area 2 (Tài chính); kết nối Area 2 với Backbone và thực hiện summarization `172.16.2.0/24`. |
| **R3** | `3.3.3.3` | **ABR** của Area 3 (Hành chính); **BDR** của Area 0; thực hiện summarization `172.16.3.0/24`. |
| **R4** | Auto | Router lõi nội vùng Area 2 kết nối `R2`, `R5`, `R6` tạo mạch vòng dự phòng. |
| **R5, R6** | Auto | Default Gateway & DHCP Relay cho Finance LAN 1 (`172.16.2.32/27`) và LAN 2 (`172.16.2.64/27`), có đường dự phòng trực tiếp nối nhau (`172.16.2.12/30`). |
| **R7** | Auto | Router lõi nội vùng Area 3 chuyển tiếp lưu lượng giữa `R3`, `R8` và `R9`. |
| **R8, R9** | Auto | Default Gateway & DHCP Relay cho Admin LAN 1 (`172.16.3.32/27`) và LAN 2 (`172.16.3.64/27`). |
| **R10** | `10.10.10.10` | **DHCP Server tập trung** đặt tại Area 1 (`172.16.1.10/27`), cấp phát IP động cho cả 4 LAN thuộc Area 2 và Area 3. |

---

## Quy hoạch địa chỉ IP (VLSM)

Dải mạng private gốc **`172.16.0.0/16`** được chia bằng phương pháp **VLSM** nhằm tiết kiệm IP, tách bạch miền quảng bá theo phòng ban và thuận tiện cấu hình Route Summarization (`/24` cho từng Area):

- **Area 0 (Backbone):** `172.16.0.0/29` (6 IP khả dụng – đủ cho `Edge`, `R1`, `R2`, `R3` và dự phòng 2 IP mở rộng).
- **Area 1 (IT / Server):** `172.16.1.0/27` (30 IP khả dụng).
- **Area 2 (Tài chính):** 2 subnet LAN `172.16.2.32/27`, `172.16.2.64/27` + 4 liên kết P2P `/30` (`172.16.2.0/30`, `.4/30`, `.8/30`, `.12/30`).
- **Area 3 (Hành chính):** 2 subnet LAN `172.16.3.32/27`, `172.16.3.64/27` + 3 liên kết P2P `/30` (`172.16.3.0/30`, `.4/30`, `.8/30`).
- **Kết nối WAN (Edge ↔ ISP):** `203.0.113.0/30`.

<details>
<summary><strong>Xem bảng quy hoạch địa chỉ IP chi tiết toàn hệ thống</strong></summary>

| Thiết bị | Interface | Địa chỉ IP | Subnet Mask (/CIDR) | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Edge** | `G0/1` | `172.16.0.4` | `255.255.255.248 (/29)` | N/A |
| **Edge** | `S0/0/0` | `203.0.113.1` | `255.255.255.252 (/30)` | N/A |
| **ISP / Internet** | `S0/0/0` | `203.0.113.2` | `255.255.255.252 (/30)` | N/A |
| **R1 (ABR Area 1)** | `G0/0` / `G0/1` | `172.16.0.1` / `172.16.1.1` | `/29` / `/27` | N/A |
| **R2 (ABR Area 2)** | `G0/0` / `G0/1` | `172.16.0.2` / `172.16.2.1` | `/29` / `/30` | N/A |
| **R3 (ABR Area 3)** | `G0/0` / `G0/1` | `172.16.0.3` / `172.16.3.1` | `/29` / `/30` | N/A |
| **DNS Server** | `NIC` | `172.16.1.2` | `255.255.255.224 (/27)` | `172.16.1.1` |
| **Web Server** | `NIC` | `172.16.1.3` | `255.255.255.224 (/27)` | `172.16.1.1` |
| **App Server** | `NIC` | `172.16.1.4` | `255.255.255.224 (/27)` | `172.16.1.1` |
| **R10 (DHCP Server)** | `G0/0` | `172.16.1.10` | `255.255.255.224 (/27)` | `172.16.1.1` |
| **R4** | `G0/0` / `G0/1` / `G0/2` | `172.16.2.2` / `172.16.2.5` / `172.16.2.9` | `/30` | N/A |
| **R5** | `G0/0` / `G0/2` / `G0/1` | `172.16.2.6` / `172.16.2.13` / `172.16.2.33` | `/30` / `/30` / `/27` | N/A |
| **R6** | `G0/0` / `G0/2` / `G0/1` | `172.16.2.10` / `172.16.2.14` / `172.16.2.65` | `/30` / `/30` / `/27` | N/A |
| **R7** | `G0/0` / `G0/1` / `G0/2` | `172.16.3.2` / `172.16.3.5` / `172.16.3.9` | `/30` | N/A |
| **R8** | `G0/0` / `G0/1` | `172.16.3.6` / `172.16.3.33` | `/30` / `/27` | N/A |
| **R9** | `G0/0` / `G0/1` | `172.16.3.10` / `172.16.3.65` | `/30` / `/27` | N/A |
| **PC0–PC1 (Area 2 – LAN 1)** | `NIC (DHCP)` | `172.16.2.34–172.16.2.62` | `255.255.255.224 (/27)` | `172.16.2.33` |
| **PC2–PC3 (Area 2 – LAN 2)** | `NIC (DHCP)` | `172.16.2.66–172.16.2.94` | `255.255.255.224 (/27)` | `172.16.2.65` |
| **PC5–PC6 (Area 3 – LAN 1)** | `NIC (DHCP)` | `172.16.3.34–172.16.3.62` | `255.255.255.224 (/27)` | `172.16.3.33` |
| **PC7–PC8 (Area 3 – LAN 2)** | `NIC (DHCP)` | `172.16.3.66–172.16.3.94` | `255.255.255.224 (/27)` | `172.16.3.65` |

</details>

---

## Chi tiết cấu hình hệ thống (Cisco IOS)

### 1. Multi-Area OSPF, Summarization, MD5 Auth & DR/BDR

- **Route Summarization trên 3 ABR (`R1`, `R2`, `R3`):**
  ```cisco
  ! R1 (ABR Area 1)
  router ospf 1
   area 1 range 172.16.1.0 255.255.255.0

  ! R2 (ABR Area 2)
  router ospf 1
   area 2 range 172.16.2.0 255.255.255.0

  ! R3 (ABR Area 3)
  router ospf 1
   area 3 range 172.16.3.0 255.255.255.0
  ```

- **Xác thực OSPF MD5 & Bầu chọn DR/BDR trên Backbone (Area 0):**
  ```cisco
  ! Edge (DR - Priority 255)
  interface g0/1
   ip ospf authentication message-digest
   ip ospf message-digest-key 1 md5 ToDoiH
   ip ospf priority 255

  ! R1, R2, R3 (interface g0/0 hướng vào Area 0)
  interface g0/0
   ip ospf authentication message-digest
   ip ospf message-digest-key 1 md5 ToDoiH
   ip ospf priority 1
  ```

- **Default Route & Quảng bá ra Internet (`Edge`):**
  ```cisco
  ip route 0.0.0.0 0.0.0.0 s0/0/0
  router ospf 1
   default-information originate
  ```

<details>
<summary><strong>Xem đầy đủ cấu hình OSPF trên tất cả 11 Router (Edge, R1–R10)</strong></summary>

```cisco
! Edge
router ospf 1
 router-id 4.4.4.4
 network 172.16.0.0 0.0.0.7 area 0

! R1 (ABR Area 1)
router ospf 1
 router-id 1.1.1.1
 network 172.16.0.0 0.0.0.7 area 0
 network 172.16.1.0 0.0.0.31 area 1

! R2 (ABR Area 2)
router ospf 1
 router-id 2.2.2.2
 network 172.16.0.0 0.0.0.7 area 0
 network 172.16.2.0 0.0.0.3 area 2

! R3 (ABR Area 3)
router ospf 1
 router-id 3.3.3.3
 network 172.16.0.0 0.0.0.7 area 0
 network 172.16.3.0 0.0.0.3 area 3

! R4 (Area 2)
router ospf 1
 network 172.16.2.0 0.0.0.3 area 2
 network 172.16.2.4 0.0.0.3 area 2
 network 172.16.2.8 0.0.0.3 area 2

! R5 (Area 2)
router ospf 1
 network 172.16.2.4 0.0.0.3 area 2
 network 172.16.2.12 0.0.0.3 area 2
 network 172.16.2.32 0.0.0.31 area 2

! R6 (Area 2)
router ospf 1
 network 172.16.2.8 0.0.0.3 area 2
 network 172.16.2.12 0.0.0.3 area 2
 network 172.16.2.64 0.0.0.31 area 2

! R7 (Area 3)
router ospf 1
 network 172.16.3.0 0.0.0.3 area 3
 network 172.16.3.4 0.0.0.3 area 3
 network 172.16.3.8 0.0.0.3 area 3

! R8 (Area 3)
router ospf 1
 network 172.16.3.4 0.0.0.3 area 3
 network 172.16.3.32 0.0.0.31 area 3

! R9 (Area 3)
router ospf 1
 network 172.16.3.8 0.0.0.3 area 3
 network 172.16.3.64 0.0.0.31 area 3

! R10 (Area 1 - DHCP Server)
router ospf 10
 router-id 10.10.10.10
 network 172.16.1.0 0.0.0.31 area 1
```

</details>

### 2. EtherChannel (LACP) tại khu vực Server (Area 1)

Vòng 4 switch `S1`–`S4` gộp từng cặp 2 cổng trunk thành các nhóm `channel-group 1..4` bằng giao thức LACP (`mode active`) để tăng băng thông và đảm bảo dự phòng Layer 2 cho cụm Server.

<details>
<summary><strong>Xem cấu hình LACP trên S1, S2, S3, S4</strong></summary>

```cisco
! S1
interface range f0/1-2
 switchport mode trunk
 channel-group 1 mode active
interface range f0/3-4
 switchport mode trunk
 channel-group 4 mode active

! S2
interface range f0/1-2
 switchport mode trunk
 channel-group 1 mode active
interface range f0/3-4
 switchport mode trunk
 channel-group 2 mode active

! S3
interface range f0/1-2
 switchport mode trunk
 channel-group 2 mode active
interface range f0/3-4
 switchport mode trunk
 channel-group 3 mode active

! S4
interface range f0/1-2
 switchport mode trunk
 channel-group 3 mode active
interface range f0/3-4
 switchport mode trunk
 channel-group 4 mode active
```

</details>

### 3. DHCP Server tập trung (`R10`) & DHCP Relay (`R5`, `R6`, `R8`, `R9`)

<details>
<summary><strong>Xem cấu hình DHCP Pool trên R10 và ip helper-address trên các Router Gateway</strong></summary>

```cisco
! R10 - Loại trừ IP Gateway và dải tĩnh Server Farm
ip dhcp excluded-address 172.16.2.33
ip dhcp excluded-address 172.16.2.65
ip dhcp excluded-address 172.16.3.33
ip dhcp excluded-address 172.16.3.65
ip dhcp excluded-address 172.16.1.1 172.16.1.10

! DHCP Pools cho Area 2 & Area 3
ip dhcp pool AREA2_LAN1
 network 172.16.2.32 255.255.255.224
 default-router 172.16.2.33
 dns-server 172.16.1.2

ip dhcp pool AREA2_LAN2
 network 172.16.2.64 255.255.255.224
 default-router 172.16.2.65
 dns-server 172.16.1.2

ip dhcp pool AREA3_LAN1
 network 172.16.3.32 255.255.255.224
 default-router 172.16.3.33
 dns-server 172.16.1.2

ip dhcp pool AREA3_LAN2
 network 172.16.3.64 255.255.255.224
 default-router 172.16.3.65
 dns-server 172.16.1.2

! DHCP Relay trên 4 Gateway: R5, R6, R8, R9
interface g0/1
 ip helper-address 172.16.1.10
```

</details>

### 4. NAT (PAT Overload & Static NAT) trên `Edge` và Extended ACL trên `R1`

```cisco
! Edge - PAT cho toàn bộ mạng nội bộ ra Internet
access-list 10 permit 172.16.0.0 0.0.255.255
ip nat inside source list 10 interface s0/0/0 overload
interface g0/1
 ip nat inside
interface s0/0/0
 ip nat outside

! Edge - Static NAT (Port Forwarding) cho Web Server (:80) và App Server (:8080)
ip nat inside source static tcp 172.16.1.3 80 203.0.113.1 80
ip nat inside source static tcp 172.16.1.4 80 203.0.113.1 8080
```

```cisco
! R1 - Extended ACL 100 bảo vệ khu vực Server (Area 1)
access-list 100 permit tcp 172.16.2.0 0.0.0.255 host 172.16.1.3 eq 80
access-list 100 permit tcp 172.16.3.0 0.0.0.255 host 172.16.1.3 eq 80
access-list 100 deny icmp 172.16.2.0 0.0.0.255 172.16.1.0 0.0.0.31
access-list 100 deny icmp 172.16.3.0 0.0.0.255 172.16.1.0 0.0.0.31
access-list 100 permit ip any any

interface g0/1
 ip access-group 100 out
```

---

## Kết quả kiểm thử & Đánh giá

Toàn bộ các thành phần đã được kiểm thử thực tế trên Cisco Packet Tracer 9.0 (ảnh minh chứng chi tiết nằm trong thư mục [`images/`](images/)):

| Hạng mục kiểm thử | Lệnh / Kịch bản kiểm tra | Kết quả đạt được |
| :--- | :--- | :--- |
| **OSPF Neighbor & DR/BDR** | `show ip ospf neighbor` trên toàn bộ 11 router | Tất cả đạt trạng thái `FULL`; `Edge` là **DR**, `R3` là **BDR** trong Area 0 |
| **OSPF MD5 Auth** | `show ip ospf interface` trên `Edge`, `R1`, `R2`, `R3` | Xác nhận `Message digest authentication enabled` (`key id 1`), không gián đoạn adjacency |
| **Route Summarization** | `show ip route ospf` trên `Edge` | Bảng định tuyến chỉ còn đúng **3 tuyến `O IA`** (`172.16.1.0`, `172.16.2.0`, `172.16.3.0`) |
| **DHCP & DHCP Relay** | Xin IP động trên `PC2`, `PC5`, `PC7` | Nhận đúng IP `/27` (`172.16.2.67`, `172.16.3.34`, `172.16.3.67`), Gateway và DNS `172.16.1.2` |
| **Static NAT (Web & App)** | Truy cập từ máy ISP vào `203.0.113.1` và `203.0.113.1:8080` | Tải thành công Website **HUKCARE Hospital** (port 80) và **HUKCARE Internal System** (port 8080) |
| **Extended ACL** | `ping 172.16.1.3` từ `PC2`; truy cập `http://172.16.1.3` từ `PC3` | ICMP bị chặn 100% (`Request timed out`), truy cập HTTP port 80 thành công |
| **DNS nội bộ** | `nslookup hukcare.com` từ PC nội bộ | Truy vấn đúng DNS `172.16.1.2`, phân giải chính xác sang `172.16.1.3` |
| **Hội tụ khi đứt liên kết** | `ping 172.16.2.66 -n 50` từ `PC7` và `shutdown` cổng `R4 g0/2` (`R4–R6`) | Chỉ mất đúng **1 gói tin** (`Request timed out`), lập tức chuyển sang đường dự phòng `R4–R5–R6` (`TTL` từ `122` → `121`) |

### Một số ảnh minh chứng tiêu biểu

#### 1. OSPF Neighbor, MD5 Authentication & Route Summarization trên Edge Router
![OSPF Neighbor trên Edge](images/ospf/ospf_Edge.png)
![OSPF MD5 Authentication trên Edge](images/auth/auth_Edge.png)
![Kết quả OSPF Summarization trên Edge](images/sum/sum_Edge.png)

#### 2. Kiểm thử hội tụ OSPF khi ngắt liên kết `R4–R6` (`TTL: 122 → 121`)
![Kết quả ping khi R4-R6 bị shutdown](images/debug/hoitulai.png)

#### 3. Cấp phát IP qua DHCP Relay & Phân giải tên miền DNS nội bộ
![PC2 nhận IP từ DHCP Server qua DHCP Relay](images/dhcp/dhcp_PC2.png)
![Phân giải tên miền hukcare.com bằng nslookup](images/dns/phangiatenmien.png)

#### 4. Kiểm thử Static NAT từ Internet (Web `:80` & App `:8080`)
![Truy cập Web Server HUKCARE qua IP Public 203.0.113.1](images/nat/nat_80.png)
![Truy cập App Server HUKCARE qua IP Public 203.0.113.1:8080](images/nat/nat_8080.png)

#### 5. Kiểm thử ACL bảo vệ Web Server (chặn ICMP, cho phép HTTP)
![PC2 bị ACL chặn ICMP khi ping Web Server](images/acl/acl_deny.png)
![PC3 truy cập HTTP vào Web Server thành công](images/acl/acl_permit.png)

---

## Cấu trúc kho lưu trữ

```text
.
├── README.md                  # Tài liệu tổng hợp kiến trúc, cấu hình và kết quả kiểm thử
├── File cấu hình.pkt          # File mô phỏng mạng hoàn chỉnh (Cisco Packet Tracer 9.0)
└── images/                    # Sơ đồ topology và toàn bộ ảnh minh chứng kiểm thử
    ├── topology.png
    ├── ospf/                  # Kết quả show ip ospf neighbor trên 11 router
    ├── auth/                  # Xác thực OSPF MD5 trên Edge, R1, R2, R3
    ├── sum/                   # Bảng định tuyến tóm gọn trên Edge
    ├── dhcp/                  # Cấp phát DHCP trên PC2, PC5, PC7
    ├── nat/                   # Truy cập Web (:80) và App (:8080) qua Static NAT
    ├── acl/                   # Kiểm thử chặn ICMP và cho phép HTTP
    ├── dns/                   # Kiểm thử phân giải tên miền hukcare.com
    └── debug/                 # Kiểm thử hội tụ OSPF khi shutdown link R4–R6
```

---

## Hướng dẫn mở và kiểm thử mô phỏng

1. Cài đặt **Cisco Packet Tracer 9.0** trở lên.
2. Mở file [`File cấu hình.pkt`](File%20c%E1%BA%A5u%20h%C3%ACnh.pkt) và chờ hệ thống hội tụ OSPF / STP (~30 giây, hoặc nhấn nút *Fast Forward Time*).
3. Thực hiện kiểm chứng nhanh các kịch bản:
   - Trên `Edge`: chạy `show ip ospf neighbor`, `show ip ospf interface g0/1`, `show ip route ospf`.
   - Trên các PC thuộc Area 2 / Area 3: mở *IP Configuration* chọn **DHCP** để kiểm tra DHCP Relay, chạy `nslookup hukcare.com` và thử `ping 172.16.1.3` vs truy cập trình duyệt `http://172.16.1.3`.
   - Trên máy ISP ngoài Internet: mở trình duyệt truy cập `http://203.0.113.1` (Web) và `http://203.0.113.1:8080` (App).
   - Kiểm thử dự phòng: trên `PC7` chạy `ping 172.16.2.66 -t`, sau đó vào `R4` tắt cổng `g0/2` (`shutdown`) để quan sát OSPF hội tụ sang tuyến `R4–R5–R6`.

---

## Hướng phát triển mở rộng

- **Tăng cường bảo mật vùng Server:** Tách Web/App Server sang vùng **DMZ**, nâng cấp từ ACL thủ công lên **Firewall / Zone-Based Firewall (ZBFW)** (`OUTSIDE`, `DMZ`, `INSIDE`) và tích hợp hệ thống giám sát log **SIEM** (ELK / Graylog / Splunk).
- **Mở rộng kết nối & tính sẵn sàng cao:** Triển khai **Site-to-Site IPsec/GRE VPN** cho chi nhánh mới (Area 4), **Remote Access VPN** cho nhân viên từ xa và **Load Balancer** / FHRP cho cụm Web & App Server.

---

## Nhóm thực hiện

- **Trường:** Đại học Tôn Đức Thắng (TDTU) – Khoa Công nghệ Thông tin – Chuyên ngành Mạng máy tính và Truyền thông dữ liệu
- **Học phần:** Mạng máy tính nâng cao (`505046`) – Giảng viên hướng dẫn: **TS. Trương Đình Tú**
- **Thành viên thực hiện:**
  - **Nguyễn Minh Hưng** (`52300199`) – GitHub: [@hngoa](https://github.com/hngoa)
  - **Trần Gia Hưng** (`52300200`)
  - **Hồ Lưu Gia Huy** (`52300202`)
  - **Vũ Mạnh Huy** (`52300204`)
