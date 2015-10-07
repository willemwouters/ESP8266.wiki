# Default dump analysis:

	ets Jan  8 2013,rst cause:2, boot mode:(3,6)                                   
																					
	load 0x40100000, len 28896, room 16                                             
	tail 0                                                                          
	chksum 0x84                                                                     
	load 0x3ffe8000, len 5028, room 8                                               
	tail 12                                                                         
	chksum 0x98                                                                     
	ho 0 tail 12 room 4                                                             
	load 0x3ffe93a8, len 708, room 12                                               
	tail 8                                                                          
	chksum 0xb4                                                                     
	csum 0xb4                                                                       
	Fatal exception 28(LoadProhibitedCause):                                     
	epc1=0x40001f1c, epc2=0x00000000, epc3=0x00000000, excvaddr=0x00000000, depc=0x0
	

The codes are as follows:

• epc1 – Exception program counter

• excvaddr – Virtual address that caused the most recent fetch, load or store exception.

The primary exception codes are:


Code Cause name

		0 IllegalInstructionCause
		1 SyscallCause
		2 InstructionFetchErrorCause
		3 LoadStoreErrorCause
		4 Level1InterruptCause
		5 AllocaCause
		6 IntegerDivideByZeroCause
		7 Reserved
		8 PrivilegedCause
		9 LoadStoreAlignmentCause
		10 Reserved
		11 Reserved
		12 InstrPIFDataErrorCause
		13 LoadStorePIFDataErrorCause
		14 InstrPIFAddrErrorCause
		15 LoadStorePIFAddrErrorCause
		16 InstTLBMissCause
		17 InstTLBMultiHitCause
		18 InstFetchPrivilegeCause
		19 Reserved
		20 InstFetchProhibitedCause
		21 Reserved
		22 Reserved
		23 Reserved
		24 LoadStoreTLBMissCause
		25 LoadStoreTLBMultiHitCause
		26 LoadStorePrivilegeCause
		27 Reserved
		28 LoadProhibitedCause
		29 StoreProhibitedCause
		30 Reserved
		31 Reserved
		32-39 CoprocessornDisabled
		40-63 Reserved


xtensa-lx106-elf-objdump -x app.out -d

Good luck ;)


# OR ADD GDB SUPPORT:
There is an example project for gdb added. And shell scripts for tcp_serial_redirect.py and gdb	
https://github.com/willemwouters/ESP8266/blob/master/projects/apps/gdb_example/src/GDBStub.c

	
	1.
	ADD GDBStub.c and GDBStub.h to your project
	Downloaded, and changed a bit from: https://github.com/esp8266/Arduino/tree/esp8266/hardware/esp8266com/esp8266/libraries/GDBStub

	2. 
	Call gdb_init() from user_init()
	
	3.
	Start, press CTL-Z  and "bg"  to go to background     This can be left open, even during programming
	../../../sdk/tcp_serial_redirect.py -p /dev/ttyUSB0 -b 115200 --spy -P 9988 --rts=0 --dtr=0
	
	4. 
	When crash occurs open, close when programming:
	./bsp/xtensa-2/bin/xtensa-lx106-elf-gdb ./build/simple_uart.out -ex "target remote :9988"