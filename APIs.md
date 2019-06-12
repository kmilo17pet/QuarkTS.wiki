
# Scheduler Handling

## qSchedulerSetup

```c
void qSchedulerSetup(qGetTickFcn_t TickProvider, qTime_t ISRTick, qTaskFcn_t IDLE_Callback, uint8_t QueueSize)
```

Task Scheduler Setup. This function is mandatory and must be called once in the application main thread before any tasks creation and STimers usage.

### Parameters:

* **TickProvider** - The function that provides the tick value. If the user application uses the qSchedulerSysTick from the ISR, this parameter can be NULL.
Note: Function should take void and return a 32bit value.

* **ISRTick** - This parameter specifies the ISR background timer period in seconds(Floating-point format).

* **IDLE_Callback** - Callback function to the Idle Task. To disable the Idle Task functionality, pass NULL as argument.

* **QueueSize**- Size of the priority queue. This argument should be an integer number greater than zero.

Usage Example:
```c
/*
TODO: The required ISR Code  
*/

void main(void){
     HardwareSetup();
     qSchedulerSetup(NULL, 0.01, idleTask_callback, 5);
     /*
    TODO: Create tasks 
     */
}
```


***

## qSchedulerSysTick
```c
void qSchedulerSysTick(void)
```
Feed the scheduler system tick. If TickProviderFcn is not provided in qSchedulerSetup, this call is mandatory and must be called once inside the dedicated timer interrupt service routine (ISR).  

Usage Example:
```c

void interrupt Timer1ISR(void){ // hardware specific code
    qSchedulerSysTick(); // feed the QuarkTS tick
}

void main(void){
     /*
    TODO: Setup hardware and Create tasks 
     */
}
```


***


## qSchedulerRun
```c
void qSchedulerRun(void)
```
Executes the task-scheduler scheme. It must be called once after the task pool has been defined.

   - Note : qSchedulerRunkeeps the application in an endless loop.


***

## qSchedulerSetInterruptsED
```c
void qSchedulerSetInterruptsED(void (*Restorer)(uint32_t), uint32_t (*Disabler)(void))
```
Set the hardware-specific code for global interrupt enable/disable. Setting this allows you push Interrupt-safe data in the priority queue with _qTaskQueueEvent_.

### Parameters:

* **Restorer** - The function with hardware specific code that enables and restores interrupts.
* **Disabler** - The function with hardware specific code that disables interrupts (Optionally can return the interrupt flags).


## qSchedulerSetIdleTask
```c
void qSchedulerSetIdleTask(qTaskFcn_t IDLE_Callback)
```
Establish the IDLE Task Callback.

### Parameters:

* **IDLE_Callback** -  A pointer to a void callback method with a qEvent_t parameter as input argument.


***


## qSchedulerRelease
```c
void qSchedulerRelease(void)
```
Disables the QuarkTS scheduling. The main thread will continue after the qSchedulerRun() call.


***


## qSchedulerSetReleaseCallback
```c
void qSchedulerSetReleaseCallback(qTaskFcn_t Callback)
```
Set/Change the scheduler release callback function.

### Parameters:

* **Callback** - A pointer to a void callback method with a qEvent_t parameter as input argument.


***
# Scheduling scheme

## qSchedulerAdd_Task
```c
qBool_t qSchedulerAdd_Task(qTask_t *Task, qTaskFcn_t CallbackFcn, qPriority_t Priority, qTime_t Time, qIteration_t nExecutions, qState_t  InitialState, void* arg)
```
Add a task to the scheduling scheme. The task is scheduled to run every **Time** seconds, **nExecutions** times and executing **CallbackFcn** method on every pass.

### Parameters:

* **Task** -  A pointer to the task node.

* **CallbackFcn** -  A pointer to a void callback method with a qEvent_t parameter as input argument.

* **Priority** - Task priority Value. [0(min) - 255(max)]

* **Time** - Execution interval defined in seconds (floating-point format). For immediate execution (Time= *qTimeInmediate (This )*).
 > Note : Task defined with qTimeInmediate will always have a qReady state in every scheduling cycle, this will prevent that "Idle task" gets dispatched.

* **nExecutions** - Number of task executions (Integer value).  For indefinite execution (nExecutions= *qPeriodic* or *qIndefinite*). 
Tasks do not remember the number of iteration set initially. After the iterations are done, internal iteration counter is 0. If you need to perform another set of iterations, you need to set the number of iterations again and resume the task. 

 > Note 1: Tasks which performed all their iterations put their own state to **qDisabled**(Suspended).

 > Note 2: Asynchronous triggers do not affect the iteration counter.

* **InitialState** - Specifies the initial state of the task (*qEnabled* or *qDisabled*).

* **arg** - Represents the task arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 

### Return value:
Returns qTrue on success, otherwise returns qFalse;

Usage Example:
```c

qTask_t MyTask1;

void MyTask1_Callback(qEvent_t e){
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
    qSchedulerSetup(NULL, 0.005, NULL, 10); //set QuarkTS with a ISR tick of 5ms
    qSchedulerAdd_Task(&MyTask1, MyTask1_Callback, 120, 0.5, PERIODIC, qEnabled, "my task argument");
     /*
    TODO: add more tasks and start the scheduler 
     */
}
```


***


## qSchedulerAdd_EventTask
```c
qBool_t qSchedulerAdd_EventTask(qTask_t *Task, qTaskFcn_t CallbackFcn, qPriority_t Priority, void* arg)
```
Add a task to the scheduling scheme. The task is scheduled executing **Callback** method when triggered. This API creates a task with qDisabled state by default , so this task will be oriented to be executed only, when asynchronous events occurs. However, this behavior can be changed in execution time using [qTaskSetTime](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksettime) or [qTaskSetIterations](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksetiterations).

### Parameters:

* **Task** -  A pointer to the task node.

* **CallbackFcn** -  A pointer to a void callback method with a qEvent_t parameter as input argument.

* **Priority** - Task priority Value. [0(min) - 255(max)].

* **arg** - Represents the task arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 

### Return value:
Returns qTrue on success, otherwise returns qFalse;

