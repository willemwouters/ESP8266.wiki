
void doMeasure() {
	gpio_output_set(0, BIT2, BIT2, 0);
	delayMicroseconds(2);
	gpio_output_set(BIT2, 0, BIT2, 0); // high
	delayMicroseconds(10);
	gpio_output_set(0, BIT2, BIT2, 0);
	duration = 0;
	int distanceCmtmp;
	while (GPIO_INPUT_GET(12) == 0);
	duration = system_get_time();
	while (GPIO_INPUT_GET(12) != 0);
	duration = system_get_time() - duration;
	distanceCmtmp= duration*0.034/2;
	//int distanceInch = duration*0.0133/2;
	if(distanceCmtmp < 500) {
		os_printf("CM: %d \r\n", distanceCmtmp);
	}
}