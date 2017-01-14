#OpenVPN and iroute

This post will demostrate how to use the iroute to route taffic after different openvpn clients.

#The problem

![two clients with different after network](https://github.com/bali2016/docker-openvpn-client/blob/master/examples/iroute.png)

In the above topology, openvpn server, client1 and client2 are docker containers running on three hosts, and client1 and client2 build vpn tunnel with the vpn server, and after each client1 and client2 exsits one private network (client1: 10.0.0.0/24, client2: 20.0.0.0/24). And we want those two private network can be reachable from each other.

And we use the docker openvpn to build and setup this toplogoy.

#Configure steps

## On the server host

### 1. Generate Master CA, Root CA, client1 CA, client2 CA

* Pick a name for the `$OVPN_DATA` data volume container, it will be created automatically.

        OVPN_DATA="ovpn-data"

* Initialize the `$OVPN_DATA` container that will hold the configuration files and certificates

        docker volume create --name $OVPN_DATA
        docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn ovpn_genconfig -u udp://VPN.SERVERNAME.COM # can set the ovpn_server host ip address
        docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn ovpn_initpki

* Generate a client certificate without a passphrase for client1

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn easyrsa build-client-full client1 nopass

* Retrieve the client configuration with embedded certificates for client1

        docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn ovpn_getclient client1 > client1.ovpn

* Generate a client certificate without a passphrase for client2 

        docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn easyrsa build-client-full client2 nopass

* Retrieve the client configuration with embedded certificates for client2

        docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn ovpn_getclient client2 > client2.ovpn

Then we can check the CAs and server configure files:

    $sudo ls /var/lib/docker/volumes/ovpn-data/_data/ -l
    total 40
    drwxr-xr-x 2 root root 4096 Jan 11 05:51 ccd
    drwxr-xr-x 3 root root 4096 Jan 10 03:16 clients
    -rwxr-xr-x 1 root root  945 May 16  2016 down.sh
    -rw-r--r-- 1 root root  741 Jan 11 06:13 openvpn.conf
    -rw-r--r-- 1 root root  597 Jan 10 09:40 ovpn_env.sh
    drwx------ 6 root root 4096 Jan 11 03:25 pki
    -rwxr-xr-x 1 root root 2594 May 16  2016 up.sh

And two clients configureation files are like this:

    $ ls -l *.ovpn
    -rw-rw-r-- 1 vagrant vagrant 4860 Jan 11 03:26 client1.ovpn
    -rw-rw-r-- 1 vagrant vagrant 4860 Jan 11 03:26 client2.ovpn
    -rw-rw-r-- 1 vagrant vagrant 4856 Jan  9 05:38 CLIENTNAME.ovpn

###2. Edit server configuration file

    $ sudo vim /var/lib/docker/volumes/ovpn-data/_data/openvpn.conf
    server 192.168.255.0 255.255.255.0
    verb 3
    key /etc/openvpn/pki/private/VPN.SERVERNAME.COM.key
    ca /etc/openvpn/pki/ca.crt
    cert /etc/openvpn/pki/issued/VPN.SERVERNAME.COM.crt
    dh /etc/openvpn/pki/dh.pem
    tls-auth /etc/openvpn/pki/ta.key
    key-direction 0
    keepalive 10 60
    persist-key
    persist-tun
    duplicate-cn  <<<< make sure clients have different tunl ip address
    client-to-client  <<<< clients can access to each other
    
    proto udp
    # Rely on Docker to do port mapping, internally always 1194
    port 1194
    dev tun0
    status /tmp/openvpn-status.log
    
    user nobody
    group nogroup
    
    ### Route Configurations Below   <<<< add route locally that two private networks should go through tunl
    route 10.0.0.0 255.255.255.0
    route 20.0.0.0 255.255.255.0
    
    ### Push Configurations Below
    push block-outside-dns
    push dhcp-option DNS 8.8.8.8
    push dhcp-option DNS 8.8.4.4
    
    ### Extra Configurations Below

###3. Start openvpne server

    docker run -v $OVPN_DATA:/etc/openvpn -d -p 1194:1194/udp --cap-add=NET_ADMIN kylemanna/openvpn

###4. Create client configuration in ccd

Because openvpn server only has one tun interface for all vpn clients, so we need to tell vpn server which vpn tunnel should go when routing private network (10.0.0.0/24, 20.0.0.0/24)

* create client1 

        $ sudo vim /var/lib/docker/volumes/ovpn-data/_data/ccd/client1 
        iroute 10.0.0.0 255.255.255.0  # add iroute to tell vpn server 10.0.0.0/24 network is after client1

* create client2

        $ sudo vim /var/lib/docker/volumes/ovpn-data/_data/ccd/client2
        iroute 20.0.0.0 255.255.255.0  # add iroute to tell vpn server 20.0.0.0/24 network is after client2

After create client configuration files, once there is any client connects to the vpn server, server will match the common name of the client with the files name under ccd/. If files is matched, then the configurations will be set. 

## On client1 host

###1. Pick a name for the `$OVPN_DATA` data volume container, and create docker volume

        $ OVPN_DATA="ovpn-data"
        $ docker volume create --name $OVPN_DATA

###2. Copy and paste the client1.ovpn file from server host

        $ sudo scp server@server_host_ip:~/client1.ovpn /var/lib/docker/volumes/ovpn-data/_data

###3. Edit the client1.ovpn

        $ sudo vim /var/lib/docker/volumes/ovpn-data/_data/client1.ovpn
        client
        nobind
        dev tun
        key-direction 1
        remote-cert-tls server
        
        remote vpn_server_host_ip 1194 udp
        
        route 20.0.0.0 255.255.255.0  <<<< set route to the 20.0.0.0/24 through tun

        
        <key>
        ....

###4. Start ovpn client
      $ docker run -v $OVPN_DATA:/etc/openvpn --cap-add=NET_ADMIN -d bali2014/openvpn-client ovpn_client_run --config /etc/openvpn/client1.ovpn 

###5. Set iptables
      iptables -t nat -A POSTROUTING -s 192.168.255.0/24 -i tun0 -j MASQUERADE

## On client2 host

###1. Pick a name for the `$OVPN_DATA` data volume container, and create docker volume

        $ OVPN_DATA="ovpn-data"
        $ docker volume create --name $OVPN_DATA

###2. Copy and paste the client2.ovpn file from server host

        $ sudo scp server@server_host_ip:~/client2.ovpn /var/lib/docker/volumes/ovpn-data/_data

###3. Edit the client2.ovpn

        $ sudo vim /var/lib/docker/volumes/ovpn-data/_data/client2.ovpn
        client
        nobind
        dev tun
        key-direction 1
        remote-cert-tls server
        
        remote vpn_server_host_ip 1194 udp
        
        route 10.0.0.0 255.255.255.0  <<<< set route to the 10.0.0.0/24 through tun

        
        <key>
        ....

###4. Start ovpn client

      $ docker run -v $OVPN_DATA:/etc/openvpn --cap-add=NET_ADMIN -d bali2014/openvpn-client ovpn_client_run --config /etc/openvpn/client2.ovpn 

###5. Set iptables
      iptables -t nat -A POSTROUTING -s 192.168.255.0/24 -i tun0 -j MASQUERADE

# Test

##On the server, check the vpn status

         vagrant@server:~$ docker ps
         CONTAINER ID        IMAGE                 COMMAND             CREATED             STATUS              PORTS                           NAMES
         27fe761b35e3        ovpn-server-tcpdump   "ovpn_run"          4 hours ago         Up 2 hours          0.0.0.0:1194->1194/udp   awesome_khorana
         vagrant@server:docker exec -it 27fe761b35e3 bash               
         bash-4.3# ovpn_status                                                                                                                                                                       
         client1,20.0.0.1:60135,61797,62032,Wed Jan 11 06:14:06 2017
         ROUTING TABLE
         Virtual Address,Common Name,Real Address,Last Ref
         10.10.10.0/24,client1,100.0.0.1:60135,Wed Jan 11 06:14:06 2017
         192.168.255.6,client1,100.0.0.1:60135,Wed Jan 11 06:15:27 2017
         20.0.0.0/16,client2,100.0.0.104:43755,Wed Jan 11 06:14:14 2017
         192.168.255.10,client2,100.0.0.104:43755,Wed Jan 11 06:17:10 2017
         GLOBAL STATS
         Max bcast/mcast queue length,1
         END

##Ping each other from clients
         vagrant@client1:~$ docker ps
         CONTAINER ID        IMAGE                     COMMAND                  CREATED             STATUS              PORTS               NAMES
         9c3b38669402        bali2014/openvpn-client   "ovpn_client_run --co"   4 hours ago         Up 2 hours                              mad_bhabha
         vagrant@client1:~$ docker exec -it 9c3b38669402 bash
         bash-4.3# route -n                                                                                                                                                                          
         Kernel IP routing table
         Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
         0.0.0.0         192.168.200.1   0.0.0.0         UG    0      0        0 eth0
         20.0.0.0        192.168.255.5   255.255.0.0     UG    0      0        0 tun0
         10.0.0.0        0.0.0.0         255.255.255.0   U     0      0        0 eth0
         192.168.255.0   192.168.255.5   255.255.255.0   UG    0      0        0 tun0
         192.168.255.5   0.0.0.0         255.255.255.255 UH    0      0        0 tun0
         bash-4.3# ping 20.0.0.0.2
         PING 172.17.0.2 (172.17.0.2): 56 data bytes
         64 bytes from 20.0.0.0.2: seq=0 ttl=64 time=1.897 ms
         64 bytes from 20.0.0.0.2: seq=1 ttl=64 time=1.908 ms
         64 bytes from 20.0.0.0.2: seq=2 ttl=64 time=1.956 ms
         ^C
         --- 20.0.0.0.2 ping statistics ---
         3 packets transmitted, 3 packets received, 0% packet loss
         round-trip min/avg/max = 1.897/1.920/1.956 ms
         bash-4.3# 

#Reference
[openvpn iroute](http://backreference.org/2009/11/15/openvpn-and-iroute/)

