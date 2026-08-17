# BMP Authentication Validation on Junos: Baseline BMP, TCP-MD5, AES-128-CMAC-96 and TCP-AO

## Overview

This post documents a lab validation of **BGP Monitoring Protocol (BMP)** authentication on Junos.

The original objective was to validate standard BMP operation and then test whether **TCP Authentication Option (TCP-AO)** could be used to protect the BMP transport session.

During testing, the scope was expanded to compare several authentication methods exposed by the Junos BMP CLI:

```text
root@P-RT01# set routing-options bmp station OPENBMP authentication-algorithm ?
Possible completions:
  aes-128-cmac-96      Cipher-based Message Authentication Code (AES128) (96 bits)
  ao                   TCP Authentication Option
  hmac-sha-1-96        Hash-based Message Authentication Code (SHA1) (96 bits)
  md5                  Message Digest 5
```

The testing produced an interesting result:

* Standard BMP works correctly.
* Direct TCP-MD5 authentication on BMP works correctly.
* Keychain-based BMP authentication using `aes-128-cmac-96` fails during the `keyadmin` reload.
* Keychain-based BMP authentication using `ao` fails at the same point.
* With TCP-AO configured, TCP option 29 is not inserted into the actual BMP TCP session.

The results currently point towards an issue in the **BMP authentication-key-chain integration with `keyadmin`**, rather than a general BMP authentication problem.

---

# Lab Topology

The lab uses five Junos routers with an IS-IS and Segment Routing underlay.

For the BMP validation, the relevant nodes are P-RT01 and P-RT05.

```mermaid
flowchart LR
    R5["P-RT05<br/>Lo0: 5.5.5.5<br/>AS 65000<br/>Originates 192.0.2.5/32"]
    R1["P-RT01<br/>Lo0: 1.1.1.1<br/>AS 65000<br/>BMP Client: 172.18.18.100"]
    BMP["Ubuntu BMP Server<br/>172.18.18.6<br/>TCP/5000"]

    R5 <-->|iBGP| R1
    R1 -->|"BMP TCP/5000"| BMP
```

The test BGP session is:

```text
P-RT01: 1.1.1.1
P-RT05: 5.5.5.5
AS:     65000
```

P-RT05 originates:

```text
192.0.2.5/32
```

and P-RT01 successfully receives the route via iBGP.

---

# 1. Baseline BMP Configuration

P-RT01 was configured as an active BMP client.

```text
set routing-options bmp station OPENBMP initiation-message P-RT01-BMP-LAB
set routing-options bmp station OPENBMP local-address 172.18.18.100
set routing-options bmp station OPENBMP connection-mode active
set routing-options bmp station OPENBMP monitor enable
set routing-options bmp station OPENBMP route-monitoring pre-policy
set routing-options bmp station OPENBMP station-address 172.18.18.6
set routing-options bmp station OPENBMP station-port 5000
set routing-options bmp station OPENBMP statistics-timeout 60
```

The collector was configured on the Ubuntu server:

```text
172.18.18.6/24
```

P-RT01 uses:

```text
172.18.18.100/24
```

---

# 2. Initial BMP Connection Failure

Initially the BMP station remained in a connection retry state.

A packet capture showed:

```text
172.18.18.100.xxxxx > 172.18.18.6.5000: Flags [S]
172.18.18.6.5000 > 172.18.18.100.xxxxx: Flags [R.]
```

This proved that:

* P-RT01 could reach the Ubuntu server.
* Layer 2 connectivity was working.
* IP connectivity was working.
* TCP/5000 was reachable.
* The Ubuntu server was rejecting the connection because nothing was listening on TCP port 5000.

A temporary listener was therefore started:

```bash
sudo nc -lvnp 5000
```

Once Netcat was listening, the BMP session successfully established.

---

# 3. Full BMP Session Validation

A complete BMP session was captured.

The observed sequence was:

```text
TCP three-way handshake
        |
        v
BMP Initiation
        |
        v
BMP Peer Up
        |
        v
BMP Route Monitoring
        |
        v
IPv4 Unicast End-of-RIB
        |
        v
Periodic BMP Statistics Reports
```

