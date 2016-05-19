```c
    LOCAL struct espconn conn1;
    LOCAL esp_udp udp1;
    LOCAL void setupUDP() {
        sint8 err;
        conn1.type = ESPCONN_UDP;
        conn1.state = ESPCONN_NONE;
        udp1.local_port = 25867;
        conn1.proto.udp = &udp1;
        err = espconn_create(&conn1);
        err = espconn_regist_recvcb(&conn1, recvCB);
    } // End of setupUDP


    LOCAL struct espconn sendResponse;
    LOCAL esp_udp udp;
    void sendDatagram(char *datagram, uint16 size) {
        sendResponse.type = ESPCONN_UDP;
        sendResponse.state = ESPCONN_NONE;
        sendResponse.proto.udp = &udp;
        IP4_ADDR((ip_addr_t *)sendResponse.proto.udp->remote_ip, 192, 168, 1, 7);
        sendResponse.proto.udp->remote_port = 9876; // Remote port
        err = espconn_create(&sendResponse);
        err = espconn_sent(&sendResponse, "hi123", 5);
        err = espconn_delete(&sendResponse);
    }
```