***

## qSchedulerAdd_StateMachineTask
```c
qBool_t qSchedulerAdd_StateMachineTask(qTask_t *Task, qPriority_t Priority, qTime_t Time, qSM_t *StateMachine, qSM_State_t InitState, qSM_ExState_t BeforeAnyState, qSM_ExState_t SuccessState, qSM_ExState_t FailureState, qSM_ExState_t UnexpectedState, qState_t InitialTaskState, void *arg)
```
Add a task to the scheduling scheme running a dedicated state-machine. The task is scheduled to run every **Time** seconds in PERIODIC mode. The event info will be available as a generic pointer inside the **Data** field of the qSM_t pointer passed as input argument inside every state.

### Parameters:

* **Task** -  A pointer to the task node.

* **Priority** - Task priority Value. [0(min) - 255(max)].

* **Time** - Execution interval defined in seconds (floating-point format). For inmediate execution (Time= *qTimeInmediate*).

* **StateMachine** - A pointer to Finite State-Machine (FSM) object.

* **InitState** - The first state to be performed. This argument is a pointer to a callback function, returning qSM_Status_t and with a qFSM_t pointer as input argument.

* **BeforeAnyState** - A state called before the normal state machine execution. This argument is a pointer to a callback function,  with a qSM_t pointer as input argument.

* **SuccessState** - State performed after a state finish with return status qSM_EXIT_SUCCESS. This argument is a pointer to a callback function  with a qFSM_t pointer as input argument.

* **FailureState** - State performed after a state finish with return status qSM_EXIT_FAILURE. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

* **UnexpectedState** - State performed after a state finish with return status value between -32766 and 32767. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

* **InitialState** - Specifies the initial state of the task (*qEnabled* or *qDisabled*).

* **arg** - Represents the task arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 

### Return value:
Returns qTrue on success, otherwise returns qFalse;

***

## qSchedulerRemoveTask
```c
qBool_t qSchedulerRemoveTask(qTask_t *Task)
```
Remove the task from the scheduling scheme.

### Parameters:

* **Task** -  A pointer to the task node.

### Return value:
Return qTrue if success, otherwise returns qFalse.



# Task Asynchronous events

