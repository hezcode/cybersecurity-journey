# What happens when I open a website
I opened my browser, typed in a domain, hypothetically - `www.example.com`. which hypothetically sits on IP address: `192.0.2.10`. From the moment when I typed in this domain up until the moment when the page finally loads on my screen, a series of events takes place from my PC, through my router to my ISP, DNS and the server where this domain is hosted and this is what I will be talking about in this write-up.

## DNS LOOK-UP
When I type in this domain and hit enter, my browser/device checks if we have the IP address cached, if it doesn't, the question is passed on to my ISP's Recursive DNS server, which check if it also has the IP address of this domain cached or not, if it also doesn't have it cached, a DNS look-up is initiated to the root server, the .com Top-level-domain and then the Authoritative DNS server, which is the nameserver, one at a time. The root server and .com TLD point to the next server, and the Authoritative DNS server provides the IP address and sends it to the recursive DNS server which caches it and passes it on to my browser.
**NOTE**: DNS look-up usually happens only when a domain is initially visited or when the TTL of an already visited domain's cached IP address has expired. So subsequent visit to this website will not require a DNS look-up until the TTL for the cached IP address elapses.

## TCP Handshake & TLS Connection
Once the IP address is known, a TCP handshake is initiated between my browser and the server, which is usually a three-way handshake commonly known as SYN, SYN-ACK, ACK . The moment this handshake is completed, a TLS connection is established for a secure/encrypted communication between my browser and that server which can either be one round trip (TLS 1.3) or two round trips (TLS 1.2). A certificate is being sent from server to my browser during this period of establishing a TLS connection so my browser can sure that we are actually securely talking to `www.example.com`.

## HTTP & Rendering
The moment a TLS connection is established, my browser sends a `GET` request to the server, and in turn, the server responds with status code, headers and HTML. My browser reads the HTML, and then requests for CSS, javascript and draws the page.

## What I still don't understand:
1. How to understand and analysis packets of data on wireshark