---

## BMP Initiation

The initial BMP message identified the router and Junos software.

The payload included:

```text
P-RT01-BMP-LAB
P-RT01
Juniper Networks
mx2020
```

This confirmed that BMP version 3 initiation was operating correctly.

---

## BMP Peer Up

The BMP Peer Up message correctly reported the monitored iBGP session.

```text
Remote peer:      5.5.5.5
Remote AS:        65000
Remote Router-ID: 5.5.5.5

Local address:    1.1.1.1
Local AS:         65000
```

The Peer Up message also carried the original BGP OPEN messages.

---

## BMP Route Monitoring

BMP exported the test route:

```text
192.0.2.5/32
```

The embedded BGP UPDATE contained:

```text
NEXT_HOP:    5.5.5.5
LOCAL_PREF:  100
ORIGIN:      IGP
NLRI:        192.0.2.5/32
```

The BMP station was configured for:

```text
route-monitoring pre-policy
```

so this represented the pre-policy Adj-RIB-In view.

---

## End-of-RIB

Immediately following the initial route export, an IPv4-unicast End-of-RIB marker was observed.

The startup sequence therefore looked like:

```text
Peer Up
   |
   v
192.0.2.5/32 advertisement
   |
   v
End-of-RIB
```

---

## BMP Statistics

Periodic BMP Statistics Reports were received approximately every 60 seconds.

This corresponded with:

```text
statistics-timeout 60
```

The statistics showed:

```text
Adj-RIB-In routes = 1
Loc-RIB routes    = 1
```

This correlated with the single route received from P-RT05.

At this point, standard BMP functionality had been successfully validated.

---

# 4. TCP-AO Validation

The next objective was to protect the BMP TCP transport using TCP Authentication Option.

A TCP-AO keychain was created.

```text
set security authentication-key-chains key-chain BMP-AO description "BMP TCP-AO lab"
set security authentication-key-chains key-chain BMP-AO key 0 secret <SECRET>
set security authentication-key-chains key-chain BMP-AO key 0 start-time 2026-1-1.00:00:00
set security authentication-key-chains key-chain BMP-AO key 0 algorithm ao
set security authentication-key-chains key-chain BMP-AO key 0 ao-attribute send-id 10
set security authentication-key-chains key-chain BMP-AO key 0 ao-attribute recv-id 20
set security authentication-key-chains key-chain BMP-AO key 0 ao-attribute tcp-ao-option enabled
set security authentication-key-chains key-chain BMP-AO key 0 ao-attribute cryptographic-algorithm hmac-sha-1-96
```

The keychain was associated with the BMP station:

```text
set routing-options bmp station OPENBMP authentication-algorithm ao
set routing-options bmp station OPENBMP authentication-key-chain BMP-AO
```

---

# 5. TCP-AO Keychain Operational State

The keychain itself became operational.

```text
root@P-RT01> show security keychain detail

Keychain                 Active-ID        Next-ID       Transition  Tolerance
                       Send   Receive   Send   Receive
 BMP-AO                  0      0        None   None     None       3600 (secs)
  Id 0, Algorithm tcp-ao, State send-receive, Option basic
  Start-time Thu Jan  1 00:00:00 2026, Mode send-receive
```

This demonstrated that Junos recognised the keychain as an active TCP-AO key.

---

# 6. Generated TCP Authentication Binding

Junos also generated a corresponding entry in the runtime key database.

The relevant line was:

```text
tcpchain 5000 0.0.0.0 172.18.18.6 ao instance default BMP-AO
```

This appears to associate:

```text
TCP destination port: 5000
Remote destination:   172.18.18.6
Authentication:       AO
Routing instance:     default
Keychain:             BMP-AO
```

This was important because it showed that the Junos configuration generator understood the requested BMP TCP-AO association.

---

# 7. keyadmin Failure

However, every commit containing the BMP TCP-AO association produced:

```text
warning: Command exited: PID 44331, status 255, command keyadmin
error: failed to reload keyadmin database for /var/etc/keyadmin.conf
commit complete
```

