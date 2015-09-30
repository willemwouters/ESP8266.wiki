In uart.h -> EDIT   #define UART_BUFF_EN  1   //use uart buffer  , FOR UART0

    static ETSTimer exampleTimer;

    void example_task() {
        uint8 uart_buf[128]={0};
        uint16 len = 0;

        os_timer_disarm(&exampleTimer);
        len = rx_buff_deq(uart_buf, 128 );
        if(len > 0)
        os_printf("WW Received %s \r\n", uart_buf);
        os_timer_arm(&exampleTimer, 100, 0);
    }

    void user_init(void) {
        os_timer_disarm(&exampleTimer);
        os_timer_setfn(&exampleTimer,(os_timer_func_t *) example_task, NULL);
        os_timer_arm(&exampleTimer, 100, 0);
    }