## qTaskSendEvent
```c
void qTaskSendEvent(qTask_t *Task, void* eventdata)
```
Sends a simple asynchronous event. This method marks the task as ready for execution, therefore, the planner will launch the task immediately according to the execution chain (even if task is disabled) and setting the Trigger flag  to "byAsyncEvent". Specific user-data can be passed through, and will be available inside the [EventData field](https://github.com/kmilo17pet/QuarkTS/wiki/QuarkTS#event-data), only in corresponding launch. 

### Parameters:

* **Task** -  A pointer to the task node.

* **eventdata** - Specific event user-data.

### Return value:

Return qTrue on success, otherwise qFalse.

***


## qTaskQueueEvent
```c
qBool_t qTaskQueueEvent(qTask_t *Task, void* eventdata)
```
Insert an asynchronous event in the FIFO priority queue. The task will be ready for execution according to the queue extraction (determined by priority), even if task is disabled (More info [here](https://github.com/kmilo17pet/QuarkTS/wiki/QuarkTS#dequeue-queue-extraction)). When extracted, the scheduler will set Trigger flag  to "byQueueExtraction". Specific user-data can be passed through, and will be available inside the [EventData field](https://github.com/kmilo17pet/QuarkTS/wiki/QuarkTS#event-data), only in corresponding launch. 

### Parameters:

* **Task** -  A pointer to the task node.

* **eventdata** - Specific event user-data.

### Return value:
Return qTrue if the event has been inserted in the queue, or qFalse if an error occurred or the queue exceeds the size.


##  qSchedulerSpreadEvent
```c
qBool_t qSchedulerSpreadEvent(void *eventdata, qTaskSendEventMode_t mode)
```
Spread an event among all the tasks in the scheduling scheme. 

### Parameters:

* **eventdata** - Specific event user-data.

* **mode** -  the method used to spread the event: QSEND_EVENT_SIMPLE or QSEND_EVENT_QUEUED.

### Return value:

qTrue if the event could be spread in all tasks. Otherwise qFalse. 


***

# Task handling

## qTaskSetTime
```c
void qTaskSetTime(qTask_t *Task, qTime_t Value)
```
Set/Change the Task execution interval.

### Parameters:

* **Task** -  A pointer to the task node.

* **Value** - Execution interval defined in seconds (floating-point format). For immediate execution (tValue = *TIME_IMMEDIATE*).


***


## qTaskSetIterations
```c
void qTaskSetIterations(qTask_t *Task, qIteration_t Value)
```
Set/Change the number of task iterations.

### Parameters:

* **Task** -  A pointer to the task node.

* **Value** - Number of task executions (Integer value).  For indefinite execution (iValue = *PERIODIC* or *INDEFINITE*). 
Tasks do not remember the number of iteration set initially. After the iterations are done, internal iteration counter is 0. If you need to perform another set of iterations, you need to set the number of iterations again.


***


## qTaskSetPriority
```c
void qTaskSetPriority(qTask_t *Task, qPriority_t Value)
```
Set/Change the task priority value.

### Parameters:

* **Task** -  A pointer to the task node.

* **Value** - Priority Value. [0(min) - 255(max)].


***


## qTaskSetCallback
```c
void qTaskSetCallback(qTask_t *Task, qTaskFcn_t Callback)
```
Set/Change the task callback function.

### Parameters:

* **Task** -  A pointer to the task node.

* **Callback** - A pointer to a void callback method with a qEvent_t parameter as input argument.


***


## qTaskSetState
```c
void qTaskSetState(qTask_t *Task, qState_t State)
```
Enable or disable the task.

### Parameters:

* **Task** -  A pointer to the task node.
* **State** -  _qEnabled_ or _qDisabled_.

***


## qTaskSetData
```c
void qTaskSetUserData(qTask_t *Task, void* UserData)
```
Set the task data/argument.

### Parameters:

* **Task** -  A pointer to the task node.

### Return value:
A void pointer to the task user data.

***


## qTaskClearTimeElapsed
```c
void qTaskClearTimeElapsed(qTask_t *Task)
```
Clear the elapsed time of the task (Restart the internal task tick).

### Parameters:

* **Task** -  A pointer to the task node.


***


## qTaskIsEnabled
```c
qBool_t qIsEnabled(qTask_t *Task)
```
Retrieve the enabled/disabled state.

### Parameters:

* **Task** -  A pointer to the task node.

### Return value:
qTrue if the task in on Enabled state, otherwise returns qFalse.

***


## qTaskAttachQueue
```c
qBool_t qTaskAttachQueue(qTask_t *Task, qQueue_t *Queue, const qRBLinkMode_t Mode, uint8_t arg)
```
Attach a Queue to the Task. . 

### Parameters:

* **Task** -  A pointer to the task node.

* **Queue** - A pointer to a Queue  object

* **Mode** -  Attach mode. This implies the event that will trigger the task according to one of the following modes:

> qQUEUE_DEQUEUE: The task will be triggered if there are elements in the Queue. Data will be extracted automatically in every trigger and will be available in the _EventData_ field of _qEvent_t_ structure.
     
> qQUEUE_FULL: the task will be triggered if the Queue is full. A pointer to the queue will be available in the _EventData_ field of _qEvent_t_ structure.

> qQUEUE_COUNT: the task will be triggered if the count of elements in the queue reach the specified value. A pointer to the queue will be available in the _EventData_ field of _qEvent_t_ structure.

> qRB_EMPTY: the task will be triggered if the queue is empty. A pointer to the RingBuffer will be available in the <EventData> field of qEvent_t structure.
 
* **arg** - This argument defines if the queue will be attached (qATTACH) or 
           detached (qDETACH) from the task. If the _qQUEUE_COUNT_ mode is specified, this will be the value used to check the element count of the queue. A zero value will act as an qDETACH action. 

### Return value:
Returns qTrue on success, otherwise returns qFalse.


***

## qTaskSelf
```c
qTask_t* qTaskSelf(void)
```
Get current running task handle.

### Return value:
A pointer to the current running task. NULL when the scheduler it's in a busy state or when IDLE Task is running.


***

## qTaskGetCycles
```c
uint32_t qTaskGetCycles(qTask_t *Task)
```
Retrieve the number of task activations.

### Parameters:

* **Task** -  A pointer to the task node.

### Return value:
A unsigned long value containing the number of task activations. 


# qQueues

## qQueueCreate
```c
void qQueueCreate(qQueue_t *obj, void* DataBlock, const qSize_t ElementSize, const qSize_t ElementCount)
```
Configures the ring buffer.

### Parameters:

* **obj** - a pointer to the Queue object.
 
* **DataBlock** -  data block or array of data.

* **ElementSize** - size of one element in the data block.
 
* **ElementCount** - Max number of elements in the Queue.

 > Note: Element_count should be a power of two, or it will only use the next higher power of two.

***

## qQueueReset
```c
void qQueueReset(qQueue_t *obj)
```
Resets a queue to its original empty state.

### Parameters:

* **obj** - a pointer to the Queue object

***

## qQueueIsEmpty
```c
qBool_t qQueueIsEmpty(qQueue_t *obj)
```
Returns the empty status of the Queue

### Parameters:

* **obj** - a pointer to the Queue object.

### Return value:
qTrue if the queue is empty, qFalse if it is not.

***

## qQueueCount
```c
qSize_t qQueueCount(qQueue_t *obj)
```
Returns the number of items in the Queue

### Parameters:

* **obj** - a pointer to the Queue object.

### Return value:
The number of elements in the queue

***

## qQueueIsFull
```c
qBool_t qQueueIsFull(qQueue_t *obj)
```
Returns the full status of the Queue

### Parameters:

* **obj** - a pointer to the Queue object.

### Return value:
qTrue if the Queue is full, qFalse if it is not.

***

## qQueuePeek
```c
void* qQueuePeek(qQueue_t *obj)
```
Looks at the data from the front of the Queue without removing it. 

### Parameters:

* **obj** - a pointer to the Queue object.

### Return value:
Pointer to the data, or NULL if nothing in the list.


***
## qQueueRemoveFront
```c
qBool_t qQueueRemoveFront(qQueue_t *obj)
```
Remove the data located at the front of the Queue

### Parameters:

* **obj** - a pointer to the Queue object.

### Return value:
qTrue if data was removed from the Queue, otherwise returns qFalse


***


## qQueueReceive
```c
qBool_t qQueueReceive(qQueue_t *obj, void *dest)
```
Receive an item from a queue (and removes it). The item is received by copy so a buffer of adequate size must be provided. The number of bytes copied into the buffer was defined when the queue was created.

### Parameters:

* **obj** - a pointer to the Queue object.
* **dest** - Pointer to the buffer into which the received item will be copied.

### Return value:
qTrue if data was retrieved from Queue, otherwise returns qFalse


***

## qQueueSendToBack
```c
qBool_t qQueueSendToBack(qQueue_t *obj, void *ItemToQueue)
```
Post an item to the back of the queue. The item is queued by copy, not by reference.

### Parameters:

* **obj** - a pointer to the Queue object.

* **ItemToQueue** - A pointer to the item that is to be placed on the queue. The size of the items the queue will hold was defined when the queue was created, so this many bytes will be copied from ItemToQueue into the queue storage area.

### Return value:
qTrue on successful add, qFalse if not added.


***

## qQueueSendToFront
```c
qBool_t qQueueSendToFront(qQueue_t *obj, void *ItemToQueue)
```
Post an item in the front of the queue. The item is queued by copy, not by reference

### Parameters:

* **obj** - a pointer to the Queue object.

* **ItemToQueue** - A pointer to the item that is to be placed on the queue. The size of the items the queue will hold was defined when the queue was created, so this many bytes will be copied from ItemToQueue into the queue storage area.

### Return value:
qTrue on successful add, qFalse if not added.


***

# STimers - Software-based timers

## qSTimerSet
```c
qBool_t qSTimerSet(qSTimer_t *obj, qTime_t Time)
```
Set the expiration time for a STimer . On success, the STimer gets armed immediately .

### Parameters:

* **obj** - A pointer to the STimer object.

* **Time** - The expiration time(Must be specified in seconds).

> Note 1: The scheduler must be running before using STimers.

> Note 2: The expiration time should be at least, two times greater than the scheduler-Tick.


### Return value:
Returns qTrue on success, otherwise, returns qFalse. 


***


## qSTimerExpired
```c
qBool_t qSTimerExpired(qSTimer_t obj)
```
Non-Blocking STimer check.

### Parameters:

* **obj** - A pointer to the STimer object.

### Return value:
Returns qTrue when STimer expires, otherwise, returns qFalse. 

> Note 1: A disarmed STimer also returns qFalse.



***


## qSTimerDisarm
```c
void qSTimerDisarm(qSTimer_t *obj)
```
Disarms the Stimer.

### Parameters:

* **obj** - A pointer to the STimer object.


***

## qSTimerFreeRun
```c
qBool_t qSTimerFreeRun(qSTimer_t *obj, qTime_t Time)
```
Non-Blocking STimer check with automatic arming. 

Behavior:

If STimer is disarmed, it gets armed immediately with the specified time. 

If armed, the time argument is ignored and the API only checks for expiration.

When the time expires, the STimer gets armed immediately taking the specified time.


### Parameters:

* **obj** - A pointer to the STimer object.
  
* **Time** - The expiration time(Must be specified in seconds).
    > Note 1: The scheduler must be running before using STimers.
 
    > Note 2: The expiration time should be at least, two times greater than the scheduler-Tick.
 
    > Note 3: Time parameter is only taken when the STimer is re-armed.
  
### Return value:
Returns qTrue when STimer expires, otherwise, returns qFalse.

    > Note 4: A disarmed STimer also returns qFalse.

    > Note 5: After the STimer expiration,  qSTimerFreeRun re-arms the STimer.



***

## qSTimerElapsed
```c
qClock_t qSTimerElapsed(qSTimer_t *obj)
```
Query the elapsed time.

### Parameters:

* **obj** - A pointer to the STimer object.
   
### Return value:
The Elapsed time specified in epochs.


***

## qSTimerRemaining
```c
qClock_t qSTimerRemaining(qSTimer_t *obj)
```
Query the remaining time.

### Parameters:

* **obj** - A pointer to the STimer object.
   
### Return value:
The remaining time specified in epochs.


***

## qSTimerStatus
```c
qBool_t qSTimerStatus(qSTimer_t *obj)
```
Get the current status of the STimer (Armed or Disarmed).

### Parameters:

* **obj** - A pointer to the STimer object.
   
### Return value:
qTrue when armed, otherwise qFalse when disarmed.


***

## qSTimerChangeTime
```c
void qSTimerChangeTime(qSTimer_t *obj, const qTime_t Time)
```
Change the time value for the STimer.

### Parameters:

* **obj** - A pointer to the STimer object.

* **Time** - The new expiration time(Must be specified in seconds).
   
### Return value:
qTrue when armed, otherwise qFalse when disarmed.


***


## qClock2Time
```c
qTime_t qClock2Time(const qClock_t t)
```
Convert the specified input time in epochs to time in seconds.

### Parameters:

* **t** - time in epochs.
   
### Return value:
Time (t) in seconds.


# Finite State machines (FSM)

## qStateMachine_Init
```c
qBool_t qStateMachine_Init(qSM_t *obj, qSM_State_t InitState, qSM_State_t SuccessState, qSM_State_t FailureState, qSM_State_t UnexpectedState, qSM_State_t BeforeAnyState);
```
Initializes a finite state machine (FSM).

### Parameters:

* **obj** - a pointer to the FSM object.

* **InitState** - The first state to be performed. This argument is a pointer to a callback function, returning qSM_Status_t and with a qFSM_t pointer as input argument.

* **SuccessState** - State performed after a state finish with return status qSM_EXIT_SUCCESS. This argument is a pointer to a callback function  with a qFSM_t pointer as input argument.

* **FailureState** - State performed after a state finish with return status qSM_EXIT_FAILURE. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

* **UnexpectedState** - State performed after a state finish with return status value between -32766 and 32767. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

* **BeforeAnyState** - State performed before any state execution. This argument is a pointer to a callback function with a qFSM_t pointer as input argument.

### Return value:
Returns qTrue on success, otherwise returns qFalse. 


***


## qStateMachine_Run
```c
void qStateMachine_Run(qSM_t *obj, void* Data)
```
Execute the Finite State Machine (FSM).

### Parameters:

* **obj** - a pointer to the FSM object.

* **Data** - Represents the FSM arguments. All arguments must be passed by reference and cast to (void *). Only one argument is allowed, so, for multiple arguments, create a structure that contains all of the arguments and pass a pointer to that structure. 

### Return value:

Returns qFalse if the FSM keeps running, otherwise returns qTrue if the FSM was explicitly terminated.


***


## qStateMachine_Attribute
```c
void qStateMachine_Attribute(qSM_t *obj, qFSM_Attribute_t Flag ,void *val)
```
Change attributes or set actions to the Finite State Machine (FSM).

### Parameters:

* **obj** - a pointer to the FSM object.

* **Flag** -  The attribute/action to be taken. Use one of the listed below:
         
         > qSM_RESTART : Restart the FSM.

         > qSM_CLEAR_STATE_FIRST_ENTRY_FLAG: clear the entry flag for the current state if the NextState field doesn't change.

         > qSM_FAILURE_STATE: Set the Failure State.

         > qSM_SUCCESS_STATE: Set the Success State.

         > qSM_UNEXPECTED_STATE: Set the Unexpected State.

         > qSM_BEFORE_ANY_STATE: Set the state executed before any state.

         > qSM_TERMINATE: Explicit FSM Termination.

 
* **Data** - Specific attribute Data or Value. 


# Co-routines

## qCoroutineBegin and qCoroutineEnd
```c
qCoroutineBegin{
  
}qCoroutineEnd;
```
Defines a Coroutine segment. Only one segment is allowed inside a task.

The qCoroutineBegin statement is used to declare the starting point of a Coroutine. It should be placed at the start of the function in which the Coroutine runs. qCoroutineEnd declare the end of the Coroutine. It must always be used together with a matching qCoroutineBegin statement.


***


## qCoroutineYield
This statement is only allowed inside a Coroutine segment. qCoroutineYield return the CPU control back to the scheduler but saving the execution progress. With the next task activation,  the Coroutine will resume the execution  after the last 'qCoroutineYield' statement.


***


## qCoroutineRestart
This statement cause the running Coroutine to restart its execution at the place of the qCoroutineBegin statement.

***


## qCoroutineDelay
```c
qCoroutineWaitUntil(_qTime_t_)
```
Delay a coroutine for a given number of time (In seconds). The coroutine yields until the delay finish.

***

## qCoroutineWaitUntil
```c
qCoroutineWaitUntil(_CONDITION_)
```
Yields until the logical condition being true.


***

## qCoroutinePositionGet
```c
qCoroutinePositionGet(qCRPosition_t _CRPos_) 
```
Labels the current position and saves it to _CRPos_ so it can be later restored by qCoroutinePositionRestore

***


## qCoroutinePositionRestore
```c
qCoroutinePositionRestore(qCRPosition_t _CRPos_) 
```
Restores the Co-Routine position saved in _CRPos_

***


## qCoroutinePositionReset
```c
qCoroutinePositionReset(qCRPosition_t _CRPos_) 
```
Resets the _CRPos_ variable to the beginning of the Co-Routine

***

# AT Command Parser

## qATParser_Setup
```c
qBool_t qATParser_Setup(qATParser_t *Parser, qPutChar_t OutputFcn, 
                                char *Input, qSize_t SizeInput, char *Output, qSize_t SizeOutput, 
                                const char *Identifier, const char *OK_Response, const char *ERROR_Response, 
                                const char *NOTFOUND_Response, const char *term_EOF)
```
Setup an instance of the AT Command parser.

### Parameters:

* **Parser** - A pointer to the AT Command Parser instance.

* **OutputFcn** - The basic output-char wrapper function. All the parser responses will be printed-out through this function.

* **Input** - A memory location to store the parser input (Mandatory).

* **SizeInput** - The size of the memory allocated in <Input>.

* **Output** - A memory location to store the parser output.

* **SizeOutput** - The size of the memory allocated in <Output>.

* **Identifier** -  The device identifier string. This string will be printed-out after a call to the AT_DEFAULT_ID_COMMAND.

* **OK_Response** - The output message when a command callback returns QAT_OK.

* **ERROR_Response** - The output message when a command callback returns QAT_ERROR or any QAT_ERRORCODE(#).

* **NOTFOUND_Response** -The output message when input doesn't match with any of the available commands.

* **term_EOL** - The End Of Line string printed out after any of the parser messages.

### Return value:
qTrue on success, otherwise return qFalse.


***

## qATParser_CmdSubscribe
```c
qBool_t qATParser_CmdSubscribe(qATParser_t *Parser, qATCommand_t *Command, const char *TextCommand, qATCommandCallback_t Callback, uint16_t CmdOpt)
```

### Parameters:

* **Parser** - A pointer to the ATParser instance.

* **Command** - A pointer to the AT command object.

* **TextCommand** - The string (name) of the command we want to subscribe to. Since this service only handles AT commands, this string has to begin by the "at" characters and should be in lower case..

* **Callback** - The handler of the callback function associated to the command.
    		Prototype: qATResponse_t xCallback(qATParser_t* parser, qATParser_PreCmd_t* param)

* **CmdOpt** - This flag combines with a bitwise ‘OR’ (‘|’) the following information:
 > QATCMDTYPE_PARA  : "AT+cmd=x,y" is allowed. The execution of the callback function also depends on whether the number of argument is valid or not. Information about number of arguments is combined with a bitwise 'OR' : QATCMDTYPE_PARA | 0xXY , where X which defines maximum argument number for incoming command and Y which defines minimum argument number for 
 incoming command

 > QATCMDTYPE_TEST  : "AT+cmd=?" is allowed. 

 > QATCMDTYPE_READ  : "AT+cmd?" is allowed.  

 > QATCMDTYPE_ACT   : "AT+cmd" is allowed.   

### Return value:
 qTrue on success, otherwise return qFalse.

***

## qATParser_ISRHandler
```c
qBool_t qATParser_ISRHandler(qATParser_t *Parser, char c)
```
Feed the parser input with a single character. This call is mandatory from an interrupt context. Put it inside the desired peripheral's ISR. If your ISR get a block of data, use instead qATParser_ISRHandlerBlock

 > Note: This API assumes that the respective ISR catch a single byte at a time.

### Parameters:

* **Parser** -  A pointer to the ATParser instance.

* **c** -  qTrue when the Parser is ready to process the input, otherwise return qFalse.

### Return value:
qTrue when the Parser is ready to process the input, otherwise return qFalse.

***

## qATParser_ISRHandlerBlock
```c
qBool_t qATParser_ISRHandlerBlock(qATParser_t *Parser, char *data, qSize_t n)
```
Feed the parser input with a string. This call is mandatory from an interrupt context. Put it inside the desired peripheral's ISR. If your ISR only get a single char, use instead qATParser_ISRHandler

### Parameters:

* **Parser** -  A pointer to the ATParser instance.

* **data** -  The incoming string.

* **n** -  The length of the string.

### Return value:
qTrue when the Parser is ready to process the input, otherwise return qFalse.


***

## qATParser_Raise
```c
qBool_t qATParser_Raise(qATParser_t *Parser, const char *cmd)
```
Sends a command to the specified Parser.

### Parameters:

* **Parser** -  A pointer to the ATParser instance.

* **cmd** -  The command string, including arguments if required.

### Return value:
qTrue when the Parser accepts the input. If busy, return qFalse.

***

## qSchedulerAdd_ATParserTask
```c
qBool_t qSchedulerAdd_ATParserTask(qTask_t *Task, qATParser_t *Parser, qPriority_t Priority)
```
Add a task to the scheduling scheme running an AT Command Parser. Task will be scheduled as an event-triggered task. The parser address will be stored in the TaskData storage-Pointer..

### Parameters:

* **Task** -  A pointer to the task node.

* **Parser** -  A pointer to the ATParser instance.

* **Priority** -  Task priority Value. [0(min) - 255(max)].

### Return value:
Returns qTrue on success, otherwise returns qFalse.

***

## qATCommandParser_Run
```c
qBool_t qATCommandParser_Run(qATParser_t *Parser)
```
Run the AT Command Parser when the input is ready.

### Parameters:

* **Parser** -  A pointer to the task node.

### Return value:
qTrue on success, otherwise return qFalse.

***

## qATParser_GetArgString
```c
char* qATParser_GetArgString(qATParser_PreCmd_t *param, int8_t n, char* out)
```
This function get the <n> argument parsed as <String> from the incoming AT command. This function should be only invoked from the callback context of the  recognized command.

### Parameters:

* **param** -  A pointer to the pre-parser instance(only available from the AT-Command callback).

* **n** -  The number of the argument.

* **out** -  Array in memory where to store the resulting null-terminated string.

### Return value:
Same as <out>  on success, otherwise returns NULL.

***

## qATParser_GetArgPtr
```c
char* qATParser_GetArgPtr(qATParser_PreCmd_t *param, int8_t n)
```
Get the pointer where the desired argument starts. This function should be only invoked from the callback context of the  recognized command.

### Parameters:

* **param** -  A pointer to the pre-parser instance(only available from the AT-Command callback).

* **n** -  The number of the argument.

### Return value:
A pointer to the desired argument. NULL  pointer if the argument is not present.

***

## qATParser_GetArgInt
```c
int qATParser_GetArgInt(qATParser_PreCmd_t *param, int8_t n)
```
This function get the <n> argument parsed as <Integer> from the incoming AT command. This function should be only invoked from the callback context of the recognized command. Note: see qAtoI

### Parameters:

* **param** -  A pointer to the pre-parser instance(only available from the AT-Command callback).

* **n** -  The number of the argument.

### Return value:
The argument parsed as integer. Same behavior of qAtoI. If argument not found returns 0.

***

## qATParser_GetArgFlt
```c
float qATParser_GetArgFlt(qATParser_PreCmd_t *param, int8_t n)
```
This function get the <n> argument parsed as <Float> from the incoming AT command. This function should be only invoked from the callback context of the  recognized command. Note: see qAtoF

### Parameters:

* **param** -  A pointer to the pre-parser instance(only available from the AT-Command callback).

* **n** -  The number of the argument.

### Return value:
The argument parsed as Float. Same behavior of qAtoF. If argument not found returns 0.

***

## qATParser_GetArgHex
```c
uint32_t qATParser_GetArgHex(qATParser_PreCmd_t *param, int8_t n)
```
This function get the <n> HEX argument parsed <uint32_t> from the incoming AT command. This function should be only invoked from the callback context of the recognized command.
Note: see qXtoU32

### Parameters:

* **param** -  A pointer to the pre-parser instance(only available from the AT-Command callback).

* **n** -  The number of the argument.

### Return value:
The HEX argument parsed as uint32_t. Same behavior of qXtoU32. If argument not found returns 0

***

# Memory management

## qMemoryHeapCreate
```c
qMemoryHeapCreate(NAME, N, ALLOC_SIZE)
```
This macro creates and initializes a memory heap pool.

### Parameters:

* **NAME** - Name of the memory heap pool.
 
* **N** - Number of memory blocks.
 
* **ALLOC_SIZE** - Size of each memory block. Use one of the following options:

qMB_4B, qMB_8B, qMB_16B, qMB_32B, qMB_64B, qMB_128B, qMB_256B, qMB_512B, qMB_1024B, qMB_2048B, qMB_4096B, qMB_8192B 



***

## qMemoryAlloc
```c
void* qMemoryAlloc(qMemoryPool_t *obj, uint16_t size)
```
Allocate the required memory from the specified memory heap. The allocation is rounded to the memory block size.
 
### Parameters:

* **obj** - a pointer to the memory pool object.
 
* **size** - amount of memory to allocate.
 
### Return value:
 A pointer to allocated memory or null if there is not available free memory.


***

## qMemoryFree
```c
void* qMemoryFree(qMemoryPool_t *obj, void* pmem)
```
Free the previously allocated memory by returning it to the specified memory pool.
 
### Parameters:

* **obj** - a pointer to the memory pool object.
 
* **pmem** - pointer to the previously allocated memory.
 
 > Note: The memory must be returned to the pool from where was allocated.


# Utility:  Extras and I/O

## qSwapBytes
```c
void qSwapBytes(void *data, size_t n)
```
Invert the endianess for n bytes of the specified memory location
 
### Parameters:

* **data** - a pointer to block of data.
 
* **n** - the number of bytes to swap
 

***

## qCheckEndianness
```c
qBool_t qCheckEndianness(void)
```
Check the system endianess

### Return value:
 qTrue if Little-Endian, otherwise returns qFalse.

***

## qOutputRaw
```c
void qOutputRaw(qPutChar_t fcn, void* storagep, void *data, size_t n, qBool_t AIP)
```
Wrapper method to write n RAW data through fcn
 
### Parameters:

* **fcn** - The basic output byte function

* **storagep** - The storage pointer passed to fcn
 
* **data** - The data to be written

* **n** - Number of bytes to be written

* **AIP** - Auto-Increment the storage-pointer

***

## qInputRaw
```c
void qInputRaw(qGetChar_t fcn, void* storagep, void *data, size_t n, qBool_t AIP)
```
Wrapper method to get n RAW data through fcn
 
### Parameters:

* **fcn** - The input output byte function

* **storagep** - The storage pointer passed to fcn
 
* **data** - Buffer to read data from

* **n** - Number of bytes to get

* **AIP** - Auto-Increment the storage-pointer

***


## qOutputString
```c
void qOutputString(qPutChar_t fcn, const char *s, qBool_t AIP)
```
Wrapper method to write a string through fcn
 
### Parameters:

* **fcn** - The basic output byte function

* **storagep** - The storage pointer passed to fcn
 
* **s** - The string to be written

* **AIP** - Auto-Increment the storage-pointer

***

## qU32toX
```c
void qU32toX(uint32_t x, char *s, int8_t npos)
```
Converts an unsigned integer value to a null-terminated string using the 16 base and stores the result in the array given by str parameter. str should be an array long enough to contain any possible value.
 
### Parameters:

* **value** - Value to be converted to a string

* **str** - Array in memory where to store the resulting null-terminated string.
 
* **n** - The number of chars used to represent value in 'str'

### Return value:
 A pointer to the resulting null-terminated string, same as parameter str


## qXtoU32
```c
uint32_t qXtoU32(const char *s)
```
Converts the input string s consisting of hexadecimal digits into an unsigned integer value. The input parameter s should consist exclusively of hexadecimal digits, with optional whitespaces. The string will be processed one character at
a time, until the function reaches a character which it doesn’t recognize (including a null character).
 
### Parameters:

* **s** - The hex string to be converted 

### Return value:
 The numeric value uint32_t 
***

## qAtoI
```c
int qAtoI(const char *s)
```
Parses the C-string s interpreting its content as an integral number, which is returned as a value of type int. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many base-10 digits as possible, and interprets them as a numerical value.
The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function. If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed and zero is returned.
 
### Parameters:

* **s** - The string beginning with the representation of a integer number.

### Return value:
 On success, the function returns the converted integral number as an int value. If the converted value would be out of the range of representable values by an int, it causes undefined behavior.
***


## qAtoF
```c
double qAtoF(const char *s)
```
Parses the C string s, interpreting its content as a floating point number and returns its value as a double. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes as many characters as possible that are valid following a syntax resembling that of floating point literals (see below), and interprets them as a numerical value. The rest of the string after the last valid character is ignored and has no effect on the behavior of this function.
 
### Parameters:

* **s** - The string beginning with the representation of a floating-point number. 

### Return value:
 On success, the function returns the converted floating point number as a double value.  If no valid conversion could be performed, the function returns zero (0.0). If the converted value would be out of the range of representable values by a double, it causes undefined behavior
***


## qItoA
```c
char* qItoA(int num, char* str, int base)
```
Converts an integer value to a null-terminated string using the specified base and stores the result in the array given by str parameter. If base is 10 and value is negative, the resulting string is preceded with a minus sign (-). 
With any other base, value is always considered unsigned.

str should be an array long enough to contain any possible value: (sizeof(int)*8+1) for radix=2, i.e. 17 bytes in 16-bits platforms and 33 in 32-bits platforms.

### Parameters:

* **num** - Value to be converted to a string. 

* **str** - Array in memory where to store the resulting null-terminated string. 

* **base** - Numerical base used to represent the value as a string, between 2 and 36, where 10 means decimal base, 16 hexadecimal, 8 octal, and 2 binary. 

### Return value:
 A pointer to the resulting null-terminated string, same as parameter str
***


## qUtoA
```c
char* qItoA(uint32_t num, char* str, int base)
```
Converts an unsigned value to a null-terminated string using the specified base and stores the result in the array given by str parameter.

str should be an array long enough to contain any possible value: (sizeof(int)*8+1) for radix=2, i.e. 17 bytes in 16-bits platforms and 33 in 32-bits platforms.

### Parameters:

* **num** - Value to be converted to a string. 

* **str** - Array in memory where to store the resulting null-terminated string. 

* **base** - Numerical base used to represent the value as a string, between 2 and 36, where 10 means decimal base, 16 hexadecimal, 8 octal, and 2 binary. 

### Return value:
 A pointer to the resulting null-terminated string, same as parameter str
***


## qFtoA
```c
char* qFtoA(float f, char *str, uint8_t precision)
```
Converts a float value to a formatted string.

### Parameters:

* **num** - Value to be converted to a string. 

* **str** - Array in memory where to store the resulting null-terminated string. 

* **precision** - Desired number of significant fractional digits in the string. (The max allowed precision is 10)

### Return value:
 A pointer to the resulting null-terminated string, same as parameter str
***

## qIsNan
```c
qBool_t qIsNan(float f)
```
Determines if the given floating point number arg is a not-a-number (NaN) value.

### Parameters:

* **f** - Floating point value(32bits). 

### Return value:
 qTrue is argument is NaN, otherwise qFalse
***

## qIsInf
```c
qBool_t qIsInf(float f)
```
Determines if the given floating point number arg is positive or negative infinity.

### Parameters:

* **f** - Floating point value(32bits). 

### Return value:
 qTrue is argument has an infinite value, otherwise qFalse
***


## qResponseInitialize
```c
void qResponseInitialize(qResponseHandler_t *obj)
```
Initialize the Response Handler.

### Parameters:

* **obj** - A pointer to the Response Handler object. 
***

## qResponseReceived
```c
qBool_t qResponseReceived(qResponseHandler_t *obj, const char *Pattern, qSize_t n)
```
Non-Blocking Response check.

### Parameters:

* **obj** - A pointer to the Response Handler object. 

* **Pattern** - The data checked in the receiver ISR. 

* **n** - The length of the data pointed by ptr. 

### Return value:
 qTrue if there is a response acknowledge, otherwise returns qFalse
***


## qResponseReceivedWithTimeout
```c
qBool_t qResponseReceivedWithTimeout(qResponseHandler_t *obj, const char *Pattern, qSize_t n, qSTimer_t *timeout, qTime_t t)
```
Non-Blocking Response check with timeout

### Parameters:

* **obj** - A pointer to the Response Handler object. 

* **Pattern** - The data checked in the receiver ISR. 

* **n** - The length of the data pointed by ptr. 

* **timeout** -  A pointer to the qSTimer object. 

* **t** - The timeout value.

### Return value:
qTrue if there is a response acknowledge or qTimeoutReached if timeout t expires, otherwise returns qFalse
***

## qResponseISRHandler
```c
qBool_t qResponseISRHandler(qResponseHandler_t *obj, const char rxchar)
```
ISR receiver handler for the response for "qResponseReceived"

### Parameters:

* **obj** - A pointer to the Response Handler object

* **rxchar** - The byte-data from the receiver  

### Return value:
 qTrue when the Response handler match the request from "qResponseReceived"



## qEdgeCheck_Initialize
```c
qBool_t qEdgeCheck_Initialize(qIOEdgeCheck_t *Instance, qCoreRegSize_t RegisterSize, qClock_t DebounceTime)
```
Initialize a I/O Edge-Check instance 

### Parameters:

* **Instance** - A pointer to the I/O Edge-Check object

* **RegisterSize** - The specific-core register size: QREG_8BIT, QREG_16BIT or QREG_32BIT(Default)

* **DebounceTime** - The specified time to bypass the bounce of the input nodes

### Return value:
 qTrue on success, otherwise returns qFalse

***



## qEdgeCheck_InsertNode
```c
qBool_t qEdgeCheck_InsertNode(qIOEdgeCheck_t *Instance, qIONode_t *Node, void *PortAddress, qBool_t PinNumber)
```
Configure and inserts the input-node inside the specified instance 

### Parameters:

* **Instance** - A pointer to the I/O Edge-Check object

* **Node** - A pointer to the Input-Node object

* **PortAddress** - The address of the core PORTx-register to read the levels of the specified PinNumber

* **PinNumber** - The specified Pin to read from PortAddress 


### Return value:
 qTrue on success, otherwise returns qFalse

***

## qEdgeCheck_Update
```c
qBool_t qEdgeCheck_Update(qIOEdgeCheck_t *Instance)
```
Update the status of all nodes inside the I/O Edge-Check instance (Non-Blocking call).

### Parameters:

* **Instance** - A pointer to the I/O Edge-Check object


### Return value:
 qTrue on success, otherwise returns qFalse

***


## qEdgeCheck_GetNodeStatus
```c
qBool_t qEdgeCheck_GetNodeStatus(qIONode_t *Node)
```
Query the status of the specified input-node.

### Parameters:

* **Node** - A pointer to the Input-Node object


### Return value:
 The status of the input node : qTrue, qFalse, qRising, qFalling or qUnknown

***

## qSetDebugFcn
```c
qSetDebugFcn(fcn)
```
This macro set the output method for debug/trace messages.

### Parameters:

* **fcn** - The basic output byte function. 


## qTraceVar/qDebugVar
```c
qTraceVar(Var, DISP_TYPE_MODE)
qTraceVariable(Var, DISP_TYPE_MODE)
qDebugVar(Var, DISP_TYPE_MODE)
qDebugVariable(Var, DISP_TYPE_MODE)
```
View or Trace a variable (up to 32 bit data) through debug.

### Parameters:

* **Var** - The target variable. 

* **DISP_TYPE_MODE** - Visualization mode. It must be one of the following parameters(Case sensitive): _Bool_, _Float_, _Binary_, _Octal_, _Decimal_, _Hexadecimal_, _UnsignedBinary_, _UnsignedOctal_, _UnsignedDecimal_, _UnsignedHexadecimal_ 

> Note: the Debug/Trace output function must be previously defined with **qSetDebugFcn**

***

## qTraceMem
```c
qTraceMem(Pointer, BlockSize)
qTraceMemory(Pointer, BlockSize)
```
Trace memory from the specified address (HEX output).

### Parameters:

* **Pointer** - The target memory address. 

* **Size** - Number of bytes. 


> Note: the Debug/Trace function must be previously defined with **qSetDebugFcn**

# Utility:  Byte-Sized Buffers

## qBSBuffer_Init
```c
void qBSBuffer_Init(qBSBuffer_t *obj, volatile uint8_t *buffer, size_t length)
```
Initialize the BSBuffer(Byte-sized Buffer)
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

* **buffer** - Block of memory or array of data
 
* **length** - The size of the buffer(Must be a power of two)


***

## qBSBuffer_Put
```c
qBool_t qBSBuffer_Put(qBSBuffer_t *obj, uint8_t data)
```
Adds an element of data to the BSBuffer(Byte-sized Buffer)
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

* **data** - The data to be added

### Return value:
qTrue on success, otherwise returns qFalse


***

## qBSBuffer_Get
```c
qBool_t qBSBuffer_Get(qBSBuffer_t *obj, uint8_t *dest)
```
Gets one data-byte from the front of the BSBuffer(Byte-sized Buffer), and removes it
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

* **dest** - The location where the data will be written

### Return value:
qTrue on success, otherwise returns qFalse


***

## qBSBuffer_Read
```c
qBool_t qBSBuffer_Read(qBSBuffer_t *obj, void *dest, qSize_t n)
```
Gets n data from the BSBuffer(Byte-sized Buffer) and removes them
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

* **dest** - The location where the data will be written

### Return value:
qTrue on success, otherwise returns qFalse


***

## qBSBuffer_Peek
```c
uint8_t qBSBuffer_Peek(qBSBuffer_t const* obj)
```
Looks for one byte from the head of the BSBuffer(Byte-sized Buffer) without removing it
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

### Return value:
Byte of data, or zero if nothing in the list


***

## qBSBuffer_Empty
```c
qBool_t qBSBuffer_Empty(qBSBuffer_t const* obj)
```
Query the the empty status of the BSBuffer(Byte-sized Buffer)
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

### Return value:
qTrue if the BSBuffer(Byte-sized Buffer) is empty, qFalse if it is not.


***

## qBSBuffer_IsFull
```c
qBool_t qBSBuffer_IsFull(qBSBuffer_t const* obj)
```
Query the the full status of the BSBuffer(Byte-sized Buffer)
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

### Return value:
qTrue if the BSBuffer(Byte-sized Buffer) is full, qFalse if it is not.


***

## qBSBuffer_Count
```c
size_t qBSBuffer_Count(qBSBuffer_t const* obj)
```
Query the number of elements in the BSBuffer(Byte-sized Buffer)
 
### Parameters:

* **obj** - A pointer to the qBSBuffer(Byte-sized Buffer) object

### Return value:
Number of elements in the BSBuffer(Byte-sized Buffer).


***