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