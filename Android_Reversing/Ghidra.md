Ghidra is a reverse engineering software used for extensive files, to understand inner logic.
It maps this out in assembly, and decompiled C-like pseudocode inferred from the disassembled binary.
Assembly itself can be of many types, popular ones being x86_64 assembly and ARM Assembly.
Here in Android, ARM Assembly is used more, as Android itself is designed mostly around ARM architecture based chipsets.

In Android applications, Ghidra is of immense use when reversing libraries used in the program and also shared object files(.so).
This especially is of a much more native implementation of how the android app interacts with the os, where the libraries work independent of the java/kotlin layer.
If the library is outdated, or there is a serious vulnerability, an exploit here can bypass the entire application and almost any security features it has applied.
