# Digital Electronics: Complete Learning Syllabus

## From Logic Gates to Processor Design

**Learning goal:** Build a strong foundation in Digital Electronics,
understand how digital circuits work internally, and use that knowledge
to understand computer architecture and basic processor design.

**Learning approach:** Every topic will be taught in this order:

1.  **KYA? (What)** --- What is the concept? Meaning and definition.
2.  **KYUN? (Why)** --- Why is it needed? What problem does it solve?
3.  **KAISE? (How)** --- How does it work internally? How is it
    implemented in practice?

We will study one concept at a time. Each topic will include simple
examples, worked problems, practice tasks, and a short understanding
check before moving forward.

------------------------------------------------------------------------

# Phase 1 --- Digital Foundations

## 1. Introduction to Digital Electronics

-   What is electronics?
-   What is Digital Electronics?
-   Analog vs Digital systems
-   Continuous and discrete signals
-   Advantages and limitations of digital systems
-   Real-world applications of Digital Electronics
-   Basic idea of a digital circuit

## 2. Binary Logic and Logic Levels

-   What is a bit?
-   What are 0 and 1?
-   Logic LOW and logic HIGH
-   Voltage representation of binary values
-   Bit, nibble, byte, and word
-   Why computers use binary
-   Introduction to Boolean values

## 3. Number Systems

-   Decimal number system (base 10)
-   Binary number system (base 2)
-   Octal number system (base 8)
-   Hexadecimal number system (base 16)
-   Positional notation and place values
-   Converting decimal to binary
-   Converting binary to decimal
-   Binary to octal and octal to binary
-   Binary to hexadecimal and hexadecimal to binary
-   Decimal to octal and hexadecimal
-   Fractional number conversions

## 4. Binary Arithmetic

-   Binary addition
-   Binary subtraction
-   Binary multiplication
-   Binary division (basic)
-   Carry and borrow
-   Signed and unsigned numbers
-   Sign-magnitude representation
-   1's complement
-   2's complement
-   Addition and subtraction using 2's complement
-   Overflow and underflow

**Phase 1 practice** - Number-system conversion drills - Binary
arithmetic exercises - Signed-number and 2's-complement exercises

------------------------------------------------------------------------

# Phase 2 --- Logic Gates

## 5. Introduction to Logic Gates

-   What is a logic gate?
-   Why logic gates are needed
-   Inputs and outputs
-   Boolean variables
-   Truth tables
-   Logic symbols and Boolean expressions

## 6. Basic Logic Gates

-   AND gate
-   OR gate
-   NOT gate
-   Truth table of each gate
-   Boolean expression of each gate
-   Understanding gate behaviour through examples

## 7. Universal and Derived Gates

-   NAND gate
-   NOR gate
-   XOR gate
-   XNOR gate
-   Truth tables and Boolean expressions
-   Difference between XOR and OR
-   Difference between NAND and AND
-   Difference between NOR and OR

## 8. Gate Implementation

-   Implementing NOT using NAND/NOR
-   Implementing AND using NAND/NOR
-   Implementing OR using NAND/NOR
-   Implementing XOR using basic gates
-   Universal gates
-   Gate-level circuit diagrams
-   Reading and tracing logic circuits
-   Finding output from a given circuit
-   Building a circuit from a Boolean expression

**Phase 2 practice** - Truth-table exercises - Identify-the-gate
exercises - Circuit output tracing - Build circuits using only NAND
gates - Build circuits using only NOR gates

------------------------------------------------------------------------

# Phase 3 --- Boolean Algebra

## 9. Boolean Algebra Fundamentals

-   What is Boolean algebra?
-   Boolean constants and variables
-   Boolean operators
-   Boolean expressions
-   Literal, term, and expression
-   AND, OR, and NOT in Boolean notation
-   Operator precedence and brackets

## 10. Boolean Algebra Laws

-   Identity laws
-   Null/Domination laws
-   Idempotent laws
-   Complement laws
-   Involution law
-   Commutative laws
-   Associative laws
-   Distributive laws
-   Absorption laws
-   Redundancy and simplification

