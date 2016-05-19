```c
    static ETSTimer exampleTimer;

    void example_task() {
        os_timer_disarm(&exampleTimer);
        // DO WHAT YOU WANT
        os_timer_arm(&exampleTimer, 100, 0);
    }

    void user_init(void) {
        os_timer_disarm(&exampleTimer);
        os_timer_setfn(&exampleTimer,(os_timer_func_t *) example_task, NULL);
        os_timer_arm(&exampleTimer, 100, 0);
    }
```