## networks

- `172.18.0.0/15`
  - vpc ap-northeast-1 `172.18.0.0/16` (vpc.ops.kosendj-bu.in)
    - az1 `172.18.0.0/18`
      - az1-public `172.18.0.0/20`
      - az1-private `172.18.16.0/20`
    - az2 `172.18.64.0/18`
      - az2-public `172.18.64.0/20`
      - az2-private `172.18.80.0/20`
  - box `172.19.0.0/16` (box.ops.kosendj-bu.in)
    - management `172.19.224.0/19` vlan=1 port=2T,5T
    - servers `172.19.128.0/19` vlan=100 port=2T,4U,5T
    - clients `172.19.0.0/19` vlan=200 port=2T,3U,5T
    - public (DHCP) vlan=900 port=1U,2T,5T

## switch

- moa
  - port:1 public; pvid=900
  - port:2 management; pvid=900 _public_
  - port:3 client; pvid=200
  - port:4 server; pvid=100
  - port:5 operation; pvid=1