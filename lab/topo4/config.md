# configuration for r1

    cat << EOF | sudo tee /etc/netplan/02_net.yaml
    network:
        version: 2
        tunnels:
            vxlan10:
                mode: vxlan
                local: 10.1.255.1
                id: 10
                mac-learning: false
                port: 4789
        bridges:
            br10:
                dhcp4: no
                dhcp6: no
                interfaces:
                - vxlan10
                - eth2
                accept-ra: no
    EOF

## FRR

    router bgp 4200000001
        bgp router-id 10.1.255.1
        no bgp default ipv4-unicast
        neighbor 10.1.255.3 remote-as 4200000001
        neighbor 10.1.255.3 update-source lo
        !
        address-family l2vpn evpn
            neighbor 10.1.255.3 activate
            advertise-all-vni
            vni 10
                rd 10.1.255.1:10
                route-target import 65000:10
                route-target export 65000:10
            exit-vni
        exit-address-family
    exit


# configuration for r3

    cat << EOF | sudo tee /etc/netplan/02_net.yaml
    network:
        version: 2
        tunnels:
            vxlan10:
                mode: vxlan
                local: 10.1.255.3
                id: 10
                mac-learning: false
                port: 4789
        bridges:
            br10:
                dhcp4: no
                dhcp6: no
                interfaces:
                - vxlan10
                - eth2
                accept-ra: no
    EOF

## FRR

    router bgp 4200000001
        bgp router-id 10.1.255.3
        no bgp default ipv4-unicast
        neighbor 10.1.255.1 remote-as 4200000001
        neighbor 10.1.255.1 update-source lo
        !
        address-family l2vpn evpn
            neighbor 10.1.255.1 activate
            advertise-all-vni
            vni 10
                rd 10.1.255.3:10
                route-target import 65000:10
                route-target export 65000:10
        e   xit-vni
        exit-address-family
    exit


