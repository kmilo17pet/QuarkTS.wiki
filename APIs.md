### Scheduler Handling
* [qSetup](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetup)
* [qISRHandler](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qisrhandler)
* [qSchedule](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedule)
* [qReleaseSchedule](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qreleaseschedule)
* [qReleaseScheduleCallback](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetreleaseschedcallback)
* [qSetInterruptsED](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetinterruptsed)
### Task creation
* [qCreateTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcreatetask)
* [qCreateEventTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcreateeventtask)
### Task Asyncronous events
* [qSendEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsendevent)
* [qQueueEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qqueueevent)
### Task handling
* [qSetIdleTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetidletask)
* [qSetTime](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsettime)
* [qSetIterations](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetiterations)
* [qSetPriority](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetpriority)
* [qSetCallback](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetcallback)
* [qEnable](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qenable)
* [qDisable](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qdisable)
* [qSetSpec](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetspec)
* [qSetUserData](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qsetuserdata)
* [qClearTimeElapsed](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcleartimeelapsed)
* [qIsEnabled](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qisenabled)
* [qGetCycles](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qgetcycles)
* [qIgnoreOverruns](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qignoreoverruns)
### STimers - Software-based timers
* [qSTimerSet](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerset)
* [qSTimerExpired](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerexpired)
* [qSTimerDisarm](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstimerdisarm)
### Finite State machines (FSM)
* [qStateMachine_Init](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstatemachine_init)
* [qStateMachine_Run](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qstatemachine_run)
### Coroutines
* [qCoroutineBegin & qCoroutineEnd](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinebegin-and-qcoroutineend)
* [qCoroutineYield](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutineyield)
* [qCoroutineRestart](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinerestart)
* [qCoroutineWaitUntil](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinewaituntil)


***


# qSetup

```c
void qSetup(qTime_t ISRTick, qTaskFcn_t IDLE_Callback, unsigned char QueueSize)
```

Task Scheduler Setup. This function is required and must be called once in the application main thread befone any tasks creation.

### Parameters:

* **ISRTick** - This parameter specifies the ISR background timer period in seconds(Floating-point format).

* **IDLE_Callback** - Callback function to the Idle Task. To disable the Idle Task functionality, pass NULL as argument.

* **QueueSize**- Size of the priority queue. This argument should be an integer number greater than zero

Usage Example:
```c
/*
TODO: The required ISR Code  
*/

void main(void){
     HardwareSetup();
     qSetup( 0.01, idleTask_callback, 5);
     /*
    TODO: Create tasks 
     */
}
```


***

# qISRHandler
```c
void qISRHandler(void)
```
Feed the scheduler tick and triggers time-elapsed tasks. This function is required, and must be called once inside the dedicated timer interrupt service routine. 

Usage Example:
```c

void interrupt Timer1ISR(void){ // hardware specific code
    qISRHandler(); // feed the QuarkTS tick
}

void main(void){
     /*
    TODO: Setup hardware and Create tasks 
     */
}
```


***


# qSchedule
```c
void qSchedule(void)
```
Execute the task-scheduler algorithm. It must be called once, after all tasks are created.


***

# qSetInterruptsED
```c
void qCreateTask(void (*Enabler)(void), void (*Disabler)(void))
```
Set the hardware-specific code for global interrupt enable/disable. Setting this allows you push Interrupt-safe data in the priority queue with _qQueueEvent_

### Parameters:

* **Enabler** - The function with hardware specific code that enables interrupts.
* **Disabler** - The function with hardware specific code that disables interrupts.


# qCreateTask
```c
int qCreateTask(qTask_t Identifier, qTaskFcn_t Callback, qPriority_t pValue, qTime_t tValue, qIteration_t iValue, qState_t  InitValue, void* USERDATA)
```
Creates a task defined by **Identifier**, that is scheduled to run every **tValue** seconds, **iValue** times and executing **Callback** method on every pass with **pValue** Priority.

### Parameters:

* **Identifier** - The task node identifier.

* **Callback** -  A pointer to a void callback method with a qEvent_t parameter as input argument.

* **pValue** - Task priority Value. [0(min) - 255(max)]

* **tValue** - Execution interval defined in seconds (floating-point format). For inmediate execution (tValue = *TIME_INMEDIATE*).

* **iValue** - Number of task executions (Integer value).  For indefinite execution (iValue = *PERIODIC* or *INDEFINITE*). 
Tasks do not remember the number of iteration set initially. After the iterations are done, internal iteration counter is 0. If you need to perform another set of iterations, you need to set the number of iterations again. 

Note 1: Tasks which performed all their iterations put their own state to **DISABLED**.

Note 2: Asynchronous triggers do not affect the iteration counter.

* **InitValue** - Specifies the initial state of the task (*ENABLED* or *DISABLED*).

* **USERDATA** - Represents the task arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 

### Return value:
Returns 0 on successs, otherwise returns -1;