## 11. De Morgan's Theorems

-   First De Morgan's theorem
-   Second De Morgan's theorem
-   Complementing an expression
-   Applying De Morgan's theorem to gates
-   Bubble pushing (conceptual introduction)

## 12. Standard Forms

-   Literal and product term
-   Sum term
-   Minterm
-   Maxterm
-   Canonical SOP
-   Canonical POS
-   Sum of Products (SOP)
-   Product of Sums (POS)
-   Converting truth tables into SOP
-   Converting truth tables into POS
-   Sigma notation (Σm)
-   Pi notation (ΠM)
-   Converting minterms and maxterms to Boolean expressions

## 13. Boolean Expression Simplification

-   Simplification using Boolean laws
-   Algebraic reduction
-   Complement and absorption techniques
-   Converting between SOP and POS
-   Comparing equivalent expressions
-   From simplified expression to logic circuit

**Phase 3 practice** - Simplify Boolean expressions - Write SOP and POS
from truth tables - Convert minterms/maxterms into expressions - Verify
expressions using truth tables

------------------------------------------------------------------------

# Phase 4 --- Karnaugh Maps (K-Maps)

## 14. K-Map Fundamentals

-   What is a Karnaugh Map?
-   Why K-Maps are used
-   Relationship between truth tables and K-Maps
-   Minterm placement
-   Gray-code ordering
-   Adjacent cells and why adjacency matters
-   K-Map grouping intuition

## 15. K-Map Simplification

-   2-variable K-Map
-   3-variable K-Map
-   4-variable K-Map
-   Grouping 1s for SOP
-   Group sizes: 1, 2, 4, 8, 16
-   Pair, quad, and octet
-   Overlapping groups
-   Groups wrapping around edges
-   Largest-group principle
-   Essential prime implicants
-   Deriving the simplified expression
-   Converting the simplified expression into gates

## 16. POS K-Map and Don't-Care Conditions

-   Grouping 0s for POS
-   Deriving POS expressions
-   Don't-care conditions
-   Using X values when useful
-   Choosing useful groups
-   Comparing algebraic and K-Map simplification
-   Limitations of K-Maps
-   Introduction to larger-variable minimization

**Phase 4 practice** - Fill K-Maps from truth tables - Convert Σm
notation into K-Maps - Simplify 2-, 3-, and 4-variable functions - Draw
the final gate-level circuit

------------------------------------------------------------------------

# Phase 5 --- Combinational Logic Circuits

## 17. Combinational Circuit Fundamentals

-   What is a combinational circuit?
-   Difference between combinational and sequential circuits
-   Inputs, outputs, and propagation delay
-   Truth table to Boolean expression
-   Boolean expression to circuit
-   Circuit analysis and circuit design

## 18. Arithmetic Circuits

-   Half Adder
-   Full Adder
-   Half Subtractor
-   Full Subtractor
-   Carry and borrow logic
-   Cascading adders
-   Ripple Carry Adder
-   Introduction to carry propagation
-   Adder/subtractor circuit
-   Arithmetic Logic Unit (ALU) introduction

## 19. Multiplexers and Demultiplexers

-   What is a Multiplexer (MUX)?
-   Selection lines and data inputs
-   2:1 MUX
-   4:1 MUX
-   8:1 MUX
-   MUX truth tables and Boolean expressions
-   Implementing Boolean functions using MUX
-   What is a Demultiplexer (DEMUX)?
-   1:2 DEMUX
-   1:4 DEMUX
-   MUX vs DEMUX

## 20. Encoders and Decoders

-   What is an encoder?
-   4-to-2 encoder
-   8-to-3 encoder
-   Priority encoder
-   What is a decoder?
-   2-to-4 decoder
-   3-to-8 decoder
-   Decoder applications
-   Encoder vs decoder

## 21. Comparators and Other Combinational Circuits

