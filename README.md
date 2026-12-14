# Lab 000 — Installing Cisco Packet Tracer and Wireshark

Submission report for Lab 000.

## 1. System information

| Item | Value |
| --- | --- |
| Operating system and version | Linux Mint 22.3 Cinnamon |
| Processor architecture | x86-64 |

## 2. Cisco Packet Tracer

**Installed version:** Cisco Packet Tracer **9.0.1.0858**

![Packet Tracer About dialog showing version 9.0.1.0858](screenshots/Packet_tracer_version.jpg)

**Cisco login:** **TODO** — the screenshot above confirms the version, but does not show the Cisco/NetAcad sign-in. Add a screenshot of the signed-in state, or confirm in one line that sign-in succeeded.

## 3. First network topology

Topology saved as `lab000_first_network.pkt`: one 2960-24TT switch (Switch0) connected to two PCs (PC-A and PC-B). All link indicators are green.

![Topology with PC-A, PC-B and Switch0](screenshots/lab000_first_network_pkt.jpg)

## 4. Successful ping inside Packet Tracer

From PC-B's Command Prompt, `ping 192.168.10.10` (PC-A): 4 packets sent, 4 received, 0% loss, average 2 ms.

![Successful ping in the PC-B command prompt](screenshots/successful_ping.jpg)

## 5. Wireshark

**Installed version:** Wireshark **4.2.2** (packaged as 4.2.2-1.1build3), from `wireshark --version`:

## 6. Real Wireshark capture

Live capture on interface `wlp3s0` with the display filter `icmp`. It shows ICMP echo requests from `192.168.1.98` to `1.1.1.1` and the matching echo replies. The status bar reports 1120 packets captured, none dropped.

![Wireshark capture filtered on icmp](screenshots/wireshark_capture.jpg)

The full capture was saved as `lab000_capture.pcapng`. Per the lab's privacy note, it is kept locally and **not** included in this submission.

## 7. Installation errors and steps taken

"No installation errors encountered."

## Submission checklist

- [x] Operating system and version (Section 1)
- [x] Processor architecture (Section 1)
- [x] Installed Packet Tracer version (Section 2)
- [ ] Successful Cisco login screenshot (Section 2, TODO)
- [x] Screenshot of `lab000_first_network.pkt` with two PCs and the switch (Section 3)
- [x] Screenshot of successful ping inside Packet Tracer (Section 4)
- [x] Installed Wireshark version (Section 5, terminal output)
- [x] Screenshot of a real Wireshark capture with packets visible (Section 6)
- [x] Installation errors and resolution steps (Section 7, TODO)
# Cisco_class_homework
