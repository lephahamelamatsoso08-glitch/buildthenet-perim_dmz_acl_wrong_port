# Portal and DMZ app unreachable after a DMZ rule rewrite

BuildTheNet · Verified

ATL-DMZ-Web answers HTTPS and ping. SSH and plain HTTP stay blocked.

## Objective

ATL-DMZ-Web is reachable on HTTPS from the office and from the internet · Preserve diagnostic ping to the DMZ. Block SSH and plain HTTP

## Starting state

The DMZ access list on ATL-RTR-EDGE was rewritten from a template for a different application. Since then the customer portal (203.0.113.219) and the internal DMZ app (172.16.86.50) both time out, from the internet and from the office alike. ATL-DMZ-Web still answers ping. Design: ACL 120 inbound on Gi0/0 is the office egress policy (web, DNS and ping out; no SSH). ACL 130 outbound on Gi0/1 guards the DMZ (HTTPS and ping to 172.16.86.50 only). ATL-DMZ-Web is published as 203.0.113.219; the office is overloaded onto 203.0.113.218.

## Commands and actions

    ATL-RTR-EDGE# enable
    ATL-RTR-EDGE# configure terminal
    ATL-RTR-EDGE# no access-list 130
    ATL-RTR-EDGE# access-list 130 permit tcp any host 172.16.86.50 eq 443
    ATL-RTR-EDGE# access-list 130 permit icmp any host 172.16.86.50 echo
    ATL-RTR-EDGE# access-list 130 deny ip any any
    ATL-RTR-EDGE# interface Gi0/1
    ATL-RTR-EDGE# ip access-group 130 out
    ATL-RTR-EDGE# exit
    ATL-RTR-EDGE# end
    ATL-RTR-EDGE# show access-lists 130
    ATL-Office-PC-2# en
    ATL-Office-PC-2# https://172.16.86.50
    ATL-Office-PC-2# en
    ATL-Office-PC-2# ping 172.16.86.50

## Final verified state

ATL-DMZ-Web answers HTTPS and ping. SSH and plain HTTP stay blocked.

Skills practiced — Incident response, HTTPS, ICMP, SSH, HTTP

491 s · 40 XP · 2 day streak

https://www.buildthenet.io/live