Usage Example:
```c

qTask_t MyTask1;

void MyTask1_Callback(qEvent_t eventadata){
     /*
    TODO: Task code 
     */
}

/*
TODO: The required ISR Code  
*/
void main(void){
     /*
    TODO: Setup hardware 
     */
    qSetup( 0.005, NULL, 10); //set QuarkTS with a ISR tick of 5ms
    qCreateTask(MyTask1, MyTask1_Callback, 120, 0.5, PERIODIC, ENABLE, "my task argument");
     /*
    TODO: create more task and start the scheduler 
     */
}
```


***


# qCreateEventTask
```c
int qCreateEventTask(qTask_t Identifier, qTaskFcn_t Callback, qPriority_t pValue, void* USERDATA)
```
Creates a task defined by **Identifier** that is scheduled with **pValue** Priority, executing **Callback** method on every pass. This API creates a task with DISABLED state by default , so this task will be oriented to be executed only, when asynchronous events occurs. However, this behavior can be changed in execution time using *qSetTime* or *qSetIterations*.

### Parameters:

* **Identifier** - The task node identifier.

* **Callback** -  A pointer to a void callback method with a qEvent_t parameter as input argument.

* **pValue** - Task priority Value. [0(min) - 255(max)]

* **USERDATA** - Represents the task arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 

### Return value:
Returns 0 on successs, otherwise returns -1;

***


