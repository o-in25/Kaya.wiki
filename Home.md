Level 2 of Kaya instantiates the key operating system concept that active entities at one layer are just data structures at lower layers. In this case, the active entities at a higher level are processes (i.e. programs in execution) and the data structure(s) that represent them at this level are process control blocks (ProcBlk’s).
4
2.1. THE ALLOCATION AND DEALLOCATION OF PROCBLK’S 5
/* process control block type */ typedef struct pcb t {
/* process queue fields */ struct pcb t *p next,
/* process tree fields */ *p prnt,
/* pointer to next entry */
/* pointer to parent     */
/* pointer to 1st child  */
/* pointer to sibling    */
/* processor state */
/* pointer to sema4 on */ /* which process blocked */
      state t int
*p child, *p sib;
p s;
*p semAdd;
   /* plus other entries to be added later */ } pcbt;
The queue manager will implement four ProcBlk related functions:
• The allocation and deallocation of ProcBlk’s.
• The maintenance of queues of ProcBlk’s.
• The maintenance of trees of ProcBlk’s.
• The maintenance of a single sorted list of active semaphore descriptors, each of which supports a queue of ProcBlk’s.
2.1 The Allocation and Deallocation of ProcBlk’s
One may assume that Kaya supports no more that MAXPROC concurrent pro- cesses; where MAXPROC should be set to 20 (in the file CONST.H).1 Thus this level needs a “pool” of MAXPROC ProcBlk’s to allocate from and deallocate to. Assuming that there is a set of MAXPROC ProcBlk’s, the free or unused ones can
1The recommended installation location for a “starter” CONST.H is /USR/LOCAL/SHARE/KAYA/
  
6 CHAPTER 2. PHASE 1 - LEVEL 2: THE QUEUES MANAGER
be kept on a NULL-terminated single linearly linked list (using the p next field), called the pcbFree List, whose head is pointed to by the variable pcbFree h.
To support the allocation and deallocation of ProcBlk’s there should be the following three externally visible functions:
• ProcBlk’s which are no longer in use can be returned to the pcbFree list by using the method:
void freePcb(pcb t *p)
/* Insert the element pointed to by p onto the pcbFree list. */ • ProcBlk’s should be allocated by using:
pcb t *allocPcb()
/* Return NULL if the pcbFree list is empty. Otherwise, remove an element from the pcbFree list, provide initial values for ALL of the ProcBlk’s fields (i.e. NULL and/or 0) and then return a pointer to the removed element. ProcBlk’s get reused, so it is important that no previous value persist in a ProcBlk when it gets reallocated. */
There is still the question of how one acquires storage for MAXPROC ProcBlk’s and gets these MAXPROC ProcBlk’s initially onto the pcbFree list. Unfortu- nately, there is no malloc() feature to acquire dynamic (i.e. non-automatic) storage that will persist for the lifetime of the OS and not just the lifetime of the function they are declared in. Instead, the storage for the MAXPROC ProcBlk’s will be allocated as static storage. A static array of MAXPROC ProcBlk’s will be declared in initPcbs(). Furthermore, this method will insert each of the MAXPROC ProcBlk’s onto the pcbFree list.
• To initialize the pcbFree List: initPcbs()
/* Initialize the pcbFree list to contain all the elements of the static array of MAXPROC ProcBlk’s. This method will be called only once during data structure initialization. */
    
2.2. PROCESS QUEUE MAINTENANCE 7
2.2 Process Queue Maintenance
The methods below do not manipulate a particular queue or set of queues. Instead they are generic queue manipulation methods; one of the parameters is a pointer to the queue upon which the indicated operation is to be performed.
The queues of ProcBlk’s to be manipulated, which are called process queues, are all single circularly linked, via the p next pointer field, lists. Instead of a head pointer, each queue will be pointed at by a tail pointer. One may optionally wish to make all these queues double circularly linked lists for greater efficiency. (This requires adding a p prev pointer to the pcb t structure definition.)
Figure 2.1: Process Queue
To support process queues there should be the following externally visible functions:
pcb t *mkEmptyProcQ()
/* This method is used to initialize a variable to be tail pointer to a process queue.
Return a pointer to the tail of an empty process queue; i.e. NULL. */
int emptyProcQ(pcb t *tp)
/* Return TRUE if the queue whose tail is pointed to by tp is empty.
Return FALSE otherwise. */
insertProcQ(pcb t **tp, pcb t *p)
/* Insert the ProcBlk pointed to by p into the process queue whose tail-pointer is pointed to by tp. Note the double indirection through tp to allow for the possible updating of the tail pointer as well. */
        
