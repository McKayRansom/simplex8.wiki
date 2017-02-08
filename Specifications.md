This page contains all of the specifications of the Simplex8 and Simplex8 ISA for reference.  
  
Read the "ISA" page if confused.  
  
All addresses are 16-bit  
  
All instructions and registers are 8-bit.  
  
Registers have an 4-bit op code:

	"NOP":   0,   #do nothing
	"LI":    1,   #Load lower immediate
	"UI":    2,   #load upper immediate
	"MOV":   3,   #move acc to $arg
	"ACC":   4,   #move $arg to acc
	"ADD":   5,   #add $arg to acc
	"SUB":   6,   #sub acc from $arg
	(7 is not currently used)
	"SHIFT":  8,  #right shift ACC by one
	"AND":   9,   #logical AND, ACC with $arg, result in ACC
	"OR":    10,  #logical OR, ACC with $arg, result in ACC
	"JMP":   11,  #jump (branch) on condition (arg) 
	"STORE":  12, #store $arg in memory
	"LOAD":  13,  #load from memory and store in $arg
        (14 and 15 available for expansion)
  
$arg = register specified by argument (last 4-bits of instruction)  
acc = accumulator; accumulates all results and is an input to most operations  
  
  
Aliases for instructions:  
  
	"NOOP":  0,  
	"MOVE":  3,  
	"JMPIF": 11,  
	"EQUAL": 9,  
	"CMP":   9,  
	"DISP": 12,  
  
Jump conditions:  
  
	"equal" : 1,
	"lt" : 2,
	"gt" : 3,
	"overflow" : 4,
	"input" : 5, (not used!!!)
	"any": 6,
	"shiftOverflow" : 7,
	"!equal" : 9,
	"!lt" : 10,
	"!gt" : 11,
	"!overflow" : 12,
	"!input" : 13, (not used!!!)
	"!any": 14,
	"!shiftOverflow" : 15,
  
macros:  
  
	"SET":
		"SETL", Arg: arg
		"SETU", Arg: arg
	"SET": (for addresses)  
		"SETUL", LabelArg: label
		"SETUU", LabelArg: label
		"MOV", Arg: 1
		"SETL", LabelArg: label
		"SETU", LabelArg: label
	"WAIT":
		for i := 0; i < int(arg); i++ {
		    "NOP"
		}
	"CALL": //call function
		"SETL", Arg: line + 12},
		"SETU", Arg: line + 12},
		"MOV"], Arg: 14},
		"SETUL", Arg: line + 12},
		"SETUU", Arg: line + 12},
		"MOV"], Arg: 15},
		"SETUL", LabelArg: label},
		"SETUU", LabelArg: label},
		"MOV"], Arg: 1},
		"SETL", LabelArg: label},
		"SETU", LabelArg: label},
		"JMP"], Arg: arg},
	"RET": //RETURN
	        "ACC"], Arg: 15},
		"MOV"], Arg: 1},
		"ACC"], Arg: 14},
		"JMP"], Arg: arg},
		
  
   
Memory-mapped-IO  
  
Selected by setting register 1 to 128 (or higher)  
  
0 - Select Dot matrix Columns (0000_0001 is leftmost column 1, 1000_0000 is rightmost column 8) (left to right)    
1 - Select Dot matrix Rows (0000_0001 is bottom row one 1000_0000 is top row 8) (bottom to top)      
2 - Select Dot matrix Color (ACTIVE LOW) (XXXX_X110 = red, XXXX_X101 = green, XXXX_X011 = blue)  
3 - Unused Output (planned output to Timer/speaker)  
4 - Input from buttons/controllers (0, 0, 0, 0, blue_down, blue_up, green_down, green_up)  
5 - Unused input  
  
Notes:  
 * Inputs easily changed.
 * X = doesn't matter.