# Things to note:

+ Unless otherwise stated, [number] can be replaced with [register], however, [register] can __*never*__ be replaced with [number].

# Labels and Jumping:

+ : [label] : Creates a new label.

+ JMP [label] : Jumps to [label].
+ JLT [number] [label] : If [number] < ACC then JMP [label].
+ JGT [number] [label] : If [number] > ACC then JMP [label].
+ JEQ [number] [label] : If [number] = ACC then JMP [label].
+ JNE [number] [label] : If [number] != ACC then JMP [label].

# Math:

+ ADD [number] : Adds [number] to the ACC register.
+ SUB [number] : Subtracts [number] from the ACC register.
+ MUL [number] : Multiplies the ACC register by [number].
+ DIV [number] : Divides the ACC register by [number] \(Note: Always rounds down).
+ MOD [number] : Sets the value of the ACC register to the result of the operation: ACC%[number].

# Miscellaneous:

+ SET [register] [number] : Sets the value of a register to a number.