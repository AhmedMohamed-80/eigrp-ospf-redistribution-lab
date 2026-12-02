# EIGRP + OSPF Edge Router Lab (R1): Summarization, Default Route, NAT, EIGRP Stub and Route-Map Redistribution

A multi-protocol routing lab where **R1** acts as the edge/ASBR router between an **EIGRP AS 1** domain, a multi-area **OSPF** domain and an **ISP** (R6). The lab covers:

- EIGRP configuration and **manual route summarization**
- Default route to the ISP, **redistributed into both EIGRP and OSPF**
- **NAT/PAT** on R1 for selected EIGRP and OSPF networks
- **EIGRP stub** on R1
- A **route-map policy** that controls what EIGRP routes enter OSPF, and with which metric type and seed value

---

## 1. Topology

| Domain | Routers | Links / Networks |
|---|---|---|
| **OSPF Area 0** | R1, R2, R3 (via Switch1) | `10.1.1.0/24` (R1 .1, R2 .2, R3 .3) |
| **OSPF Area 20** | R2 (ABR), R4 | `10.1.20.0/24`, R4 loopbacks `20.1.1.1`, `20.1.2.1`, `20.1.3.1` |
| **OSPF Area 30** | R3 (ABR), R5 | `10.1.30.0/24`, R5 loopbacks `30.1.1.1`, `30.1.2.1`, `30.1.3.1` |
| **EIGRP AS 1** | R1, R7, R8 (via Switch2) | `10.1.24.0/24` (R1-R8), `10.1.34.0/24` (R1-R7), `10.1.2.0/24` (R7-R8), R8 `lo 10.1.25.1` |
| **ISP** | R6 | `192.168.1.0/24` (R1 s1/3 .1, R6 .2), R6 loopbacks `40.1.1.1`, `50.1.1.1` |
| **R1 loopbacks** | R1 | `172.31.0.1` to `172.31.5.1` (six /24 networks) |

R1 interfaces:

| Interface | IP | Role |
|---|---|---|
| f0/0 | 10.1.1.1/24 | OSPF Area 0, NAT inside |
| s1/1 | 10.1.24.1/24 | EIGRP link to R8, NAT inside |
| s1/2 | 10.1.34.1/24 | EIGRP link to R7, NAT inside |
| s1/3 | 192.168.1.1/24 | ISP link, NAT outside |
| Lo0-Lo5 | 172.31.0-5.1/24 | Networks to summarize / redistribute |

> **Note:** The task text mentions `S1/0` and `S1/1` for the summary. In the topology diagram the EIGRP-facing serial links on R1 are **s1/1** (to R8) and **s1/2** (to R7), so the summary is applied there.

---

## 2. What was done

### Task 1: EIGRP AS 1
EIGRP 1 runs on R1, R7 and R8 with `no auto-summary`. R1 advertises the two EIGRP links and the `172.31.x.x` loopbacks. R7 and R8 advertise their own links, and R8 also advertises `10.1.25.0/24`.

### Task 2: Accurate manual summary of 172.31.0.0 to 172.31.5.0
The six loopbacks are `172.31.0.0/24` through `172.31.5.0/24`. A single `/21` (`172.31.0.0/21`) would cover `.0` to `.7`, which also includes `172.31.6.0` and `172.31.7.0` that do not exist, so it is **not accurate**. The exact fit is **two summaries**:

| Summary | Covers | Binary reasoning (3rd octet) |
|---|---|---|
| `172.31.0.0/22` (255.255.252.0) | .0, .1, .2, .3 | `000000xx` |
| `172.31.4.0/23` (255.255.254.0) | .4, .5 | `0000010x` |

They are applied with `ip summary-address eigrp 1 ...` on R1's EIGRP-facing interfaces (s1/1 and s1/2), so R7 and R8 only see the two summaries instead of six specific routes.

### Task 3: Default route to the ISP, redistributed into EIGRP and OSPF
- Static default on R1: `ip route 0.0.0.0 0.0.0.0 192.168.1.2`
- **EIGRP:** `redistribute static` makes it appear on R7/R8 as **`D*EX 0.0.0.0/0`**
- **OSPF:** `default-information originate` makes it appear on R2/R3/R4/R5 as **`O*E2 0.0.0.0/0`**

