# Phase 6 Troubleshooting

## Fault introduced into my lab

- Republic PC1 has mask 255.255.255.248 rather than 255.255.255.0 (its configured gateway is now outside its local subnet).

### Troubleshooting Steps

1. Republic PC1 was sabotaged by changing its subnet mask to 255.255.255.248. The sabotage was intended to isolate Republic PC1 from its local subnet. The result however, was not achieved because RPC1 simply did an arp for its default gateway 10.10.10.1. This gateway responded with its MAC address and communications continued as if nothing had been changed.Republic PC1 having access to communicate with it's default gateway which is still active, means that communications outside its local subnet is still possible for RPC1.
The ipconfig command, however will show that the subnet mask has been changed and this fault/misconfiguration can be corrected.
2. `C:\>ipconfig

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Link-local IPv6 Address.........: FE80::209:7CFF:FE93:54B5
   IPv6 Address....................: ::
   IPv4 Address....................: 10.10.10.11
   Subnet Mask.....................: 255.255.255.248
   Default Gateway.................: ::
                                     10.10.10.1

Bluetooth Connection:

   Connection-specific DNS Suffix..:
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0

C:\>ping 10.10.10.1

Pinging 10.10.10.1 with 32 bytes of data:

Reply from 10.10.10.1: bytes=32 time<1ms TTL=255
Reply from 10.10.10.1: bytes=32 time<1ms TTL=255
Reply from 10.10.10.1: bytes=32 time<1ms TTL=255
Reply from 10.10.10.1: bytes=32 time<1ms TTL=255

Ping statistics for 10.10.10.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.50.11

Pinging 192.168.50.11 with 32 bytes of data:

Reply from 192.168.50.11: bytes=32 time<1ms TTL=127
Reply from 192.168.50.11: bytes=32 time<1ms TTL=127
Reply from 192.168.50.11: bytes=32 time<1ms TTL=127
Reply from 192.168.50.11: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.50.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms`
