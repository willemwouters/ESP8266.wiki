```c
	void ICACHE_FLASH_ATTR wifi_event_cb(System_Event_t *evt) {
		if(evt->event == EVENT_STAMODE_GOT_IP) {
			
		}
		if(evt->event == EVENT_STAMODE_DISCONNECTED) {
		
		}
	}

	void ICACHE_FLASH_ATTR connectToAp() {
		char * ap = "ExternalAP";
		char * pass = "test12345";
		wifi_set_phy_mode( PHY_MODE_11N );
		struct station_config apconf;
		wifi_station_set_auto_connect(true);
		wifi_set_opmode(STATION_MODE);
		wifi_station_get_config(&apconf);
		os_strncpy((char*)apconf.ssid, ap, 32);
		os_strncpy((char*)apconf.password, pass, 64);
		wifi_station_set_config(&apconf);
		wifi_set_event_handler_cb(wifi_event_cb);
	}
```