Changing the shared secret produced the same result.

The issue was therefore not related to the password value.

---

# 8. TCP Packet Capture with AO Configured

A completely fresh BMP TCP connection was captured after applying the TCP-AO configuration.

The SYN looked like:

```text
172.18.18.100.64194 > 172.18.18.6.5000: Flags [S],
options [
    mss 1460,
    nop,
    wscale 1,
    timestamp,
    sackOK
]
```

There was no TCP Authentication Option.

TCP-AO should appear as TCP option Kind 29:

```text
Decimal: 29
Hex:     0x1d
```

No `0x1d` was present in the TCP options.

Instead, the TCP connection completed normally:

```text
P-RT01  ---- SYN ----> Ubuntu
P-RT01  <-- SYN-ACK -- Ubuntu
P-RT01  ---- ACK ----> Ubuntu
```

P-RT01 then immediately sent BMP data.

The result was therefore:

```text
TCP-AO configuration accepted:   YES
TCP-AO keychain active:          YES
BMP AO tcpchain generated:       YES
keyadmin reload:                 FAILED
TCP option 29 transmitted:       NO
Ordinary BMP TCP session:        ESTABLISHED
```

---

# 9. Isolating the keyadmin Failure

The BMP AO references were then removed while leaving the base configuration intact.

Without:

```text
authentication-algorithm ao
authentication-key-chain BMP-AO
```

a full commit succeeded:

```text
commit complete
```

There was also no BMP `tcpchain` entry.

The two statements were then restored:

```text
set routing-options bmp station OPENBMP authentication-algorithm ao
set routing-options bmp station OPENBMP authentication-key-chain BMP-AO
```

The `keyadmin` failure immediately returned:

```text
warning: Command exited: status 255, command keyadmin
error: failed to reload keyadmin database for /var/etc/keyadmin.conf
commit complete
```

and the following entry reappeared:

```text
tcpchain 5000 0.0.0.0 172.18.18.6 ao instance default BMP-AO
```

This isolated the problem to the BMP authentication keychain association.

---

# 10. AES-128-CMAC-96 Control Test

To determine whether the failure was specific to TCP-AO, another authentication algorithm exposed by the BMP CLI was tested.

A new keychain was created:

```text
set security authentication-key-chains key-chain BMP-AES description "BMP AES authentication test"
set security authentication-key-chains key-chain BMP-AES key 0 secret <SECRET>
set security authentication-key-chains key-chain BMP-AES key 0 start-time 2026-1-1.00:00:00
```

BMP was configured with:

```text
set routing-options bmp station OPENBMP authentication-algorithm aes-128-cmac-96
set routing-options bmp station OPENBMP authentication-key-chain BMP-AES
```

The configuration passed:

```text
commit check
```

However:

```text
commit full
```

again produced:

```text
warning: Command exited: PID 48976, status 255, command keyadmin
error: failed to reload keyadmin database for /var/etc/keyadmin.conf
commit complete
```

Junos generated:

```text
tcpchain 5000 0.0.0.0 172.18.18.6 aes-128-cmac-96 instance default BMP-AES
```

Therefore the same issue occurred with AES-128-CMAC-96.

This was a significant result because it demonstrated that the issue was **not unique to TCP-AO**.

---

# 11. Direct TCP-MD5 Control Test

The next test deliberately bypassed the authentication keychain mechanism.

The keychain configuration was removed and a static BMP authentication key was configured directly:

```text
set routing-options bmp station OPENBMP authentication-key <SECRET>
```

No separate:

```text
authentication-algorithm md5
```

statement was required.

In fact, Junos correctly rejected the combination:

```text
authentication-key
authentication-algorithm md5
```

with:

```text
May not be configured with authentication-key
```

The final direct MD5 configuration therefore used only:

```text
set routing-options bmp station OPENBMP authentication-key <SECRET>
```

---

# 12. TCP-MD5 Packet Capture

A fresh connection attempt was captured.

