 
This page is a guide to understanding and using the Simplex8 ISA. See "Programming" for the actual process and "Specifications" for an overview/reference.

# ISA
The Simplex8 uses an entirely unique Instruction Set Architecture (ISA) that I designed. This was done mostly in the interest of simplicity. Simple is in the name for a reason. From the beginning I was planing on building the Simplex8 on a breadboard so I tried to make everything as simple as possible. Strangely enough, this ended up making some things complicated.  
  
## Addition
The basics: Each instruction is 8-bits. The first 4-bits are the operand, or opcode. They dictate what the instruction does. The last 4-bits are the parameters. Almost always this is a register to operate on.  
  
    ADD $2
  
Here is an example of what an instruction looks like. The $ is just a convention to indicate that this is a register rather then a number value. This instruction would be assembled to:  

    52

because ADD is opcode 5 and 2 is the parameter.  
Now, you may be wondering what does this instruction do? After all there is only one register specified and a traditional addition would need 3:  

    c = a + b //traditional addition

now, to save space and allow instructions to be 8-bits, the Simplex8 has a special register called the Accumulator (or Acc). The accumulator is just register 0. The accumulator is one input to every arithmetic operation, and the result of every arithmetic operation is stored back in the acc.  
  
So an addition operation actually looks like:  
Acc = acc + reg.  
This is similar for the other arithmetic instructions.  
Subtract(SUB):  
Acc = reg - acc.  
logical or operation (OR):  
Acc = reg | acc.  
logical and operation (AND):  
ACC = reg & acc.  
logical shift (SHIFT) is slightly different:  
ACC = reg >> 1  
essentially this preforms a divide by two operation:  
0110 >> 1 = 0011 (6 right shifted one equals 3)  
  
Now, how would you actually perform the operation mentioned earlier:  
c = a + b  
  
well, first you would value of register a into the accumulator with the ACC instruction  

    ACC $a  
  
then you would add b and acc.  
  
    ADD $b  
  
then move the result to register c  
  
    MOV $c  
  
Now you may be saying this is dumb. I have to use three instructions instead of just using one? Well, that may be true but it made implementation much much easier. It took long enough to connect all of the chips on the breadboard as it is (having two registers as inputs requires being able to select two different registers at the same time and have them output to two separate buses which is way hard on a breadboard). I have found that you get used to the accumulator after a while.  
  
  
This brings us to the instructions that load specified values into the accumulator. Since instructions are 8-bit there are only 4 bits available for a value. So the logical step is to load one half at a time.
For instance to load 8 into the ACC you would use the LI instruction. This loads a value into the lower 4 bits of the accumulator. It is important to note that the upper 4-bits are kept the same.  

    LI 8  

In binary 4-bits can hold up to 1111 (decimal 15). So what if you want to use the number 16? This is where the UI instruction comes in. It loads a value into the upper four-bits of a register, essentially multiplying it by 16. so  
  
    LI 0  
    UI 1  
  
would actually load the binary value 0001_0000 into the acc, or in decimal: 16.  
  
After programming this way for a while I got really annoyed. To load any arbitrary value X into the accumulator you must essentially do  
  
    LI X % 16    # x modulus 16  
    UI X / 16    # x divided by 16 (rounded down)  
  
and anytime you want to change X you have to redo the maths.  
I began to realize that this could be done by the assembler... 

##The SET instruction

The SET instruction is not technically an instruction, it is a macro. There is no opcode for the SET instruction, the assembler translates it.   
So  
  
    SET X
  
is translated into:  
  
    LI X % 16
    UI X / 16
  
So, essentially a programmer can forget about UI and LI and just use SET. I think it is useful to still understand how LI and UI work, just in case. You can also eliminate extra instructions if, for instance, you only need to modify the upper half of the Acc you can just use UI. 
  
To recap, to set any register 'a' to 78 you would:
  
    SET 78
    MOV $a
  
##M emory
The Simplex8 has two memory chips.  
  
### Instruction Memory
First the ROM or Instruction memory. The ROM is actually an EEPROM (Erasable Electronically Programmable Read Only Memory) That is re-programmed by the arduino every time a new program is loading into the Simplex8. The instruction memory stores all of the instructions that are being executed. It has 32k bytes of memory. In other words it can store over 32,000 8-bit numbers which in this case are instructions. To address 32,000 memory locations requires 15-bits (2^15 = 32,768).  
  
This presents quite a problem for an 8-bit computer. If I simply limited the computer to 8-bits of addressing programs have a maximum length of only 256 instructions. This is not enough and is quickly filled up by even relatively simple programs. My solution was to split the address in half. Whenever an address is needed, the lower 8-bits are taken from the accumulator and the upper 8-bits are taken from register 1. This means there are only really 14 general purpose registers (because 0 is the acc and 1 is often used for an address) but that is a small price to pay for 125 times more memory. The maximum number of instructions using 16-bits is 32,768.  
  
### Program Memory
  
Program memory is entirely separate from the instruction memory. This means that a program can not change it's code or generate another program. I did this because control circuitry is vastly simplified. If they were one chip a machine cycle would consist of reading an instruction, storing it in an instruction register, executing the instruction, and writing back any values to the memory. Instead with the memories separated the machine cycle is just execute instruction at this address, move on.  
  
Program memory is readable and writable exclusively from with the program. It is the same size as the Instruction memory at 32k with 16-bits of addressing.

Reading and writing is done with LOAD and STORE:  
  
    LOAD $4     #loads (reads) the program memory at address specified by registers 0 (acc) and 1 into register 4
    STORE $4    #stores (writes) the value in register 4 in the program memory at the address specified by reg0 and reg1
   
