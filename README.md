<div align="center">

# 🔇 Switch Port Security: Violation Mode Protect
### Drop the Intruder, Keep the Port Up – Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-blue?style=for-the-badge)
![Security](https://img.shields.io/badge/Layer%202-Port%20Security-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 🎯 Project Overview

Port security limits which MAC addresses can use a switch port. This lab tests the **protect** violation mode: frames from an unknown MAC are dropped, but the port stays up and the violation counter does not move.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer, 2950-24 switch |
| Secured port | Fa0/3 |
| Allowed MAC | `0007.EC51.2AE9` (PC2), learned as sticky |
| Maximum MACs | 1 |
| Violating MAC | `000A.F371.93AA` (PC1) |

## 🗺️ Topology

![Topology](topology.png)

| PC | Port | IP | MAC |
|---|---|---|---|
| PC0 | Fa0/2 | 192.168.1.4 | 0090.0CE7.2AB7 |
| PC1 | Fa0/1 | 192.168.1.2 | 000A.F371.93AA |
| PC2 | Fa0/3 | 192.168.1.3 | 0007.EC51.2AE9 |

---

## ⚙️ Configuration

```cisco
interface FastEthernet0/3
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation protect
```

`maximum 1` is the default, so it does not appear in the running configuration.

---

## ✅ Testing

### 1. Running configuration
![Running config](01-running-config.png)

The switch has added PC2's MAC to the configuration by itself. That is what **sticky** learning does.

### 2. Before the violation
![Before](02-before-violation.png)

`Secure-up`, one sticky MAC, violation count 0.

### 3. After the violation
![After](03-after-violation.png)

```text
Port Status                : Secure-up
Violation Mode             : Protect
Last Source Address:Vlan   : 000A.F371.93AA:1
Security Violation Count   : 0
```

PC1's MAC was seen on Fa0/3 and blocked, yet the port is still up and the **count is still 0**.

> 📝 Packet Tracer prints `PSECURE_VIOLATION` messages here. On real Cisco switches, protect mode normally sends **no** log message.

---

## 🔍 The Three Violation Modes

| Mode | Drops the frames | Log message | Counter increases | Port state |
|---|---|---|---|---|
| **Protect** (this lab) | ✅ | ❌ (real IOS) | ❌ | Up |
| [Restrict](https://github.com/Maazkhan7/Switch-Port-Security-Violation-Mode-Restrict) | ✅ | ✅ | ✅ | Up |
| [Shutdown](https://github.com/Maazkhan7/Switch-Port-Security-Violation-Mode-Shutdown-) (default) | ✅ | ✅ | ✅ | err-disabled |

## 🏆 Key Takeaways

1. Protect blocks the intruder without disturbing the allowed device.
2. It is silent: the counter stays at 0, so you may never know there was an attempt.
3. If you need evidence, use **restrict**. If you need the strongest reaction, use **shutdown**.
4. Save the configuration after sticky learning, or the MAC is lost on reload.

## 📁 Files

| File | Description |
|---|---|
| `port-security-protect.pkt` | Packet Tracer lab |
| `topology.png`, `01` – `03` `.png` | Topology and test screenshots |

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7)

</div>
