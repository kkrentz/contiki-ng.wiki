# Overview

Coordinated sampled listening (CSL) is a standardized MAC protocol for IEEE 802.15.4 networks. The rationale of CSL is to send a stream of "wake-up frames" prior to an actual "payload frame". A wake-up frame essentially contains the time when the transmission of the payload frame will begin. This hint enables the receiver of a wake-up frame to sleep until the transmission of the payload frame is about to begin.

# Usage

This CSL implementation can be configured in one of two ways. First, it is possible to completely adhere to the standard. However, due to security vulnerabilities, this configuration is only meant for testing and research purposes. Second, it is possible to enable additional security measures that were developed at the [HPI](https://hpi.de).

In any case, it is first necessary to enable the asynchronous radio API by adding the following line to your `project-conf.h`.
```c
#include "cpu/cc2538/dev/cc2538-rf-async-autoconf.h"
```
This will enable the asynchronous radio API, which works without busy-waiting and hence operates much more energy-efficiently than the default radio API of Contiki-NG. Unfortunately, the asynchronous radio API is not yet available for all platforms, but only for CC2538-based platforms.

## Standards-Compliant Version

Furthermore, for the standards-compliant configuration, the following line has to be added to your `project-conf.h`
```c
#include "net/mac/csl/csl-autoconf.h"
```
It will automatically configure Contiki-NG's link layer.

Finally, in your Makefile, insert:
```
MAKE_MAC = MAKE_MAC_CSL
```
That's all.

## Secure Version

For the secure configuration, a bit of extra effort is necessary. The following two lines have to be added to your `project-conf.h`:
```c
#define CSL_CONF_COMPLIANT 0
#include "net/mac/csl/csl-autoconf.h"
```
and the following lines go to your Makefile:
```c
MAKE_MAC = MAKE_MAC_CSL
MODULES += os/net/security/akes
```

# Features

Unlike TSCH, CSL works without network-wide time synchronization and hence avoids many of the vulnerabilities of TSCH in the first place. CSL also has many advantages over ContikiMAC, the most important one being that CSL does not depend on clear channel assements (CCAs) to detect incoming transmissions. This makes CSL easier to configure and more resilient to interference than ContikiMAC. Additionally, the secure version of CSL has the following key features:
- Low base energy consumption, e.g., 0.5% duty cycle when waking up 8 times per second
- Low energy consumption at the sender side by learning the wake-up times of neighboring nodes
- Burst forwarding for better throughput
- Channel hopping for higher reliability
- Acknowledged broadcast frames for higher reliability
- High link layer security
  - Authentication of frames via pairwise session keys
  - Encryption of frames via pairwise session keys
  - Advanced replay protection, i.e., even delayed frames are recognized as replayed
  - Resistance to ding-dong ditching, i.e., injecting or replaying frames does not cause an increased energy consumption
  - Resistance to pulse-delay attacks, i.e., the learning of wake-up times is resistant to time synchronization attacks
  - Resilience to collision attacks, i.e., interfering with transmissions leads to less energy-consuming retransmissions compared to the standards-compliant version of CSL
  - Resistance to fragment duplication attacks, i.e., compromised nodes can not corrupt fragmented IPv6 packets of uncompromised nodes

# Code structure

- net/security/akes
  - Performs the establishment of pairwise session keys by means of predistributed cryptographic material
- net/mac/csl
  - Contains the actual MAC protocol

# Further Reading

- The [IEEE 802.15.4-2015](https://ieeexplore.ieee.org/document/7460875/) radio standard contains a detailed explanation of CSL
- A paper about the secure Version of CSL (still under review and not yet published)