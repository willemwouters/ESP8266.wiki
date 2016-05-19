```c
	#include "gpio.h"

	static ETSTimer capTimer;
	
	
	void btnCallback(int val) {
		  os_printf("SWITCH %d \r\n", val);
	}

	int thres = 120;
	int prev = 0;
	void measure_cap() {
		os_timer_disarm(&capTimer);
		int c = 0;
		int val = 0;

		GPIO_REG_WRITE(GPIO_OUT_W1TS_ADDRESS, 1 << 12);
		while(GPIO_INPUT_GET(2) == 0 && c < 20000) {
		  GPIO_REG_WRITE(GPIO_OUT_W1TS_ADDRESS, 1 << 12);
		  c++;
		}
		os_printf("%d \r\n", c);
		if(c > thres && c != 20000) {
		  val = 1;
		} else {
		  val = 0;
		}
	
		if(prev != val) {
		  prev = val;
		  if(val == 0) {
			 btnCallback(c);
		  }
		}
		c = 0;
		GPIO_OUTPUT_SET(GPIO_ID_PIN(12), 0);
		while(GPIO_INPUT_GET(2) == 1);
		os_timer_arm(&capTimer, 100, 0);
	}
	
	void user_init(void) {
		uart_init(BIT_RATE_115200, BIT_RATE_115200);
		os_timer_disarm(&capTimer);
		os_timer_setfn(&capTimer,(os_timer_func_t *) measure_cap, NULL);
		os_timer_arm(&capTimer, 100, 0);
	}
	
```