Interfacing with peripherals such as the dot-matrix display and the 'controllers' is done with memory-mapped IO.  
The Program Memory has only has 15 bits of addressing but there are 16 bits available from registers 0 and 1 combined.  
So the last bit is used to select IO. 0111_1111_1111_1111 is the last address in program memory and 1000_0000_0000_0000 selects the first IO. To interface with the display simply STORE relevant data in the correct address and to get the status of inputs simply LOAD the correct address.
  
See the technical specs wiki article for which addresses.  
  
This gives you the background knowledge for the big stuff...  
  
## Branching
As anyone who has ever programmed anything can tell you, a program that just runs straight through is mostly useless. Computers rely on loops in order to accomplish anything.  
  
Take a basic while loop in C or C++  
  
    while(true) {
      \\do something forever
    }
  
Essentially, once you reach the end brace you just 'jump' back to the open brace. Meet the JMP instruction. The JMP instruction jumps to the address specified by registers 0 and 1. For a while I tried to manually figure out line numbers but that is an absolute pain! So meet labels. They specify a line to jump to with @.  
  
    loop:
      #do stuff!!!
  
      SET @loop
      JMP
  
This will run the loop indefinitely until some code inside the loop jumps out of the loop. This can make it quite difficult to figure out where the flow of execution goes so I recommend commenting jumps and labels as much as possible.
  
So unconditional jumping is great and all but what if I want to only jump sometimes. 
   
take this code:    
  
    do{
        \\stuff
    } while(x==5)  
  
in Simplex8 assembly this would be:  
  
    loop:
      #stuff
      SET 5
      EQUAL $x
      SET @loop
      JMPIF equal
  
If instead you want a normal while loop:    
  
    while (x==5){
        \\stuff
    }  
  
in Simplex8 assembly this would be:  
  
    loop:
      SET 5
      EQUAL $x
      SET @loopEnd
      JMPIF !equal  #jump if not equal
      
      #stuff
      
      SET @loop
      JMP
    loopEnd:
      #rest of program
    
There are several new things here. First, I lied to you. JMP doesn't actually always jump. The parameter to JMP is a 4-bit jump condition. They are mostly flags set by ALU operations. A full list is on the Specifications page.  
  
Now, in the interest of readability, the assembler will automatically replace any condition name with the number. So you can actually write JMPIF equal and it will work! Assuming a compare operation had recently taken place to set the equal flag. More on this later.  
  
Another thing, JMPIF is the same instruction as JMP. They are both OP-code 11. I liked the idea of saying JMPIF equal rather than JMP equal. So I just use JMP for unconditional jumps and JMPIF for conditional jumps. It's totally up to you though.  
  
So let's talk about some other ways to jump!  
  
## Functions
In writing code I started really wishing for an easier way to do something like this:  
  
    \\doing stuff....
    doSomething(); \\call a function
    \\do other stuff
  
So I created the CALL and RET macros. They are basically a thing to make a programmer's life (hopefully) easier by making the assembler do a bunch of work.  
  
The CALL macro calls a function by jumping to an address and saving the return address.
The RET macro is placed at the end of a function and jumps back to the caller.
  
here is an example:
  
    myFunction:
      #do complicated stuff
      RET 0 # the return parameter is the condition to jump on! (like JMPIF)
    
      #other part of code
      CALL @myFunction
      #carry on!

You need to know what is happening though. The CALL macro is equivalent to:  
  
    SETL currentLine + 12   #load the lower 8-bits of the return address into the acc (2-instructions)
    MOV $14                 #move the first half of the return address to register 14
    SETU currentLine + 12   #load the upper 8-bits of the return address into the acc (2-instructions)
    MOV $15                 #move the second half of the return address to register 15
    SETU @location          #load the upper 8-bits of the address of the function to call into the acc (2-instructions)
    MOV $1
    SETL @location          #load the lower 8-bits of the address of the function to call into the acc (2-instructions)
    JMPIF arg               #jumpif the condition specified is satisfied (0) = no condition 
  
It is important to note that the return address is put in registers 14 and 15. So RET just loads those values and jumps:  
  
    #(the return macro)
    ACC $15
    MOV $1
    ACC $14
    JMPIF (arg)
  
You can call a function within a function by moving registers 14 and 15 somewhere else (I suggest into memory) and then putting it back when you have finished and are ready to return. I do this in the pong program.
    
## other notes
A few other things you should probably know when programming in the Simplex8 ISA:
 * NOP or instruction 0 just does nothing (NOP stands for no operation) (NOOP is the same thing)
 * Comparing is automatically done on any arithmetic instruction. So CMP (compare) and EQUAL (equals) are just aliases for AND. (to save instructions).
 * At one point DISP (display) and INPUT were separate instructions before I decided on memory-mapped-IO. So you may see INPUT in some depreciated code. DISP is now an alias for STORE to make it clear weather that code is storing a value or displaying something. (just a convention)
 * MOV and MOVE are the same thing. MOV moves from the acc to a register. I considered making MOVE actually move between two arbitrary registers (ex: MOVE $4 $8) but decided it is important to always be aware of the contents of the ACC (ACC $4 MOV $8).
 * Be careful with CALL and RET. When creating a function keep track of which registers you overwrite. When calling a function know which registers are going to be overwritten and move those values somewhere else. Deciding on a convention per-program on this and also which memory locations can be used for what is a good idea in large programs.
 * I created a WAIT macro that is replaced with a specified number of NOP instructions (be carefull these will still take up space) (ex: WAIT 32,000 would fill the entire program with NOP instructions)
 * The ultimate source for what instruction does what is assembler.go. If you want to add an alias or create a macro you would do that there.  
  
Good luck!

For a complete reference look at the technical specs page.
