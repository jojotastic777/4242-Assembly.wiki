# OPCODES:

## Labels and Jumping:

+ : [label] : Creates a new label.

+ JMP [label] : Jumps to [label].
+ JLT [number] [label]: If [number] < ACC then JMP [label].
+ JGT [number] [label]: If [number] > ACC then JMP [label].
+ JEQ [number] [label]: If [number] = ACC then JMP [label].
+ JNE [number] [label]: If [number] != ACC then JMP [label].

## Math:

+ ADD [number] : Adds [number] to the ACC register.
+ SUB [number] : Subtracts [number] from the ACC register.
+ MUL [number] : Multiplies the ACC register by [number].
+ DIV [number] : Divides the ACC register by [number] \(Note: Always rounds down).
+ MOD [number] : Sets the value of the ACC register to the result of the operation: ACC%[number].

## Miscellaneous:

+ SET [register] [number] : Sets the value of a register to a number.  

# REGISTERS:

+ ACC : The register that all numeric operations affect. Defaults to 0.
+ R0 : Regular Register. Stores any value. Defaults to 0.
+ R1 : Regular Register. Stores any value. Defaults to 0.
+ R2 : Regular Register. Stores any value. Defaults to 0.
+ R3 : Regular Register. Stores any value. Defaults to 0.
+ R4 : Regular Register. Stores any value. Defaults to 0.