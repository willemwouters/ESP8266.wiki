
        char ssidcpy[32] = { 0 };

        void setap(char * ssid, int len) {
	        static struct softap_config apconf;
	        wifi_set_opmode(STATIONAP_MODE);
	        wifi_softap_get_config(&apconf);
	        os_memset(apconf.ssid, 0, 32);
	        os_strncpy((char*) apconf.ssid, ssid, 32);
	        apconf.authmode = AUTH_OPEN;
	        apconf.max_connection = 20;
	        apconf.ssid_hidden = 0;
	        apconf.ssid_len = os_strlen(ssid);
	        apconf.channel = 1;

	        wifi_softap_set_config(&apconf);
        }