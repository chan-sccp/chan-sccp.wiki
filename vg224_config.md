    Current configuration : 5403 bytes
    !
    version 15.1
    no service pad
    service timestamps debug datetime msec
    service timestamps log datetime msec
    service password-encryption
    !
    hostname testvg224ahmet
    !
    boot-start-marker
    boot system slot0:vg224-i6k9s-mz.151-2.T1-2.bin
    boot-end-marker
    !
    !
    !
    no aaa new-model
    crypto pki token default removal timeout 0
    !
    !
    ip source-route
    ip cef    
    no ip domain lookup
    !
    !
    !
    no ipv6 cef
    !
    stcapp ccm-group 1
    stcapp
    !
    stcapp feature access-code
    !
    !
    !
    stcapp supplementary-services
     port 2/1
     port 2/2
     port 2/3
     port 2/4
     port 2/5
     port 2/6
     port 2/7
     port 2/8
     port 2/9
     port 2/10
     port 2/11
     port 2/12
     port 2/13
     port 2/14
     port 2/15
     port 2/16
     port 2/17
     port 2/18
     port 2/19
     port 2/20
     port 2/21
     port 2/22
     port 2/23
    !
    !
    !
    !
    !
    !
    !
    !
    !
    voice-card 0
    !
    archive
     log config
      hidekeys
    !
    !
    ! 
    !
    !
    !
    !
    !
    !
    interface FastEthernet0/0
     ip address 192.168.0.2 255.255.255.128
     duplex auto
     speed auto
    !
    interface FastEthernet0/1
     no ip address
     shutdown
     duplex auto
     speed auto
    !         
    ip forward-protocol nd
    !
    ip http server
    no ip http secure-server
    ip route 0.0.0.0 0.0.0.0 192.168.0.1
    !
    !
    !
    control-plane
    !
    !
    voice-port 2/0
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/1
     compand-type a-law
     timeouts ringing infinity
     timing hookflash-in 110 90
     caller-id enable
    !
    voice-port 2/2
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/3
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/4
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/5
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/6
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !         
    voice-port 2/7
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/8
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/9
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/10
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/11
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/12
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/13
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/14
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/15
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/16
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/17
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/18
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/19
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/20
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/21
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/22
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    voice-port 2/23
     compand-type a-law
     timeouts ringing infinity
     caller-id enable
    !
    ccm-manager redundant-host 192.168.0.2
    ccm-manager music-on-hold
    ccm-manager config server 192.168.0.2  
    ccm-manager config
    ccm-manager download-tones
    !
    no mgcp package-capability res-package
    no mgcp package-capability fxr-package
    no mgcp timer receive-rtcp
    !
    sccp local FastEthernet0/0
    sccp ccm 192.168.0.3 identifier 4 version 4.1 
    sccp ccm 192.168.0.2 identifier 3 version 4.1 
    sccp ip precedence 3
    sccp
    !
    sccp ccm group 1
     associate ccm 3 priority 1
    !
    dial-peer voice 14 pots
     service stcapp
     port 2/13
    !
    dial-peer voice 15 pots
     service stcapp
     port 2/14
    !
    dial-peer voice 16 pots
     service stcapp
     port 2/15
    !
    dial-peer voice 17 pots
     service stcapp
     port 2/16
    !
    dial-peer voice 18 pots
     service stcapp
     port 2/17
    !
    dial-peer voice 19 pots
     service stcapp
     port 2/18
    !
    dial-peer voice 20 pots
     service stcapp
     port 2/19
    !
    dial-peer voice 21 pots
     service stcapp
     port 2/20
    !
    dial-peer voice 22 pots
     service stcapp
     port 2/21
    !
    dial-peer voice 23 pots
     service stcapp
     port 2/22
    !
    dial-peer voice 24 pots
     service stcapp
     port 2/23
    !
    dial-peer voice 2 pots
     service stcapp
     port 2/1
    !
    dial-peer voice 3 pots
     service stcapp
     port 2/2
    !
    dial-peer voice 4 pots
     service stcapp
     port 2/3
    !
    dial-peer voice 5 pots
     service stcapp
     port 2/4
    !
    dial-peer voice 6 pots
     service stcapp
     port 2/5
    !
    dial-peer voice 7 pots
     service stcapp
     port 2/6
    !
    dial-peer voice 8 pots
     service stcapp
     port 2/7
    !
    dial-peer voice 9 pots
     service stcapp
     port 2/8
    !
    dial-peer voice 10 pots
     service stcapp
     port 2/9
    !
    dial-peer voice 11 pots
     service stcapp
     port 2/10
    !         
    dial-peer voice 12 pots
     service stcapp
     port 2/11
    !
    dial-peer voice 13 pots
     service stcapp
     port 2/12
    !
    !
    !
    !
    line con 0
    line aux 0
    line vty 0 4
     password 7 *********
     login
     transport input all
    !
    end