```text
172.18.18.100.59360 > 172.18.18.6.5000:
Flags [S],
options [
    mss 1460,
    wscale 1,
    timestamp,
    md5 shared secret not supplied with -M,
    can't check -
    aea7f3bd45ea59c3679e84cda29dfcb5
]
```

The raw TCP option showed:

```text
13 12 aea7 f3bd 45ea 59c3 679e 84cd a29d fcb5
```

This decodes as:

```text
0x13 = TCP option Kind 19
0x12 = 18-byte TCP option
16 bytes = TCP-MD5 signature
```

This conclusively proved that Junos was inserting TCP-MD5 authentication into the BMP TCP SYN.

---

# 13. Current Results

The results can be summarised as follows:

| Test                | Configuration              | Commit             | Runtime Result        |
| ------------------- | -------------------------- | ------------------ | --------------------- |
| Standard BMP        | No authentication          | Success            | BMP works             |
| Direct BMP TCP-MD5  | `authentication-key`       | Success            | TCP option 19 present |
| BMP AES-128-CMAC-96 | `authentication-key-chain` | `keyadmin` failure | Not operational       |
| BMP TCP-AO          | `authentication-key-chain` | `keyadmin` failure | TCP option 29 absent  |

---

# 14. Key Finding

The most important observation is that **BMP authentication itself is working**.

The direct MD5 test proves:

```text
BMP TCP authentication
       |
       v
Junos inserts TCP-MD5
       |
       v
TCP option 19 appears in SYN
```

The failure only appears when the BMP station uses:

```text
authentication-key-chain
```

The failing path therefore appears to be:

```text
BMP authentication-key-chain configuration
                |
                v
Junos generates tcpchain
                |
                v
/var/etc/keyadmin.conf
                |
                v
keyadmin reload
                |
                X
           status 255
```

---

# 15. Current Technical Conclusion

Based on the tests completed so far:

> Standard BMP operation is working correctly on the tested Junos platform. Direct BMP TCP-MD5 authentication also works correctly and is confirmed at packet level by TCP option Kind 19 in the SYN.

However:

> Keychain-based BMP authentication currently fails during the `keyadmin` runtime database reload. The same behaviour has been reproduced with both `aes-128-cmac-96` and TCP-AO.

For TCP-AO specifically:

* The CLI explicitly exposes `ao`.
* The TCP-AO keychain becomes operational.
* Junos generates an AO-specific BMP `tcpchain`.
* `keyadmin` fails to install the configuration.
* TCP option Kind 29 does not appear on the actual BMP connection.
* The BMP session falls back to an ordinary TCP connection.

The evidence therefore currently points towards a problem in the **BMP authentication-key-chain / keyadmin integration**, rather than a general BMP authentication failure.

---

# 16. Next Validation

The next useful control test is to configure TCP-AO on the existing iBGP session between P-RT01 and P-RT05.

```text
P-RT01
send-id 10
recv-id 20
        |
        | BGP TCP-AO
        |
P-RT05
send-id 20
recv-id 10
```

This will determine whether the TCP-AO implementation itself is healthy on the platform.

The expected outcomes are:

### BGP TCP-AO works

```text
BGP TCP-AO                       WORKS
BMP TCP-AO keychain              FAILS
```

This would strongly isolate the problem to BMP authentication-key-chain integration.

### BGP TCP-AO also fails

```text
BGP TCP-AO                       FAILS
BMP TCP-AO                       FAILS
```

This would indicate a broader TCP-AO or `keyadmin` issue on the tested software/platform.

---

# 17. Current Status

```text
Standard BMP                    PASS
BMP Initiation                  PASS
BMP Peer Up                     PASS
BMP Route Monitoring            PASS
BMP Statistics                  PASS
BMP direct TCP-MD5              PASS

BMP AES-128-CMAC-96 keychain    FAIL
BMP TCP-AO keychain             FAIL

Failure point:
keyadmin reload of the generated BMP tcpchain
```

Further testing will focus on determining whether this behaviour is a BMP-specific software defect, an implementation limitation, or a broader TCP-AO/keyadmin issue on the tested Junos release.