### Task 4: NAT (PAT) on R1
Inside interfaces are f0/0, s1/1 and s1/2. The outside interface is s1/3. Only these sources are translated:

- EIGRP side: `10.1.25.0/24`, `10.1.2.0/24`
- OSPF side: `20.0.0.0/8`, `30.0.0.0/8`

All of them are overloaded onto the s1/3 address (`192.168.1.1`).

### Task 5: R1 as EIGRP stub (allowing D*EX)
`eigrp stub connected static summary redistributed` is configured on R1. R1 tells R7 and R8 that it is a stub, so they never send queries through it. It still advertises:

- its connected networks (loopbacks)
- its **summary** routes (Task 2)
- **redistributed/static** routes, which is what lets the default route arrive at R7/R8 as **D\*EX**

### Task 6: Route-map policy EIGRP to OSPF

| Seq | Action | Match | Result in OSPF |
|---|---|---|---|
| 10 | permit | `172.31.0.0/24`, `172.31.1.0/24` | **E2**, metric **50** |
| 20 | permit | `172.31.2.0/24`, `172.31.3.0/24` | **E1**, metric **70** |
| 30 | **deny** | `172.31.4.0/24`, `172.31.5.0/24` | not redistributed |
| 40 | permit | everything else | default: **E2**, metric **20** |

---

## 3. R1 configuration

```cisco
hostname R1
!
! ---------- Interfaces ----------
interface Loopback0
 ip address 172.31.0.1 255.255.255.0
interface Loopback1
 ip address 172.31.1.1 255.255.255.0
interface Loopback2
 ip address 172.31.2.1 255.255.255.0
interface Loopback3
 ip address 172.31.3.1 255.255.255.0
interface Loopback4
 ip address 172.31.4.1 255.255.255.0
interface Loopback5
 ip address 172.31.5.1 255.255.255.0
!
interface FastEthernet0/0
 ip address 10.1.1.1 255.255.255.0
 ip nat inside
!
interface Serial1/1
 ip address 10.1.24.1 255.255.255.0
 ip nat inside
 ip summary-address eigrp 1 172.31.0.0 255.255.252.0
 ip summary-address eigrp 1 172.31.4.0 255.255.254.0
!
interface Serial1/2
 ip address 10.1.34.1 255.255.255.0
 ip nat inside
 ip summary-address eigrp 1 172.31.0.0 255.255.252.0
 ip summary-address eigrp 1 172.31.4.0 255.255.254.0
!
interface Serial1/3
 ip address 192.168.1.1 255.255.255.0
 ip nat outside
!
! ---------- Default route to ISP ----------
ip route 0.0.0.0 0.0.0.0 192.168.1.2
!
! ---------- EIGRP AS 1 ----------
router eigrp 1
 network 10.1.24.0 0.0.0.255
 network 10.1.34.0 0.0.0.255
 network 172.31.0.0 0.0.255.255
 redistribute static metric 10000 100 255 1 1500
 passive-interface Loopback0
 passive-interface Loopback1
 passive-interface Loopback2
 passive-interface Loopback3
 passive-interface Loopback4
 passive-interface Loopback5
 eigrp stub connected static summary redistributed
 no auto-summary
!
! ---------- OSPF ----------
router ospf 1
 network 10.1.1.0 0.0.0.255 area 0
 default-information originate
 redistribute eigrp 1 subnets route-map EIGRP-TO-OSPF
!
! ---------- Route-map policy ----------
ip prefix-list PL-E2-50 seq 10 permit 172.31.0.0/24
ip prefix-list PL-E2-50 seq 20 permit 172.31.1.0/24
!
ip prefix-list PL-E1-70 seq 10 permit 172.31.2.0/24
ip prefix-list PL-E1-70 seq 20 permit 172.31.3.0/24
!
ip prefix-list PL-DENY seq 10 permit 172.31.4.0/24
ip prefix-list PL-DENY seq 20 permit 172.31.5.0/24
!
route-map EIGRP-TO-OSPF permit 10
 match ip address prefix-list PL-E2-50
 set metric 50
 set metric-type type-2
route-map EIGRP-TO-OSPF permit 20
 match ip address prefix-list PL-E1-70
 set metric 70
 set metric-type type-1
route-map EIGRP-TO-OSPF deny 30
 match ip address prefix-list PL-DENY
route-map EIGRP-TO-OSPF permit 40
 ! no match, no set: all other EIGRP routes go in as E2, metric 20
!
! ---------- NAT / PAT ----------
ip access-list extended NAT-ALLOW
 permit ip 10.1.25.0 0.0.0.255 any
 permit ip 10.1.2.0 0.0.0.255 any
 permit ip 20.0.0.0 0.255.255.255 any
 permit ip 30.0.0.0 0.255.255.255 any
!
ip nat inside source list NAT-ALLOW interface Serial1/3 overload
```

