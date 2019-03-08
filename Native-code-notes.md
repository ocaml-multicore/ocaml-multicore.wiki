# Concurrency primitives

## Signature

    (* raw continuation *)
    type ('a,'b) stack
    perform  : 'a eff -> 'a
    resume   : ('a,'b) stack -> ('c -> 'a) -> 'c -> 'b
    delegate : 'a eff -> ('a,'b) stack -> 'b
    
    type ('c,'b) hval = 'c -> 'b
    type 'b hexn = exn -> 'b
    type ('c,'b) heff = 'c effect -> ('c,'b) stack -> 'b
    caml_alloc_stack : ('c,'b) hval -> 'b hexn -> ('c,'b) heff -> ('a,'b) stack

## Arity

perform  : 1  
resume   : 3  
delegate : 2  

# Stack layout at `caml_start_program` (vanilla amd64)

`caml_start_program` is used both to start execution of the main OCaml code as well as for callbacks from C to OCaml. The interface has the following stack layout:

           +--------------+
           |              |
           /     OCaml    /
    +----->/     frames   / (* Only if Callback from C *)
    |      /              /
    |      |              |
    |  +-->+--------------+
    |  |   |              |
    |  |   /       C      /
    |  |   /     frames   / (* Arbitrary size *)
    |  |   /              /
    |  |   |              |
    |  |   +--------------+ <-- top of caml_start_program
    |  |   |    gc_regs   | (* Pointer to register block *)
    |  |   +--------------+
    |  |   | last_retaddr | (* last return address in OCaml Code. == 1 if not callback *)
    |  |   +--------------+
    |  +---|  bot_of_stk  | (* beginning of the OCaml stack chunk *)
    |      +--------------+
    |      |    exn_ip    | (* instruction pointer for the exception handler; a catch-all exception handler *)
    |      +--------------+
    +------|    exn_ptr   | (* exception pointer of previous handler *)
           +--------------+ <-- bottom of caml_start_program
           |  return_addr | (* amd64.S:LBL(107) *)
           +--------------+
           |              |
           /     OCaml    /
           /     frames   / 
           /              /
           |              |
           +--------------+
 
# Bytecode stack layout

Stack grows downward from high to low. The address Stack_high(stack) > Stack_base(stack).

    +------------+ <-- Stack_high(stack)
    |            |
    /    valid   /
    /   frames   / (* Arbitrary size *)
    /            /
    /~~~~~~~~~~~~/ <-- sp
    /            /
    /   garbage  /
    |            |
    +------------+ <-- Stack_threshold(stack)
    |            |
    /  reserved  / (* 16 words *)
    |            |
    +------------+ <-- Stack_base(stack)
    |   parent   |
    +------------+
    |    heff    |
    +------------+
    |    hexn    |
    +------------+
    |    hval    |
    +------------+
    |   dirty    |
    +------------+ 
    |     sp     | 
    +------------+ <-- stack
    
`sp` value is valid when the stack is not active i.e, stack is a continuation. `dirty` is true if the stack needs to be scanned by the GC; signifies that the stack has been mutated since the last GC. `hval`/`hexn`/`heff` is the closure for handler returning value/exception/effect. `parent` is the pointer to the parent stack. 
    
# ABI: Unix on x86-64

## C Calling convention 

### Arguments

integer arguments (in order): %rdi, %rsi, %rdx, %rcx, %r8, %r9   
floating point arguments: %xmm0–%xmm7   

### Return

integer: %rax, %rdx   
floating point: %xmm0, %xmm1   

### Callee-saved registers (preserved across calls)

%rbx, %rbp, %r12-r15  

For more information, see [2].  

## OCaml Calling convention

### No callee-saved registers

This is makes exception handlers really cheap. There is no need to save registers when entering a try block other than saving the stack pointer. Raising an exception just needs to restore the stack pointer. For the same reason, context switches become really cheap. There is no need to save registers when capturing a continuation. For more information, see [1].

### Calling convention

