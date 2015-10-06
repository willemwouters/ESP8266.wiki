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
      






xtensa-lx106-elf-objdump -x ./build/simple_uart.out -d 