Other routers (assumptions): R2 and R3 are ABRs (Area 0 plus Area 20/30), R4 and R5 are in their own areas advertising their loopbacks, R7 and R8 run EIGRP 1 on their links, and R8 advertises `lo 10.1.25.1/24`.

---

## 4. Verification

| Where | Command | Expected |
|---|---|---|
| R7 / R8 | `show ip route eigrp` | `D*EX 0.0.0.0/0`, `D 172.31.0.0/22`, `D 172.31.4.0/23` (no individual /24s) |
| R1 | `show ip protocols` / `show ip eigrp neighbors detail` | EIGRP stub flags: connected, static, summary, redistributed |
| R1 | `show ip route 172.31.0.0 255.255.252.0` | `D` route with AD 5 to `Null0` (summary discard route) |
| R2 / R3 / R4 / R5 | `show ip route ospf` | `O*E2 0.0.0.0/0` |
| R2 | `show ip route 172.31.0.0` | `O E2` metric **50** for .0/.1, `O E1` (70 + internal cost) for .2/.3 |
| R2 | `show ip route 172.31.4.0` | **Not present** (denied by the route-map) |
| R2 | `show ip route 10.1.24.0` | `O E2`, metric **20** (default for "others") |
| R1 | `show ip ospf database external` | Confirms LSA metrics and E1/E2 types |
| R1 | `show ip nat translations` / `show ip nat statistics` | Translations only for 10.1.25.0, 10.1.2.0, 20.0.0.0, 30.0.0.0 |
| R4 / R8 | `ping 40.1.1.1 source <loopback>` | Succeeds, translated to 192.168.1.1 |
| R1 | `debug ip nat` | Live translation events (lab only) |

---

## 5. Design notes and gotchas

- **Why two summaries, not one:** a `/21` would advertise non-existent `172.31.6.0` and `172.31.7.0`, which can blackhole traffic. `/22` plus `/23` is exact.
- **Summary routes and redistribution:** the EIGRP summaries create `Null0` discard routes on R1. Because the route-map ends with a permit-all, these two summaries can also be redistributed into OSPF as E2/20. If that is not wanted, add them to a deny entry:
  ```cisco
  ip prefix-list PL-DENY seq 30 permit 172.31.0.0/22
  ip prefix-list PL-DENY seq 40 permit 172.31.4.0/23
  ```
  This is not placed above the E2/E1 permits, so evaluate it in your own topology.
- **Default metric:** with no `metric` in `redistribute` and no `set metric` in the route-map, OSPF assigns E2 with metric 20. That is why seq 40 has no `set` statements.
- **`subnets` keyword:** required on `redistribute eigrp 1`, otherwise only classful networks are redistributed.
- **EIGRP stub and "summary":** without `summary` in the stub options, R1 would not advertise the manual summaries to R7/R8.
- **Redistribution is one-way:** the policy only covers EIGRP to OSPF. OSPF to EIGRP redistribution is not part of this lab, so R7/R8 reach OSPF networks through the default route only.

---

## 6. Skills demonstrated

EIGRP (classic mode, stub, manual summarization), OSPF multi-area and ASBR behavior, route redistribution, E1 vs E2 external metrics, route-maps and prefix-lists, default route origination, NAT/PAT, and verification and troubleshooting.