8 CHAPTER 2. PHASE 1 - LEVEL 2: THE QUEUES MANAGER
pcb t *removeProcQ(pcb t **tp)
/* Remove the first (i.e. head) element from the process queue whose tail-pointer is pointed to by tp. Return NULL if the process queue was initially empty; otherwise return the pointer to the removed ele- ment. Update the process queue’s tail pointer if necessary. */
pcb t *outProcQ(pcb t **tp, pcb t *p)
/* Remove the ProcBlk pointed to by p from the process queue whose tail-pointer is pointed to by tp. Update the process queue’s tail pointer if necessary. If the desired entry is not in the indicated queue (an error condition), return NULL; otherwise, return p. Note that p can point to any element of the process queue. */
pcb t *headProcQ(pcb t *tp)
/* Return a pointer to the first ProcBlk from the process queue whose tail is pointed to by tp. Do not remove this ProcBlkfrom the process queue. Return NULL if the process queue is empty. */
2.3 Process Tree Maintenance
In addition to possibly participating in a process queue, ProcBlk’s are also orga- nized into trees of ProcBlk’s, called process trees. The p prnt, p child, and p sib pointers are used for this purpose.
The process trees should be implemented as follows. A parent ProcBlk con- tains a pointer (p child) to a NULL-terminated single linearly linked list of its child ProcBlk’s. Each child process has a pointer to its parent ProcBlk (p prnt) and possibly the next child ProcBlk of its parent (p sib). For greater efficiency you may want to make the linked list of child ProcBlk’s a NULL-terminated dou- ble linearly linked list.
To support process trees there should be the following externally visible func- tions:
int emptyChild(pcb t *p)
/* Return TRUE if the ProcBlk pointed to by p has no children. Re-
turn FALSE otherwise. */
insertChild(pcb t *prnt, pcb t *p)
                
2.4. THE ACTIVE SEMAPHORE LIST 9
Figure 2.2: Process Tree
/* Make the ProcBlk pointed to by p a child of the ProcBlk pointed
to by prnt. */
pcb t *removeChild(pcb t *p)
/* Make the first child of the ProcBlk pointed to by p no longer a child of p. Return NULL if initially there were no children of p. Otherwise, return a pointer to this removed first child ProcBlk. */
pcb t *outChild(pcb t *p)
/* Make the ProcBlk pointed to by p no longer the child of its parent. If the ProcBlk pointed to by p has no parent, return NULL; otherwise, return p. Note that the element pointed to by p need not be the first child of its parent. */
2.4 The Active Semaphore List
A semaphore is an important operating system concept which is needed for Phase 2/Level 3. While understanding semaphores is not needed for this level, this level nevertheless implements an important data structure/abstraction which supports Kaya’s implementation of semaphores.
For the purposes of this level it is sufficient to think of a semaphore as an integer. Associated with this integer is its address (semaphores, like all integers, have a physical address) and a process queue. A semaphore is active if there is at
     
10 CHAPTER 2. PHASE 1 - LEVEL 2: THE QUEUES MANAGER
least one ProcBlk on the process queue associated it. (i.e. The process queue is not empty: emptyProcQ(s procq) is FALSE.)
The following implementation is suggested: Maintain a sorted NULL-terminated single linearly linked list (using the s next field) of semaphore descriptors whose head is pointed to by the variable semd h. The list semd h points to will rep- resent the Active Semaphore List (ASL). Keep the ASL sorted in ascending order using the s semAdd field as the sort key.
/* semaphore descriptor type */ typedef struct semd t {
struct semd t *s next; /* next element on the ASL */ int *ssemAdd; /*pointertothesemaphore*/ pcb t *s procQ; /* tail pointer to a */
                              /* process queue           */
} semd t;
Maintain a second list of semaphore descriptors, the semdFree list, to hold the unused semaphore descriptors. This list, whose head is pointed to by the variable semdFree h, is kept, like the pcbFree list, as a NULL-terminated single linearly linked list (using the s next field).
The semaphore descriptors themselves should be declared, like the ProcBlk’s, as a static array of size MAXPROC of type semd t.
There is no reason to make the ASL doubly linked, though for greater ASL traversal efficiency one may opt to place a dummy node at either the head or both the head and tail of the ASL. (In this case the size of the static array will increase by either one or two.)
               
2.4. THE ACTIVE SEMAPHORE LIST 11
Figure 2.3: Active Semaphore List
To support the ASL there should be the following externally visible functions:
int insertBlocked(int *semAdd, pcb t *p)
/* Insert the ProcBlk pointed to by p at the tail of the process queue associated with the semaphore whose physical address is semAdd and set the semaphore address of p to semAdd. If the semaphore is currently not active (i.e. there is no descriptor for it in the ASL), allo- cate a new descriptor from the semdFree list, insert it in the ASL (at
  
12
CHAPTER 2. PHASE 1 - LEVEL 2: THE QUEUES MANAGER
the appropriate position), initialize all of the fields (i.e. set s semAdd to semAdd, and s procq to mkEmptyProcQ()), and proceed as above. If a new semaphore descriptor needs to be allocated and the semdFree list is empty, return TRUE. In all other cases return FALSE. */
  pcb t *removeBlocked(int *semAdd)