The information has been gleaned from [`asmcomp/amd64/proc.ml`](https://github.com/ocaml/ocaml/blob/trunk/asmcomp/amd64/proc.ml). 
  
    Register map:  
        rax         0  
        rbx         1  
        rdi         2  
        rsi         3  
        rdx         4  
        rcx         5  
        r8          6  
        r9          7  
        r12         8  
        r13         9  
        rbp         12  
        r10         10  
        r11         11  
        r14         trap pointer  
        r15         allocation pointer  
        
        xmm0 - xmm15  100 - 115  

 * rax - r13: OCaml function arguments (upto 10). Note that this is specifically different from what is described in [3] due to (PR#5707): r11 should not be used for parameter passing, as it can be destroyed by the dynamic loader according to SVR4 ABI.
Linux's dynamic loader also destroys r10. The rest are passed on the stack, leftmost-first-in.
 * rax: OCaml function result
 * xmm0 - xmm9: OCaml floating-point function arguments
 * xmm0: OCaml floating-point function result

## C calling convention

There are no user-visible changes to the OCaml-C calling convention, however the mechanics of preparing these calls has changed in multicore due to the runtime managing OCaml's stacks which necessitates switching to the C stack for calls to C.

https://github.com/ocamllabs/ocaml-multicore/blob/b6d624f832f2e6f72b2d4a2ae4919f1830d97582/asmcomp/amd64/emit.mlp#L593 contains the bulk of the changes and deals with three cases for OCaml-C calls.

The first is when there are arguments on the stack. These are copied from the OCaml stack to the C stack so the caller finds them in the expected place. The bounds of the stack region are stored in the `r12` and `r13` registers and then `caml_c_call_stack_args` is called which saves the OCaml stack, switches to the C stack, copies the arguments over and the performs the call. On return, it restores the registers, switches the stack and jumps back.

The second case is when there are no arguments on the stack but the C call is `alloc` (alloc here really stands for allocation, calling gc, throwing exceptions). Here we call [`caml_c_call`](https://github.com/ocamllabs/ocaml-multicore/asmrun/amd64.S#L552), this takes care of saving the registers so the GC can find roots before switching stacks to the C stack and calling the function.

The final case is when there are no arguments on the stack and the C call is not `alloc`. Here the pointer to the OCaml stack (`rsp`) is saved in `rbp`, `rsp` is changed to the domain field `Domain_c_stack` and the C function is then called. On return, we restore `rsp` from `rbp`.

# ABI: Unix on aarch64

## OCaml register map

    Integer register map:
      x0 - x15              general purpose (caller-save)                                                  
      x16, x17              temporaries (used by call veeners)
      x18                   platform register (reserved)                                                   
      x19 - x25             general purpose (callee-save)                                                  
      x26                   trap pointer                                                                   
      x27                   alloc pointer
      x28                   alloc limit                                                                    
      x29                   frame pointer                                                                  
      x30                   return address                                                                 
      sp / xzr              stack pointer / zero register
    Floating-point register map:                                                                          
      d0 - d7               general purpose (caller-save)                                                  
      d8 - d15              general purpose (callee-save)                                                  
      d16 - d31             generat purpose (caller-save)                                                  

## OCaml calling convention

    first integer args in r0...r15
    first float args in d0...d15
      remaining args on stack.
    Return values in r0...r15 or d0...d15.

## C calling convention

    first integer args in r0...r7
    first float args in d0...d7
      remaining args on stack.
    Return values in r0...r1 or d0.

# Native codegen

## Phases

  * Instruction selection (selection.ml)
  * Allocation combining (comballoc.ml)
  * CSE (CSE.ml)
  * Deadcode elimination / liveness analysis (deadcode.ml)
  * Register spilling (spill.ml)
  * Live range splitting (split.ml)
  * Linearization (liner.ml)
  * Instruction scheduling (scheduling.ml)
  * Emit (emit.ml)

# Exceptions in native code

Exceptions in OCaml native builds upon the usual call/return semantics of the underlying machine. In particular, exception mechanism does not use `setjmp()/longjmp()`, becuase of OCaml's calling convention which does not use any callee saved registers. Hence, exceptional return can appear just like a return.

## Setting up exception handler

  1. push exception code location. Assuming LBL(108) has the exception handler code, the first step is
  
        lea     LBL(108)(%rip), %r13
        pushq   %r13

  2. push previous exception pointer. The exception pointer is maintained in %r14. Hence,
  
        push    %r14

  3. save the new exception pointer. This is the current stack pointer. Hence,

        movq    %rsp, %r14

## Raising an exception
  
  1. unwind the stack. Since the exception pointer is maintained in %r14, simply perform
  
        movq    %r14, %rsp

  2. restore the previous exception handler. Since the last thing that was pushed while setting up the exception handler is the previous exception pointer, just do
  
        popq    %r14

  3. Now just return as if the function has returned.
  
        ret

The `ret` instruction pops the `ip` from the stack and jumps to it. Since this is now the exception pointer code, the exection continues at LBL(108).

---------------

[1] https://github.com/whitequark/ocaml-llvm-ng/blob/master/doc/abi.md  
[2] www.x86-64.org/documentation/abi.pdf  
[3] http://stackoverflow.com/questions/11322163/ocaml-calling-convention-is-this-an-accurate-summary