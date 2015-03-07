Some of the questions/answers in this FAQ are taken or adapted from a [FAQ](http://web.archive.org/web/20111006034732/http://www.cs.arizona.edu/classes/cs525/fall11/project/assignments/sr_faq.html) for an earlier version of this assignment.

## Ethernet

### How do I access the fields of an Ethernet/ARP Header?

Let's assume variable `buf` is a `uint8_t *` pointing to the raw Ethernet packet. To access the Ethernet header, you just need to cast this variable to `sr_ethernet_hdr_t*` (defined in sr_protocol.h):

    sr_ethernet_hdr_t *ehdr = (sr_ethernet_hdr_t *) buf;

To access the IP header, you need to cast the variable to `sr_ip_hdr_t*`, but being careful to account for the Ethernet header that precedes the IP header:

    sr_ip_hdr_t *iphdr = (sr_ip_hdr_t *)(buf + sizeof(sr_ethernet_hdr_t));

Similarly for ARP:

    sr_arp_hdr_t *arphdr = (sr_arp_hdr_t *)(buf + sizeof(sr_ethernet_hdr_t));

### Do we need to consider the Preamble, SFD, and CRC bytes when handling/sending ethernet packets?

No. `sr_handlepacket` delivers Ethernet packets without the preamble, the Start Frame Delimiter, or the CRC.

### I'm receiving 42-byte Ethernet frames. Aren't Ethernet frames supposed to be at least 60 bytes long (not including the CRC)?

Mininet does not enforce the minimum Ethernet frame size. So, if you see this:

    Received packet of length 42

That is likely an Ethernet frame with an ARP payload (14 bytes for the Ethernet header + 28 bytes for the ARP packet = 42 bytes total)

### How about sending ARP replies/requests? Do I need to worry about making sure the payload of the Ethernet frame has at least 46 bytes?

No, you can send Ethernet frames with a payload size less than 46 bytes. In a real Ethernet implementation, the OS would simply pad the payload to make it be at least 46 bytes.


### I get an error message saying `** Error: packet is wayy to short`. Didn't you just say Mininet doesn't enforce the minimum Ethernet frame size?

Yes, I did. That error message is generated when you call `sr_send_packet` with a packet that is smaller than an Ethernet header (as specified in the `len` parameter). If you're using `sizeof` to compute the value of that parameter, make sure you're computing the size of the header structs, not the size of a *pointer* to the struct.

## IP


### Do I have to handle Muticast, fragmentation, or IP options?

No.


### Do I have to check/decrement the TTL in the IP header if the packet is addressed to one of the router's interfaces?

No you don't, and you shouldn't. Otherwise you may see duplicate answers from traceroute at the last hop.

Section 4.2.2.9 of the [RFC 1812](https://tools.ietf.org/html/rfc1812) (Requirements for IP Version 4 Routers) states:

> "Note in particular that a router MUST NOT check the TTL of a packet except when forwarding it."

## ICMP


### If I generate an ICMP message, what is the right TTL to use?

There is no "right" value. However, 64 is a good choice.


### Do I have to generate ICMP Host Unreachable messages for ICMP packets?

For regular ICMP packets (such as ping packets destined for an application server) yes, you do. For ICMP error messages (such as Host Unreachable messages), no, you do not. While  [RFC 792](https://tools.ietf.org/html/rfc792) states that ICMP messages should not be sent about ICMP messages, later RFCs (particularly  [RFC 1812](https://tools.ietf.org/html/rfc1812) and  [RFC 1122](https://tools.ietf.org/html/rfc1122)) have qualified that point, stating instead that ICMP messages should not be sent as a result of receiving ICMP error messages. This distinction allows hosts to be notified in the event of an actual error (such as a ping packet being ignored), but prevents the network from being spammed with error messages flying back and forth in response to other errors.

### What source address should I use when responding with a port unreachable?

Use the destination address of the packet you are responding to.



## Miscellaneous

### When I try to run my solution I get error `"connect: Network is unreachable"`

Try restarting mininet and POX in your EC2 instance.

### Which types of checksums (TCP/UDP/ICMP/IP) do we have to verify/calculate?

There are three types of checksums:

* IP Checksums - All IP packets have these and for any forwarded/generated IP packet you have to verify/calculate it.
* TCP/UDP checksum - this is an end-to-end checksum that you don't have to worry about. Due to the way it is calculated IP header modifications won't change its value.
* ICMP Checksum - You should verify/calculate this for ICMP messages that you receive/send (but *not* for ICMP message that you forward, these should be treated as IP packets only). For details on how to do this see [RFC 792](https://tools.ietf.org/html/rfc792).