/* Search the ASL for a descriptor of this semaphore. If none is found, return NULL; otherwise, remove the first (i.e. head) ProcBlk from the process queue of the found semaphore descriptor and re- turn a pointer to it. If the process queue for this semaphore becomes empty (emptyProcQ(s procq) is TRUE), remove the semaphore descriptor from the ASL and return it to the semdFree list. */
pcb t *outBlocked(pcb t *p)
/* Remove the ProcBlk pointed to by p from the process queue asso- ciated with p’s semaphore (p→ p semAdd) on the ASL. If ProcBlk pointed to by p does not appear in the process queue associated with p’s semaphore, which is an error condition, return NULL; otherwise, return p. */
pcb t *headBlocked(int *semAdd)
/* Return a pointer to the ProcBlk that is at the head of the pro- cess queue associated with the semaphore semAdd. Return NULL if semAdd is not found on the ASL or if the process queue associ- ated with semAdd is empty. */
initASL(
/* Initialize the semdFree list to contain all the elements of the array
static semd t semdTable[MAXPROC]
This method will be only called once during data structure initializa- tion. */
2.5 Nuts and Bolts
There is no one right way to implement the functionality of this level. One ap- proach is to create two modules: one for the ASL and one for ProcBlk initializa- tion/allocation/deallocation, process queue maintenance, and process tree mainte- nance.
       
2.6. TESTING 13
The second module, PCB.C, in addition to the public and HIDDEN/private helper functions, will also contain the declaration for the private global variable that points to the head of the pcbFree list
HIDDEN pcb t *pcbFree h;
The ASL module, ASL.C, in addition to the public and HIDDEN/private helper functions, will also contain the declarations for semd h and semdFree h
HIDDEN semd t *semd h, *semdFree h;
Since the ASL module will make calls to the process queue module to ma- nipulate the process queue associated with each active semaphore, this module should
     #include ’’pcb.e’’
This will insure that the ASL can only use the externally visible functions from PCB.C for maintaining its process queues.
Furthermore, the declaration for pcb t would then be placed in TYPES.H.2 This is because many other modules will need to access this definition. The dec- laration for semd t is placed in ASL.C because no other module will ever need to access this definition; hence it is local to the module.
As with any non-trivial system, you are strongly encouraged to use the make program to maintain your code. A sample make file has been supplied for you to use.
2.6 Testing
There is a provided test file, P1TEST.C that will “exercise” your code.3
You should compile the three source files separately using the commands:
MIPSEL-LINUX-GCC -ANSI -PEDANTIC -WALL -C PCB.C MIPSEL-LINUX-GCC -ANSI -PEDANTIC -WALL -C ASL.C MIPSEL-LINUX-GCC -ANSI -PEDANTIC -WALL -C P1TEST.C
The three object files should then be linked together using the command:
MIPSEL-LINUX-LD -T /USR/LOCAL/SHARE/UMPS2/ELF32LTSMIP.H.UMPSCORE.X /USR/LOCAL/LIB/UMPS2/CRTSO.O P1TEST.O ASL.O PCB.O /USR/LOCAL/LIB/UMPS2/LIBUMPS.O -O KERNEL
2The recommended installation location for a “starter” TYPES.H is /USR/LOCAL/SHARE/KAYA/
3The recommended installation location for P1TEST.C along with a sample Makefile is /USR/LOCAL/SHARE/KAYA/
          
14 CHAPTER 2. PHASE 1 - LEVEL 2: THE QUEUES MANAGER
The files ELF32LTSMIP.H.UMPSCORE.X, CRTSO.O, and LIBUMPS.O are part of the μMPS2 distribution. /USR/LOCAL/XXXX/UMPS2/ are the recommended installation locations for these files. Make sure you know where they are installed in your local environment and alter this command appropriately. The order of the object files in this command is important: specifically, the first two support files must be in their respective positions.4
The linker produces a file in the ELF object file format which needs to be converted prior to its use with μMPS2. This is done with the command:
UMPS2-ELF2UMPS -K KERNEL which produces the file KERNEL.CORE.UMPS
Finally, your code can be tested by launching μMPS2. Entering: UMPS2
without any parameters loads the file KERNEL.CORE.UMPS by default. See Chapter 9-pops for details on using the μMPS2 simulator and it GUI interface.
Hopefully the above will illustrate the benefits for using a Makefile to auto- mate the compiling, linking, and converting of a collection of source files into a μMPS2 executable file.
The test program reports on its progress by writing messages to TERMINAL0. These messages are also added to one of two memory buffers; errbuf for error messages and okbuf for all other messages. At the conclusion of the test pro- gram, either successful or unsuccessful, μMPS2 will display a final message and then enter an infinite loop. The final message will either be SYSTEM HALTED for successful termination, or KERNEL PANIC for unsuccessful termination.