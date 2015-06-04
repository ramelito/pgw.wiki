## Preface

Broadband access business for service providers closely connected with payment gateway problem. In a nutshell the problem is to maintain a prefix list of payment gateway IP addresses. Operations department rather frequently addresses this problem with provisioning BNG boxes with prefix lists and maintaining them up to date on a constant basis with some kind of automation (e.g. pushing updates via console). Long prefix lists containing hundreds of IP addresses can easily cause BNG ASIC memory starvation. So this leads to spending memory on subscriber free service instead of spending it on value-added ones.

Obviously, using BNG box as a firewall is not a good idea for business and it would be great to solve this problem in the most convenient and scalable way.

## Old School

There is one old school way to address this problem with transparent proxy, e.g. squid-cache. From the BNG perspective packets from blocked subscriber now forwarded to specific interface or hop. Here it is worth to note that BNG should redirect web traffic only, all other traffic should be dropped to decrease network load on proxy.

Using iptables destination NAT web traffic is transparently redirected to the proxy for processing. Proxy on its side looks into HTTP Request fields and by URL or domain name determines whether to pass through  packet or land user request to special information page. So far, so good. "Open-garden" rules containing valid URLs and domain names maintained in one place are better than prefix list with hundreds of IP addresses. But something is definitely not considered in this scenario. The answer is HTTPS.

Payment gateways to accept payments use HTTPS, so transparent web proxy cannot be used. To overcome this, one can land user request to information page with instructions how to configure proxy for his browser. Looks ugly, right? It is not a right way to involve subscriber into service provider operations.

Until now the problem has a solution, but not the best one.

## BGP

If one must maintain prefix lists containing "open-garden" prefixes on the box may be is there any option (except RADIUS, of course) to receive them from external system and to use for traffic classification? The answer 'yes' and 'no' simultaneously. Strictly speaking this option does exist for limited number of BNGs. Technically routers can set special tag on prefixes received from BGP peer and then match it in the subscriber classifier list.

Regarding the software capable to announce BGP prefixes with manually defined attributes, [ExaBGP] might be an excellent choice. Combined with [BGPAPI] it becomes nothing more than special plugin for some sort of SDN controller.

The solution does not look ugly. It uses well known protocol, has physical separation of the network control plane from the forwarding plane and pretends to be an SDN solution. The only drawbacks are a limited number of vendors supporting this approach and tricky configuration stuff on a BNG.

## PGW VNF

The way domain names  become prefixes before to be announced to peers was not considered in previous part. Nevertheless, this is one of a key point of a solution named payment gateway virtual network function. Naturally there is no magic, prefixes come from DNS A records and then programmed into Linux iptables (2). Comparing to 'BGP'-enabled solution traffic processing occur in the VM rather than on a BNG. The only action BNG should perform is to send packets to VNF. There might be several options, e.g. next-hop or next-interface action. Refer to the diagram below, showing packet flows.

```
                                               NFV-O                   
                                               REST                    
                                          (1)  ^   +                   
                                               |   |                   
                                               |   |                   
                                              ++---v+                  
                                              |     |ETH0              
                                              |     |                  
                           (5)          +-----+-----+------+      ETH2 
                      +----------------->                  |      +---+
                      |         (6)     |NGINX             |      |   |
                      |  +--------------+                  |      |   |
                      |  |              +------------------+      |   |
          ETH1        |  |              |GUNICORN          |      +-^-+
   (3)    +-----------+--v----+         |                  |        |  
+--------->   || NAT          |         +------------------+        |  
          |   || PREROUTING   |  (2)    |FLASK APP         |        |  
<---------+   ||              <---------+                  |        |  
   (7)    +-----------+-------+         +------------------+        |  
                      |                                             |  
                      |                                             |  
                      |               (4)                           |  
                      +---------------------------------------------+  
```
PGW VNF has 3 network interfaces. Inbound interface (eth1), outbound interface (eth2) and management interface eth0. Management interface is used to peer with [NFV-O] (1), subscriber traffic is supposed to arrive on eth1 (3) and eth2 is an interface to the next VNF or Internet. 

To handle web traffic that is not destined for payment gateways PGW VNF uses destination NAT and transparently redirects it to the web-server (5). The web-server may be either local or remote. In case of remote one the local web-server have to be configured to return HTTP code 302 for URL redirection (6). Subscriber receives (7) new URL and lands on a service provider portal page.

Packets destined to the DNS or payment gateways (4) are accepted and forwarded from eth1 to eth2 for further processing. 

As one can notice the solution is rather simple but at the same time it is robust, scalable and operations friendly.

For the detailed description of the REST API and the code source please refer [PGW VNF] on Github.

## Summary

The problem of payment gateway access for the blocked subscribers is quite relevant for service providers in Russia. Having long list of payment gateways to be maintained directly on the BNGs leads to operations hell. This article is an attempt to show how a network engineer can simplify his life using different DevOps methods and the old good stuff like BGP or iptables.

[ExaBGP]:https://github.com/Exa-Networks/exabgp
[BGPAPI]:https://github.com/abh/bgpapi
[NFV-O]:https://github.com/nfvlabs/openmano/wiki
[PGW VNF]:https://github.com/ramelito/pgw