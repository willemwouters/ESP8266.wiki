	#include "driver/pwm.h"	
	gpio_init();

	uint8_t PWM_CH[]= {0, 0, 0};   // PIN CONFIG IS IN PWM.h
	uint16_t freq = 100;
	pwm_init(freq, PWM_CH);
	pwm_start();


	pwm_set_duty(GammaE[brightness], 2);
	pwm_set_duty(GammaE[brightness], 1);
	pwm_set_duty(GammaE[brightness], 0);
	pwm_start();  // YOU NEED PWM_START AFTER SET_DUTY