# qSendEvent
```c
void qSendEvent(qTask_t Identifier, void* eventdata)
```
Sends a simple asyncrohous event. This method marks the task as ready for execution, therefore, the planner will launch the task immediately according to the execution chain (even if task is disabled) and setting the Trigger flag  to "byAsyncEvent". Specific user-data can be passed through, and will be available inside the [EventData field](https://github.com/kmilo17pet/QuarkTS/wiki/QuarkTS#event-data), only in corresponding launch. 

### Parameters:

* **Identifier** - The task node identifier.

* **eventdata** - Specific event user-data.


***


# qQueueEvent
```c
int qQueueEvent(qTask_t Identifier, void* eventdata)
```
Insert an asyncrohous event in the FIFO priority queue. The task will be ready for execution according to the queue extraction (determined by priority), even if task is disabled (More info [here](https://github.com/kmilo17pet/QuarkTS/wiki/QuarkTS#dequeue-queue-extraction)). When extracted, the scheduler will set Trigger flag  to "byQueueExtraction". Specific user-data can be passed through, and will be available inside the [EventData field](https://github.com/kmilo17pet/QuarkTS/wiki/QuarkTS#event-data), only in corresponding launch. 

### Parameters:

* **Identifier** - The task node identifier.

* **eventdata** - Specific event user-data.

### Return value:
Return 0 if the event has been inserted in the queue, or -1 if an error occurred (The queue exceeds the size).



***


# qSetIdleTask
```c
void qSetIdleTask(qTask_t Identifier, qTaskFcn_t IDLE_Callback)
```
Establish the IDLE Task Callback

### Parameters:

* **IDLE_Callback** -  A pointer to a void callback method with a qEvent_t parameter as input argument.


***


# qSetTime
```c
void qSetTime(qTask_t Identifier, qTime_t Value)
```
Set/Change the Task execution interval

### Parameters:

* **Identifier** - The task node identifier.

* **Value** - Execution interval defined in seconds (floating-point format). For inmediate execution (tValue = *TIME_INMEDIATE*).


***


# qSetIterations
```c
void qSetIterations(qTask_t Identifier, qIteration_t Value)
```
Set/Change the number of task iterations

### Parameters:

* **Identifier** - The task node identifier.

* **Value** - Number of task executions (Integer value).  For indefinite execution (iValue = *PERIODIC* or *INDEFINITE*). 
Tasks do not remember the number of iteration set initially. After the iterations are done, internal iteration counter is 0. If you need to perform another set of iterations, you need to set the number of iterations again.


***


# qSetPriority
```c
void qSetPriority(qTask_t Identifier, qPriority_t Value)
```
Set/Change the task priority value

### Parameters:

* **Identifier** - The task node identifier.

* **Value** - Priority Value. [0(min) - 255(max)]


***


# qSetCallback
```c
void qSetCallback(qTask_t Identifier, qTaskFcn_t Callback)
```
Set/Change the task callback function

### Parameters:

* **Identifier** - The task node identifier.

* **Callback** - A pointer to a void callback method with a qEvent_t parameter as input argument.


***


# qEnable
```c
void qEnable(qTask_t Identifier)
```
Enable the task

### Parameters:

* **Identifier** - The task node identifier.


***


# qDisable
```c
void qDisable(qTask_t Identifier)
```
Disable the task

### Parameters:

* **Identifier** - The task node identifier.


***


# qSetSpec
```c
void qSetSpec(qTask_t Identifier, qTime_t tValue, qIteration_t iValue)
```
Set/Change the task time-interval and the number of task iterations.

### Parameters:

* **Identifier** - The task node identifier.

* **tValue** - Execution interval defined in seconds (floating-point format). For inmediate execution (tValue = *TIME_INMEDIATE*).

* **iValue** - Number of task executions (Integer value).  For indefinite execution (iValue = *PERIODIC* or *INDEFINITE*). 
Tasks do not remember the number of iteration set initially. After the iterations are done, internal iteration counter is 0. If you need to perform another set of iterations, you need to set the number of iterations again.



***


# qSetUserData
```c
void qSetUserData(qTask_t Identifier, void* UserData)
```
Retrieve the task user data

### Parameters:

* **Identifier** - The task node identifier.

### Return value:
A void pointer to the task user data.

***


# qClearTimeElapsed
```c
void qClearTimeElapsed(qTask_t Identifier)
```
Clear the elapsed time of the task. Restart the internal task tick;

### Parameters:

* **Identifier** - The task node identifier.


***


# qIsEnabled
```c
unsigned char qIsEnabled(qTask_t Identifier)
```
Retrieve the enabled/disabled state

### Parameters:

* **Identifier** - The task node identifier.

### Return value:
True if the task in on Enabled state, otherwise returns false.

***


# qGetCycles
```c
unsigned long qGetCycles(qTask_t Identifier)
```
Retrieve the number of task activations.

### Parameters:

* **Identifier** - The task node identifier.

### Return value:
A unsigned long value containing the number of task activations. 



***


# qIgnoreOverruns
```c
void qIgnoreOverruns(qTask_t Identifier)
```
Disable delayed activations when the task is behind the schedule.

### Parameters:

* **Identifier** - The task node identifier.


***


# qReleaseSchedule
```c
void qReleaseSchedule(void)
```
Disables the QuarkTS scheduling. The main thread will continue after the qSchedule() call.


***


# qSetReleaseSchedCallback
```c
void qSetReleaseSchedCallback(qTaskFcn_t Callback)
```
Set/Change the scheduler release callback function

### Parameters:

* **Callback** - A pointer to a void callback method with a qEvent_t parameter as input argument.


***


# qSTimerSet
```c
int qSTimerSet(qSTimer_t OBJ, qTime_t Time)
```
Set the expiration time for a STimer . On success, the STimer gets armed immediately 

### Parameters:

* **OBJ** - The STimer object.

* **Time** - The expiration time(Must be specified in seconds).
- Note 1: The scheduler must be running before using STimers.
- Note 2: The expiration time should be at least, two times greather than the scheduler-Tick.

### Return value:
Returns 0 on success, otherwise, returns -1. 


***


# qSTimerExpired
```c
unsigned char qSTimerExpired(qSTimer_t OBJ)
```
Non-Blocking Stimer check

### Parameters:

* **OBJ** - The STimer object.

### Return value:
Returns true when STimer expires, otherwise, returns false. 
* Note 1: A disarmed STimer also returns false.



***


# qSTimerDisarm
```c
void qSTimerDisarm(qSTimer_t OBJ)
```
Disarms the Stimer

### Parameters:

* **OBJ** - The STimer object.


***


# qStateMachine_Init
```c
int qStateMachine_Init(qSM_t FSM, qSM_State_t InitState, qSM_State_t SuccessState, qSM_State_t FailureState, qSM_State_t UnexpectedState);
```
Initializes a finite state machine (FSM).

### Parameters:

* **OBJ** - The FSM object.

* **InitState** - The first state to be performed. This argument is a pointer to a callback function, returning qSM_Status_t and with a qFSM_t pointer as input argument.

* **SuccessState** - State performed after a state finish with return status qSM_EXIT_SUCCESS. This argument is a pointer to a callback function  with a qFSM_t pointer as input argument.

* **FailureState** - State performed after a state finish with return status qSM_EXIT_FAILURE. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

* **UnexpectedState** - State performed after a state finish with return status value between -32766 and 32767. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

### Return value:
Returns 0 on successs, otherwise returns -1; 


***


# qStateMachine_Run
```c
void qStateMachine_Run(qSM_t FSM, void* Data)
```
Execute the Finite State Machine (FSM).

### Parameters:

* **FSM** - The FSM object.

* **Data** - Represents the FSM arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 


***


# qCoroutineBegin and qCoroutineEnd
```c
qCoroutineBegin{
  
}qCoroutineEnd;
```
Defines a Coroutine segment. Only one segment is allowed inside a task;
The qCoroutineBegin statement is used to declare the starting point of a Coroutine. It should be placed at the start of the function in which the Coroutine runs. qCoroutineEnd declare the end of the Coroutine. It must always be used together with a matching qCoroutineBegin statement.


***


# qCoroutineYield
This statement is only allowed inside a Coroutine segment. qCoroutineYield return the CPU control back to the scheduler but saving the execution progress. With the next task activation,  the Coroutine will resume the execution  after the last 'qCoroutineYield' statement.


***


# qCoroutineRestart
This statement cause the running Coroutine to restart its execution at the place of the qCoroutineBegin statement.

***


# qCoroutineWaitUntil
```c
qCoroutineWaitUntil(_CONDITION_)
```
Yields until the logical condition being true