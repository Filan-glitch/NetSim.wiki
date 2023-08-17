# Abstraction Level

## Packages

We devided our packages into two parts. First all headers and second the data which are send by a client. Usually the whole package is send as a byte array. In our case the package data is represented as classes and stored in a QVector. Furthermore every protocol consists of a QVector which stores the headerattributes. Every headerattribute has a value, a size in bit and a name. Lastly the content data is stored in a seperate QVector<quint8>.

## Checksums

The abstraction of the packets means that the checksums are not calculated correctly. Additionaly when the package is changed while traversing the network the checksum does not get calculated again. The checksum also do not get validated.

## IP Address distribution

IP Addresses are set randomly with the following structure: In a local network the subnetmask is 255.255.255.0. The routers default IP address always ends with a 1 and it gets incremented by one for every host. The router also has a random global IP Address.

## MAC Address

Every device in our network has a randomly set MAC Address.

## DNS

We only have one DNS-Server which possesses all domain resolutions within the network.

Authoritative Nameservers and additional records are not settable.

Transaction ID's are set randomly but are not considered in the response.

The formating of the answer records is not correct.

## HTTP

In the request we only set the method, uri and version nothing else.

In the response we only set the version, code, phrase and content-type, while the content-type is always set to "text/html".

## TCP

We do not use any options inside the TCP protocol, this also means that the data offset is always set to 0.

Only the flags ACK, PSH, FIN and SYN can be set every other is always 0.

Headerlength is always set to 5.

Urgentpointer is always set to 0.

Sequenz- and Acknowledgment numbers are not correctly calculated.

###We did not implement the TCP Flow and Congestion Control!

## UDP

The UDP Headerlenght only calculates the length of the UDP Header and the content header in our case the HTML File and does not consider the HTTP headerlength.

## IP

We only implemented IPv4.

The headerlength is always set to 5.

The type of service is always set to 0.

We do not provide IP-Fragmentation and therefore fragment offset and the fragment flags are always 0.

## Ethernet II

Everything is as usual.

## Caches

Caches are permanent, ttl is not considered.

ARP is not implemented therefore arp-caches are set at the beginning.

## Operation System

The structure of the operating system is generally abstracted.

## Cables

Cables are represented as maps from MAC Addresses to pointers to the next networkmember.