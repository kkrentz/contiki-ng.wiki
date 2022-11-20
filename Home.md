# CSL

CSL is a standardized MAC protocol for IEEE 802.15.4 networks. Its rationale is to send a stream of wake-up frames prior to an actual payload frame. Each wake-up frame essentially contains the time when the transmission of the payload frame will begin. This hint enables the receiver of a wake-up frame to sleep until the transmission of the payload frame is about to begin. CSL is, e.g., used in Thread, the foundation of Matter. Note that this CSL implementation is currently limited to the configuration `macCslInterval=0`. This is the most energy-efficient configuration of CSL since it obviates data request frames and enables shorter periodic wake ups.

# Usage

There are two main ways to use this CSL implementation. First, it is possible to completely adhere to the standard. However, due to security vulnerabilities (even when enabling IEEE 802.15.4 security), this configuration is only meant for testing and research purposes. Second, it is possible to enable additional security measures.

## Standards-Compliant Version

For the standards-compliant configuration, add the following line to your `project-conf.h`
```c
/* auto-configures the MAC layer */
#include "net/mac/csl/csl-autoconf.inc"
```

Finally, in your Makefile, insert:
```
MAKE_MAC = MAKE_MAC_CSL
```

## Secure Version

For the secure configuration, add the following two lines to your `project-conf.h`:
```c
#define CSL_CONF_COMPLIANT 0
#include "net/mac/csl/csl-autoconf.inc"
#define AKES_SINGLE_CONF_KEY { 0x00 , 0x01 , 0x02 , 0x03 , \
                               0x04 , 0x05 , 0x06 , 0x07 , \
                               0x08 , 0x09 , 0x0A , 0x0B , \
                               0x0C , 0x0D , 0x0E , 0x0F }
```
and the following lines to your Makefile:
```c
MAKE_MAC = MAKE_MAC_CSL
MODULES += os/services/akes
```

## ML-based Channel Hopping

For better reliability (at the cost of higher latencies), enable ML-based channel hopping:
```c
#define CSL_CHANNEL_SELECTOR_CONF_WITH_D_UCB 1
```
By default, blind channel hopping is used.

## Troubleshooting

Two parameters might need to be adapted to your radio environment:

```c
/* If the CCA threshold is too low, IEEE 802.15.4 nodes may end up sending never. */
#define CSL_CONF_CCA_THRESHOLD (-70) /* dBm */
/* The output power controls the communication range. */
#define CSL_CONF_OUTPUT_POWER (0) /* dBm */
```

# Features

The secure version of CSL features:
- Low base energy consumption, e.g., 0.5% duty cycle when waking up eight times per second
- Low energy consumption at the sender side by learning the wake-up times of neighboring nodes, as well as the clock drifts compared to neighboring nodes
- Burst forwarding for better throughput
- (ML-based) channel hopping and acknowledged broadcast frames for higher reliability
- High MAC layer security
  - Authentication and encryption of frames via pairwise session keys
  - Strong freshness, i.e., even delayed frames are recognized as replayed
  - Denial-of-sleep-resilient medium access control and pairwise session key establishment

# Code structure

- [os/services/akes](https://github.com/kkrentz/contiki-ng/tree/master/os/services/akes)
  - Contains the adaptive key establishment scheme (AKES)
- [os/net/mac/csl](https://github.com/kkrentz/contiki-ng/tree/master/os/net/mac/csl)
  - Contains the CSL MAC protocol

# Supported Platforms

- CC2538-based platforms
- [Cooja](https://github.com/kkrentz/cooja) motes

# TODOs

- Skip wake-up sequence when communicating with always-on nodes
- Autoconfigure CCA threshold and output power

# Further Reading
- [Standards-compliant CSL](https://ieeexplore.ieee.org/document/9144691)
- [Secure CSL](https://doi.org/10.25932/publishup-43930)