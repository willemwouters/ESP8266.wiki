```c
	#include "lwipopts.h"
	#include "lwip/sockets.h"
	#include "lwip/ip_addr.h"
	#include "lwip/init.h"
	#include "lwip/netif.h"
	#include "lwip/igmp.h"
	#include "lwip/udp.h"	

	void ICACHE_FLASH_ATTR handle_udp_recv(void *arg, struct udp_pcb *pcb, struct pbuf *p,  ip_addr_t *addr, u16_t port) {
		int length = p->len;
		char * pusrdata = p->payload;
		os_printf("Received udp data: %s \r\n", pusrdata);
		pbuf_free(p);
	}

	void init_udp() {
		struct ip_addr ipSend;
		lwip_init();
		struct udp_pcb * pUdpConnection = udp_new();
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
```