-   Equality comparator
-   Greater-than and less-than comparison
-   1-bit comparator
-   Multi-bit comparator
-   Parity generator
-   Parity checker
-   Code converters
-   Seven-segment display decoder
-   Practical applications of combinational circuits

**Phase 5 practice** - Design a half adder and full adder - Design a
MUX-based function - Build encoder/decoder truth tables - Design a
comparator - Draw and test combinational circuits

------------------------------------------------------------------------

# Phase 6 --- Sequential Logic Circuits

## 22. Sequential Circuit Fundamentals

-   What is a sequential circuit?
-   Why circuits need memory
-   Difference between combinational and sequential logic
-   Present state and next state
-   Feedback
-   Clock signal
-   Clock period and frequency
-   Rising edge and falling edge
-   Synchronous vs asynchronous circuits

## 23. Latches

-   What is a latch?
-   SR latch using NOR gates
-   SR latch using NAND gates
-   Enable-controlled SR latch
-   D latch
-   Invalid/forbidden states
-   Latch behaviour and timing

## 24. Flip-Flops

-   What is a flip-flop?
-   Latch vs flip-flop
-   SR flip-flop
-   D flip-flop
-   JK flip-flop
-   T flip-flop
-   Truth tables and characteristic tables
-   Characteristic equations
-   Excitation tables
-   Preset and clear
-   Edge-triggered operation
-   Race-around condition
-   Master-slave JK flip-flop

## 25. Registers and Counters

-   What is a register?
-   Register construction using flip-flops
-   Parallel register
-   Serial-in/serial-out register
-   Serial-in/parallel-out register
-   Parallel-in/serial-out register
-   Parallel-in/parallel-out register
-   Shift registers
-   Ring counter
-   Johnson counter
-   Asynchronous (ripple) counter
-   Synchronous counter
-   Up counter and down counter
-   Mod-N counter
-   Counter timing and propagation delay

## 26. Memory Fundamentals

-   Why memory is needed
-   Basic memory organisation
-   Address, data, and control lines
-   Read and write operations
-   RAM overview
-   ROM overview
-   SRAM and DRAM (conceptual introduction)
-   Memory capacity and addressing
-   Registers vs cache vs RAM (introductory comparison)

**Phase 6 practice** - Analyse flip-flop timing - Build a small
register - Design simple counters - Trace state transitions - Explain
read/write operations

------------------------------------------------------------------------

# Phase 7 --- Computer Architecture Fundamentals

## 27. How a Computer Works

-   Digital circuits inside a computer
-   Basic computer organisation
-   Input, processing, storage, and output
-   Data and instructions
-   Machine-level representation of information
-   How logic circuits combine to form larger systems

## 28. CPU Architecture

-   What is a CPU?
-   Main parts of a CPU
-   Arithmetic Logic Unit (ALU)
-   Control Unit (CU)
-   Registers
-   Internal buses
-   Datapath
-   Control signals
-   How CPU components communicate

## 29. CPU Registers and Instruction Execution

-   General-purpose registers
-   Program Counter (PC)
-   Instruction Register (IR)
-   Memory Address Register (MAR)
-   Memory Data Register (MDR)
-   Status/flag register
-   Register transfer
-   Fetch cycle
-   Decode cycle
-   Execute cycle
-   Instruction cycle
-   Interrupt (introductory concept)

## 30. Memory and Data Transfer

-   RAM and ROM
-   Cache memory
-   Memory hierarchy
-   Cache levels (L1, L2, L3)
-   Address bus
-   Data bus
-   Control bus
-   Memory read and write
-   I/O basics
-   Storage vs main memory
-   Basic idea of memory latency

**Phase 7 practice** - Trace a simple instruction cycle - Identify CPU
components - Follow data movement between registers, ALU, and memory -
Draw a basic CPU block diagram

------------------------------------------------------------------------

# Phase 8 --- Processor Design

## 31. Finite State Machines (FSM)

