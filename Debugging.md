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




		  Trap 28: 
		  pc=0x40001f1c 
		  ,"REG": {"addr": 0x3ffff8a0, "data": a0=0x00000001a0=0x40001da0 a1=0x00000000 a2=0x3ffffac0 a3=0x3ffffac0 a4=0x00000004 a5=0x00000090 a6=0
		  x000000b0 a7=0x00000000 a8=0x000f27a0 a9=0x3fffc174 a10=0x60000e00 a11=0x40001da0 a12=0x40001da0 a13=0x4026bb80 a14=0x0000001c a15=0x3ffff
		  9b0 
		  pc=0x00340035 
		  ,"REG": {"addr": 0x3ffff9b0, "data": a0=0x00000000a0=0x80af1999 a1=0x0000000d a2=0xffffff80 a3=0xffffffd3 a4=0x00000000 a5=0x40240000 a6=0
		  xffffff1a a7=0x4024fe49 a8=0x00000017 a9=0x60000200 a10=0x42d60000 a11=0x40100e20 a12=0x60000e00 a13=0x40001da0 a14=0x3ffffac0 a15=0x4026b
		  b80 
		  pc=0x00000000 
		  ,"REG": {"addr": 0x3ffffac0, "data": a0=0x40000598a0=0x000f3ba8 a1=0x60000e00 a2=0x401014f9 a3=0x40240804 a4=0x402407ff a5=0x60000e00 a6=0
		  x4024080a a7=0x40100637 a8=0x0000007d a9=0x0000001f a10=0x00000000 a11=0x00000000 a12=0x00000000 a13=0x00000000 a14=0x00000000 a15=0xfffff
		  fff 
		  pc=0x5f707061 
		  ,"REG": {"addr": 0x4026bb80, "data": a0=0x02040005a0=0x02050505 a1=0x05040005 a2=0x05050405 a3=0xfffdfe04 a4=0xe0f0f0f0 a5=0x0ae1e0e0 a6=0
		  x00f8ffff a7=0x4e52f8f8 a8=0x3840444a a9=0x01010000 a10=0x05040302 a11=0x00000001 a12=0x00020000 a13=0x00000000 a14=0x00000000 a15=0x00000
		  ae1 
		  pc=0x00000000 
		  ,"REG": {"addr": 0x3ffffac0, "data": a0=0x40000598a0=0x000f3ba8 a1=0x60000e00 a2=0x401014f9 a3=0x40240804 a4=0x402407ff a5=0x60000e00 a6=0
		  x4024080a a7=0x40100637 a8=0x0000007d a9=0x0000001f a10=0x00000000 a11=0x00000000 a12=0x00000000 a13=0x00000000 a14=0x00000000 a15=0xfffff
		  fff 
		  ---- END CORE DUMP ----













      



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