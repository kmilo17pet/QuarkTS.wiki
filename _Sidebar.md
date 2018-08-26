# Contents:
### General info:
* [What is QuarkTS?](https://github.com/kmilo17pet/QuarkTS/wiki#what-is-quarkts)
    * [Timing Approach](https://github.com/kmilo17pet/QuarkTS/wiki#timing-approach)
* [Tasks](https://github.com/kmilo17pet/QuarkTS/wiki#tasks)
    * [Event Data](https://github.com/kmilo17pet/QuarkTS/wiki#event-data)
* [Activation Events](https://github.com/kmilo17pet/QuarkTSwiki/#activation-events)
    * [Time Elapse](https://github.com/kmilo17pet/QuarkTS/wiki#time-elapsed)
    * [Asynchronous](https://github.com/kmilo17pet/QuarkTS/wiki#asynchronous)
        * [Simple send](https://github.com/kmilo17pet/QuarkTS/wiki#simple-send)
        * [Dequeue (Queue extraction)](https://github.com/kmilo17pet/QuarkTS/wiki#dequeue-queue-extraction)
        * [Ring-Buffers](https://github.com/kmilo17pet/QuarkTS/wiki#linked-ring-buffers)
* [Core extensions](https://github.com/kmilo17pet/QuarkTS/wiki#core-extensions)
    * [Quark Finite State Machines (QFSM)](https://github.com/kmilo17pet/QuarkTS/wiki#quark-finite-state-machines-qsm)
    * [STimers](https://github.com/kmilo17pet/QuarkTS/wiki#stimers)
    * [CoRoutines](https://github.com/kmilo17pet/QuarkTS/wiki#coroutines)

***
* [Getting started with QuarkTS](https://github.com/kmilo17pet/QuarkTS/wiki/Getting-started-with-QuarkTS)
* [Implementation guidelines and application notes](https://github.com/kmilo17pet/QuarkTS/wiki/Implementation-guidelines-and-application-notes)
***

## APIS
### Scheduler Handling
* [qSchedulerSetup](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetup)
* [qSchedulerSysTick](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersystick)
* [qSchedulerRun](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulerrun)
* [qSchedulerRelease](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulerrelease)
* [qSchedulerSetReleaseCallback](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetreleasecallback)
* [qSchedulerSetInterruptsED](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetinterruptsed)
* [qSchedulerSetIdleTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetidletask)
### Scheduling scheme
* [qSchedulerAddxTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleraddxtask)
* [qSchedulerAddeTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleraddetask)
* [qSchedulerAddSMTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleraddsmtask)
* [qSchedulerRemoveTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulerremovetask)
### Task Asyncronous events
* [qTaskSendEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksendevent)
* [qTaskQueueEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskqueueevent)
### Task handling
* [qTaskSetTime](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksettime)
* [qTaskSetIterations](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksetiterations)
* [qTaskSetPriority](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksetpriority)
* [qTaskSetCallback](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksetcallback)
* [qTaskSetState](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksetstate)
* [qTaskSetData](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksetdata)
* [qTaskGetCycles](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskgetcycles)
* [qTaskClearTimeElapsed](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskcleartimeelapsed)
* [qTaskIsEnabled](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskisenabled)
* [qTaskLinkRBuffer](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasklinkrbuffer)
* [qTaskSelf](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskself)
### Ring-Buffers
* [qRBufferInit](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qrbufferinit)
* [qRBufferEmpty](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qrbufferempty)
* [qRBufferGetFront](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qrbuffergetfront)
* [qRBufferPopFront](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qrbufferpopfront)
* [qRBufferPush](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qrbufferpush)
### STimers - Software-based timers
* [qSTimerSet](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerset)
* [qSTimerExpired](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerexpired)
* [qSTimerDisarm](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerdisarm)
* [qSTimerFreeRun](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerfreerun)
* [qSTimerElapsed](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerelapsed)
* [qSTimerRemaining](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerremaining)
### Finite State machines (FSM)
* [qStateMachine_Init](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstatemachine_init)
* [qStateMachine_Run](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstatemachine_run)
* [qStateMachine_Attribute](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstatemachine_attribute)
### Co-routines
* [qCoroutineBegin & qCoroutineEnd](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinebegin-and-qcoroutineend)
* [qCoroutineYield](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutineyield)
* [qCoroutineRestart](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinerestart)
* [qCoroutineWaitUntil](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinewaituntil)
* [qCoroutinePositionGet](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinepositionget)
* [qCoroutinePositionRestore](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinepositionrestore)
* [qCoroutinePositionReset](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinepositionreset)
### Memory management
* [qMemoryHeapCreate](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qmemoryheapcreate)
* [qMemoryAlloc](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qmemoryalloc)
* [qMemoryFree](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qmemoryfree)


## Utility
### Extras
* [qSwapBytes](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qswapbytes)
* [qCheckEndianess](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcheckendianness)
* [qOutputRaw](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qoutputraw)
* [qOutputString](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qoutputstring)
* [qU32toX](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qu32tox)
* [qXtoU32](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qxtou32)
* [qItoA](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qitoa)
* [qUtoA]https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qutoa
* [qFtoA]https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qftoa
* [qIsNan]https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qisnan
* [qIsInf]https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qisinf
### Byte-Sized Buffers
* [qBSBuffer_Init](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_init)
* [qBSBuffer_Put](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_put)
* [qBSBuffer_Get](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_get)
* [qBSBuffer_Read](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_read)
* [qBSBuffer_Peek](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_peek)
* [qBSBuffer_Empty](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_empty)
* [qBSBuffer_IsFull](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_isfull)
* [qBSBuffer_Count](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qbsbuffer_count)
### Bit/Byte/Word Manipulation Macros
* qBitsSet(Register, Bits)
* qBitsClear(Register, Bits)
* qBitSet(Register, Bit)
* qBitClear(Register, Bit)
* qBitRead(Register,Bit)
* qBitToggle(Register,Bit)
* qBitWrite(Register, Bit, Value)
* qBitMakeByte(b7,b6,b5,b4,b3,b2,b1,b0)  or qByteMakeFromBits(b7,b6,b5,b4,b3,b2,b1,b0)
* qByteHighNibble(Register)
* qByteLowNibble(Register)
* qByteMergeNibbles(H,L)   
* qWordHighByte(Register)
* qWordLowByte(Register)
* qWordMergeBytes(H,L)
* qDWordHighWord(Register)
* qDWordLowWord(Register)
* qDWordMergeWords(H,L)