-   What is a state?
-   What is an FSM?
-   State diagrams
-   State tables
-   Inputs, outputs, and transitions
-   Moore machine
-   Mealy machine
-   State encoding
-   FSM implementation using flip-flops and logic gates

## 32. Instruction Set and Machine Language

-   What is an instruction?
-   Opcode and operand
-   Instruction format
-   Machine language
-   Assembly language (introductory)
-   Instruction types
-   Data movement instructions
-   Arithmetic and logical instructions
-   Branch and jump instructions
-   Addressing modes (introductory)
-   How instructions are represented in binary

## 33. Basic Processor Datapath

-   What is a datapath?
-   Register file
-   ALU integration
-   Program Counter
-   Instruction memory
-   Data memory
-   Multiplexers in a datapath
-   Control signals
-   Single-cycle processor concept
-   Instruction execution through a datapath
-   Basic control-unit design

## 34. Processor Control Unit

-   Hardwired control
-   Control signals and their purpose
-   Instruction decoding
-   FSM-based control
-   Sequencing operations
-   Control path vs datapath
-   Basic multi-step instruction execution

## 35. Hardware Description Language (HDL)

-   Why hardware is described using code
-   Introduction to VHDL
-   Entity and architecture
-   Signals and data types
-   Concurrent and sequential statements
-   Describing basic logic gates
-   Describing combinational circuits
-   Describing flip-flops
-   Testbenches and simulation
-   Introduction to synthesis

## 36. Basic CPU Design Project

-   Define a small instruction set
-   Design registers
-   Design an ALU
-   Design the control unit
-   Connect the datapath
-   Implement instruction fetch and execution
-   Simulate the processor
-   Test sample instructions
-   Document the design and its limitations

**Phase 8 practice** - Draw an FSM - Decode sample machine
instructions - Trace datapath operations - Build and simulate a small
processor model

------------------------------------------------------------------------

# Phase 9 --- Integration, Revision, and Projects

## 37. Connect the Concepts

-   From transistors to logic gates (conceptual overview)
-   From gates to combinational circuits
-   From flip-flops to registers
-   From registers and ALU to datapath
-   From datapath and control unit to CPU
-   How memory and CPU work together
-   How a simple instruction is executed

## 38. Revision and Assessment

-   Number-system test
-   Logic-gate and truth-table test
-   Boolean algebra test
-   K-Map test
-   Combinational-circuit test
-   Sequential-circuit test
-   Computer-architecture test
-   Processor-design review

## 39. Practical Projects

1.  Binary calculator
2.  Logic-gate circuit collection
3.  Boolean expression simplifier (basic software project)
4.  Half-adder and full-adder design
5.  Multiplexer-based function implementation
6.  Digital counter
7.  Shift-register model
8.  Simple ALU
9.  Basic CPU datapath simulation
10. Small educational processor design

------------------------------------------------------------------------

# How We Will Study

For every individual concept:

1.  **KYA?** --- Understand what it is.
2.  **KYUN?** --- Understand why it exists and what problem it solves.
3.  **KAISE?** --- Understand its internal working and implementation.
4.  **Example** --- Work through a simple example together.
5.  **Practice** --- Solve a small task yourself.
6.  **Understanding check** --- Explain the concept in your own words or
    solve a short question.
7.  **Move forward only when the foundation is clear.**

## Study Rules

-   One concept at a time; no rushing.
-   Start from zero and do not assume prior knowledge.
-   Use simple Hinglish explanations.
-   Build intuition before formulas and notation.
-   Show every intermediate step in numerical problems.
-   Use truth tables and circuit diagrams when they genuinely help.
-   Give exercises before moving to the next concept.
-   Revisit a topic whenever something is unclear.
-   Keep a progress record phase by phase.

## Suggested Starting Point

**Phase 1 → Topic 1: What is Digital Electronics?**

We will begin with: - KYA: What is Digital Electronics? - KYUN: Why do
we need it? - KAISE: How does it represent and process information?

The first lesson will not assume that you already know binary, logic
gates, or Boolean algebra.
