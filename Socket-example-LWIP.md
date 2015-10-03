	
	char buffer[1024];
	
	static void receive_udp(void *pvParameters) {
		  int lSocket;
		   struct sockaddr_in sLocalAddr, sDestAddr;
	
		   int nbytes;
		   int i;
		   lSocket = lwip_socket(AF_INET, SOCK_DGRAM, 0);
		   if(lSocket != 0) {
			   printf("ERROR \r\n");
		   }
	
		   memset((char *)&sLocalAddr, 0, sizeof(sLocalAddr));
		   memset((char *)&sDestAddr, 0, sizeof(sDestAddr));
	
		   /*Destination*/
		   sDestAddr.sin_family = AF_INET;
		   sDestAddr.sin_len = sizeof(sDestAddr);
		   sDestAddr.sin_addr.s_addr = htonl(INADDR_BROADCAST);
		   sDestAddr.sin_port = htons(1235);
	
		   /*Source*/
		   sLocalAddr.sin_family = AF_INET;
		   sLocalAddr.sin_len = sizeof(sLocalAddr);
		   sLocalAddr.sin_addr.s_addr = htonl(INADDR_ANY); //inet_addr("192.168.4.1");
		   sLocalAddr.sin_port = htons(1235);
	
		   int err = lwip_bind(lSocket, (struct sockaddr *)&sLocalAddr, sizeof(sLocalAddr));
		   if(err != 0) {
			   printf("ERROR \r\n");
		   }
		   while (1) {
				 nbytes=lwip_recv(lSocket, buffer, sizeof(buffer),8);
				 if (nbytes>0){
					lwip_sendto(lSocket, buffer, nbytes, 0, (struct sockaddr *)&sDestAddr, sizeof(sDestAddr));
					char * dat = malloc(nbytes);
					memcpy(dat, buffer, nbytes);
					dat[nbytes] = 0;
					my_event_t ev;
					ev.event_type = EVT_DATA;
					ev.data = dat;
					ev.len = nbytes;
					xQueueSend(mainqueue, &ev, 0);
				 }
		   }
		   lwip_close(lSocket);
	}
