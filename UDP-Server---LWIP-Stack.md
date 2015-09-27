
	void init_udp() {
		struct ip_addr ipSend;
		lwip_init();
		pUdpConnection = udp_new();
		IP4_ADDR(&ipSend, 255, 255, 255, 255);
		pUdpConnection->multicast_ip = ipSend;
		pUdpConnection->remote_ip = ipSend;
		pUdpConnection->remote_port = 8080;
		if(pUdpConnection == NULL) {
			os_printf("\nCould not create new udp socket... \n");
		}
		err = udp_bind(pUdpConnection, IP_ADDR_ANY, 8080);
		udp_recv(pUdpConnection, handle_udp_recv, pUdpConnection);
	}