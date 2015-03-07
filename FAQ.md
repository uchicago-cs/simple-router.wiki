### How do I access the fields of an Ethernet/ARP/Header?

Let's assume variable `buf` is a `uint8_t *` pointing to the raw Ethernet packet. To access the Ethernet header, you just need to cast this variable to `sr_ethernet_hdr_t*` (defined in sr_protocol.h):

    sr_ethernet_hdr_t *ehdr = (sr_ethernet_hdr_t *) buf;

To access the IP header, you need to cast the variable to `sr_ip_hdr_t*`, but being careful to account for the Ethernet header that precedes the IP header:

    sr_ip_hdr_t *iphdr = (sr_ip_hdr_t *)(buf + sizeof(sr_ethernet_hdr_t));

Similarly for ARP:

    sr_arp_hdr_t *arphdr = (sr_arp_hdr_t *)(buf + sizeof(sr_ethernet_hdr_t));

### Do we need to consider the Preamble, SFD, and CRC bytes when handling/sending ethernet packets?

No. `sr_handlepacket` delivers Ethernet packets without the preamble, the Start Frame Delimiter, or the CRC.

### When I try to run my solution I get error `"connect: Network is unreachable"`

Try restarting mininet and POX in your EC2 instance.

### I'm receiving 42-byte Ethernet frames. Aren't Ethernet frames supposed to be at least 60 bytes long (not including the CRC)?

Mininet does not enforce the minimum Ethernet frame size. So, if you see this:

    Received packet of length 42

That is likely an Ethernet frame with an ARP payload (14 bytes for the Ethernet header + 28 bytes for the ARP packet = 42 bytes total)

### How about sending ARP replies/requests? Do I need to worry about making sure the payload of the Ethernet frame has at least 46 bytes?

No, you can send Ethernet frames with a payload size less than 46 bytes. In a real Ethernet implementation, the OS would simply pad the payload to make it be at least 46 bytes.


### I get an error message saying `** Error: packet is wayy to short`. Didn't you just say Mininet doesn't enforce the minimum Ethernet frame size?

Yes, I did. That error message is generated when you call `sr_send_packet` with a packet that is smaller than an Ethernet header (as specified in the `len` parameter). If you're using `sizeof` to compute the value of that parameter, make sure you're computing the size of the header structs, not the size of a *pointer* to the struct.

