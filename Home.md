### A Non-Preemptive Task Scheduler for low-range MCUs

## What is QuarkTS? 
Is a simple [non-Preemtive](https://en.wikipedia.org/wiki/Cooperative_multitasking) Real-Time static scheduler for cooperative task applications. The scheduler algorithm is essentially a cyclic-executive loop that dispatches control of the CPU to tasks that have been scheduled for execution. In short, the task scheduler will either use a linked execution chain approach, and a queue to provide true FIFO priority-scheduling. QuarkTS is suitable for small-footprint embedded system because it consumes little memory of the system.

The most significant feature of the QuarkTS tasks is that they are NOT preemptable. Once a task starts its execution, it 'owns' the CPU in Base Level (non-Interrupt) until it returns. In other words, except when the CPU is servicing an event in interrupt-level, the CPU will be executing the task until returns, then, the control back to the task-scheduler. This has however, significant benefits: you don't need to worry about concurrency inside the callback method, since only one callback method runs at a time and could not be interrupted. All resources are yours for that period of time, no one can switch the value of variables (except interrupt functions of course...). It is a stable and predictable environment and it helps a lot with writing stable code.

**Note 1:** _QuarkTS has no direct hardware dependencies, so it is portable to many platforms._

**Note 2:** _QuarkTS is a static scheduler , consequently, it don't use the dynamic memory allocation and the assignment of tasks must be done before program execution begins. Information regarding task execution times and processing resources is assumed to be known at compile time._ 

### Timing approach
QuarkTS uses a Time-Triggered Co-operative (TTC) approach (also called [TTA](https://en.wikipedia.org/wiki/Time-triggered_architecture)), in which the tasks are triggered by comparing the corresponding task-time with a monotonic real-time clock. To meet the real-time requirements, the clock must be fed with a constant tick generated with a periodic background timer. 
Following the previous specification, is required to configure a hardware timer, such it generates an interrupt at the desired frequency (at least *F ≥ 100Hz*).  After the Interrupt Service Routine (ISR) has been implemented using the platform dependent code, the [qSchedulerSysTick](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersystick) API must be called inside.
It is recommended that the reserved ISR should only be used by QuarkTS. Additional code instructions could add latency in timed tasks. 

# Tasks
A task in QuarkTS, is a node concept that links together:
* Program code performing specific task activities (callback function)
* Execution interval (Time)
* Number of execution iterations
* Event-based data

Tasks perform certain functions, which could require periodic or one-time execution, update of specific variables, or waiting for specific events. Tasks also could be controlling specific hardware, or triggered by hardware interrupts.

For execution purposes, the tasks are linked into execution chains, which are processed by the scheduler in priority order.

Each task performs its function via a callback function. All Tasks are responsible for supporting cooperative multitasking by being “good neighbors”, i.e., running their callback methods quickly in a non-blocking way, and releasing control back to scheduler as soon as possible (returning).

Every task node, must be defined using the **qTask_t** data-type

```c
qTask_t UserTask;
void UserTask_Callback(qEvent_t eventdata){
    /*
    TODO : Task code
    */
}
```
The task callback is defined as a function that returns void and takes a **qEvent_t** data structure as its only parameter (This input argument can be used get event information).

**Note:** _All the QuarkTS tasks must ensure their completion to return the CPU control back to the scheduler, otherwise, the scheduler will hold the execution-state for that task, preventing the activation of other tasks._

### Event data
In a multitasking environment, when the level of interaction is high, it is necessary to know the information of the event that triggered the task execution. QuarkTS provides a simple approach for this, a data structure as input argument in the callback with all the regarding information of the task execution. 

The data structure is defined as:

```c
   typedef struct{
        qTrigger_t Trigger;
        void *TaskData;
        void *EventData;
        qBool_t FirstCall;
    }qEvent_t;
```

Every field of the structure are described as follows
* **Trigger**: The flag that indicates the event source that triggers the task execution. This flag can only have eight(8) possible values:
   1. *byTimeElapsed* : When the time specified for the task elapsed.
   2. *byPriority*: When the execution chain does, according to the priority value
   3. *byQueueExtraction*: When the scheduler performs extraction of task-associated data at the beginning of the priority-queue.
   4. *byAsyncEvent*: When the execution chain does, according to a requirement of asynchronous event prompted by *qTaskSendEvent*
   5. *byRBufferPop*: When there is elements available in the linked ring-buffer, the scheduler makes a data extraction (auto-pop) from the head. A pointer to the extracted (popped) data will be available in the _EventData_field.
   6. *byRBufferFull*: When the linked ring-buffer is full. A pointer to the RingBuffer will be available in the _EventData_ field.
   7. *byRBufferCount*: When the element-count of the linked ring-buffer reaches the specified value. A pointer to the RingBuffer will  be available in the _EventData_ field.
   8. *byRBufferEmpty*: When the linked ring-buffer is empty.  A pointer to the RingBuffer will be available in the _EventData_ field.
* **UserData**: Task arguments defined at the time of its creation. This is the storage pointer.
* **EventData**: Associated data of the event. Specific data will reside here according to the event source. This field will only have a NULL value when the trigger is _byTimeElapsed_ or _byPriority_.  
* **FirstCall** :This flag indicates that a task is running for the first time. This flag can be used for data initialization purposes.

### Local Task storage pointer (UserData)
Tasks can store a pointer to specific variable, structure or array, which represents specific user data for a
particular task. This may be needed if you plan to use same callback method for multiple tasks.
Consider a scenario where you have to build a digital controller for many physical variables, for example a PID controller. The PID algorithm will be the same for all variables. The only difference wil be the variable input, the controlled output action and the PID gains. 
In this case each of the tasks, will utilize the same callback methods. The only difference will be the I/O parameters (specific for each PID controller).

Let's define a PID data structure with the I/O variables and gains.

```c
   typedef struct{
        float yt; /*Measured variable (Controller Input)*/
        float ut; /*Controlled variable (Controller Output)*/
        float ie; /*Acumulated error*/
        float pe; /*Previuous error*/
        float dt; /*Controller Time Step*/
        float sp; /*Set-Point*/
        float Kc, Ki, Kd; /*PID Gains*/ 
    }PID_Params_t;
    
    PID_Params_t TemperatureControl = {
       0,0,0,0, /*Initial IO state of yt and ut*/
       60.0, /*time step*/
       28.5, /*Set-Point*/
       0.89, 0.122, 0.001 /*Kc, Ki, Kd*/
    };

    PID_Params_t HumidityControl= {
       0,0,0,0, /*Initial IO state of yt and ut*/
       30.0, /*time step*/
       60.0, /*Set-Point*/
       2.5, 0.2354, 0.0015 /*Kc, Ki, Kd*/
    };

    PID_Params_t LigthControl= {
       0,0,0,0, /*Initial IO state of yt and ut*/
       5.0, /*time step*/
       45.0, /*Set-Point*/
       5.36, 0.0891, 0.0 /*Kc, Ki, Kd*/
    };

```

A task will be designed to  collect the sensor data and apply the respective control output.
```c
qSchedulerAddxTask(&IO_TASK, IO_TASK_Callback, MEDIUM_Priority, 0.1, PERIODIC, qEnabled, "iotask");
```

```c
void IO_TASK_Callback(qEvent_t e){
    TemperatureControl.yt  = SampleTemperatureSensor();
    HumidityControl.yt  = SampleHumiditySensor();
    LigthControl.yt  = SampleLightSensor();
    WriteTemperatureActuatorValue( TemperatureControl.ut );
    WriteHumidityActuatorValue( HumidityControl.ut );
    WriteLightActuatorValue( LigthControl.ut ); 
}
```

Then, three diferent tasks are running to apply the respective PID controller. Note that these tasks refer to the same callback methods and we assign pointers to the respective variables.

```c
qSchedulerAddxTask(&TEMPERATURE_CONTROL_TASK, PIDControl_Callback, HIGH_Priority, 60.0, PERIODIC, qEnabled, &TemperatureControl);
qSchedulerAddxTask(&HUMIDITY_CONTROL_TASK, PIDControl_Callback, HIGH_Priority, 30.0, PERIODIC, qEnabled, &HumidityControl);
qSchedulerAddxTask(&LIGHT_CONTROL_TASK, PIDControl_Callback, HIGH_Priority, 5.0, PERIODIC, qEnabled, &LigthControl);
```

```c
void PIDControl_Callback(qEvent_t e){
    /* Obtain reference to specific controller structure inside the common callback method */
    PID_Params_t *Controller = (PID_Params_t *)e->UserData; 
    float Error, derivative;
    /*Compute the error*/
    Error = Controller->sp - Controller->yt;
    /*Compute the acumulated error usign backward integral aproximation*/
    Controller->ie += Error*Controller->dt;
    /*update and compute the derivative term*/
    derivative = (Error - Controller->pe)/Controller->dt;
    /*update the previous error*/
    Controller->pe = Error;
    /*compute the pid control law*/
    Controller->ut = Controller->Kc*Error  +  Controller->Ki*Controller->ie + Controller->Kd*derivative;
}
```


# Activation Events
## Time elapsed
Running tasks at pre-determined rates is desirable in many situations, like sensory data acquisition, low-level servoing,
control loops, action planning and system monitoring.  With QuarkTS, you can schedule tasks at an interval your design demands (at least, if the time specification is lower than the scheduler tick). When an application consists of several periodic tasks with individual timing constraints, a few points must be taken:
* When the time interval of a task has elapsed, the scheduler triggers an event that generates its execution (*byTimeElapsed*) (see Figure 1). 
* If a task has a finite number iterations, the scheduler will disable the task when the number of iterations 
reaches the programed value.
* Tasks always have an inherent time-lag that can be noticed even more,  when the programmed time-interval is too low. In a real-time context, it is important to reduce this time-lag or jitter, to an acceptable level for the application. QuarkTS can generally meet a time deadline if you use lightweight code in the callbacks and there is a reduced pool of pending tasks, so it can be considered a soft real-time scheduler, however  it cannot meet a deadline deterministically like a hard real-time OS.
![Single timed task](https://sites.google.com/site/grupoicaro/timed_task.png?attredirects=0&d=1)
Figure 1 – Single timed task scheduling
* The most significant delay times are produced inside the callbacks. As mentioned before, use short efficient callback methods written for cooperative scheduling.
* If two tasks have the same time-interval, the scheduler executes fist the task with the highest priority value (see Figure 2).

![Figure 2 – QuarkTS Non-Preemptive Priority Scheduling Example with three (3) tasks attached](https://sites.google.com/site/grupoicaro/quarkts_behavior.jpg?attredirects=0&d=1)
Figure 2 – QuarkTS Non-Preemptive Priority Scheduling Example with three (3) tasks attached

The following example, illustrates the lifetime of a task scheduled to run 4 iterations, every 2 seconds.

```c
    // ...
    qSchedulerAddxTask(ExampleTask, ExampleTask_Callback, MEDIUM_Priority, 2.0, 4, qEnabled, NULL);
    // ...
```
![Timed task example](https://sites.google.com/site/grupoicaro/timed_task_example_3PZ22Z.gif?attredirects=0&d=1)
Figure 3 – Timed task life time illustration

## Asynchronous 
Applications existing in heavy environments, like handling multiple peripherals and I/Os, must implement some event model. Events are characterized by changes in the environment at an undetermined time. In embedded systems, "interrupts" is the best method to catch this kind of events. However, sometimes the event-handling requires heavy processing that can overload the ISR and consequently, the system can lose future events. For this kind of applications, we can assign tasks to handle events that need high processing, taking the notification from the interrupt-level and making the actions in the base-level. 
QuarkTS, can trigger asynchronous events generated by the following mechanisms:
- Simple send
- Dequeue (Queue extraction)
- Linked Ring-Buffers

### Simple send
This event can be triggered calling the [qTaskSendEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksendevent).
This method marks the task as ready for execution, therefore, the planner launch the task immediately according to the execution chain.
**Note:** _Sending simple events using [qTaskSendEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksendevent) is interrupt-safe, however, this only catch one event per task because_
_[qTaskSendEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtasksendevent) overwrites the trigger and the event asociated data._
_So, if your applications notifies multiple events to the same task in the interrupt level, try usign the priority-queue with [qTaskQueueEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskqueueevent)._

### Dequeue (Queue extraction)
QuarkTs integrates an FIFO priority queue to handle multiple events in a cooperative multitasking environment.
This kind of queue, is somewhat similar to a standard queue, with an important distinction: each task is added to the queue with the corresponding priority level, and will be later removed from the queue with the highest priority task first. That is, the tasks are (conceptually) stored in the queue in priority order instead of in insertion order.  If two tasks have the same priority, they are served in the FIFO form according to their order in the queue.

![FIFO Priority Queue behaivor](https://sites.google.com/site/grupoicaro/quarkts_prioqueue.jpg?attredirects=0&d=1)

QuarkTS always checks  the queue state. If the queue has elements (a data associated with a task), the scheduler algorithm will extract the data and the corresponding task will be launched with the Trigger flag set in *byQueueExtraction*. 

The following image, shows a cooperative environment of 5 tasks. Initially, the scheduler activates TASK-E, then, this task enqueues data to Task_A and Task_B respectively using the [qTaskQueueEvent](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qtaskqueueevent) function.
In the next scheduler cycle, the scheduler realizes that the  priority-queue is not empty, generating an activation over the task located at the begining of the queue. In this case, TASK-A will be launched and its respective data will be extracted from the queue.
However, TASK-A also enqueues data to Task_C and Task_D.
As mentioned previously, this is a priority-queue, so the scheduler makes a new reordering. In this context, the next queue extraction will be for Task_D, Task_C, and Task_B sequentially. 

Any queue extraction involves an activation to the asociated task and the extracted data will be passed as argument to the callback function inside the qEvent_t structure.

![](https://sites.google.com/site/grupoicaro/qtaskqueueevent.jpg?attredirects=0&d=1)

**Note:** _If your application notifies interrupt-based events using the priority-queue, you must setup the scheduler using [qSchedulerSetInterruptsED](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetinterruptsed)_

### Linked Ring-buffers
A ring buffer is a software-based circular FIFO queue that uses a single fixed-size buffer as if it were connected end-to-end. This structure lends itself easily to buffering data streams. 
![](https://sites.google.com/site/grupoicaro/ringbuff.jpg?attredirects=0&d=1)

In general, this kind of queue is used to serialize data between tasks, allowing some elasticity in time. In many cases, the queue is used as a data buffer in interrupt service routines. This buffer will collect the data so at some later time, another task can fetch the data for further processing. This use case is the single "task to task" buffering case.
There is also another applications for ring buffers as serialize many data streams into one receiving streams (Multiple tasks to a single task) or vice versa (single task to multiple tasks)

In QuarkTS, ring buffers come with additional features if they are linked to tasks; in this mode, the Scheduler passes specific Ring-buffer events to it. This events are usually responses to the ring-buffer, for example:

- Auto-Pop (Data extraction if available)
- Buffer full
- Element count
- Buffer empty 

Take a look to the example below:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

#include "QuarkTS.h"
#define TIMER_TICK   0.001   /* 1ms */ 

/*  This example shows the usage of the QuarkTS RBuffers. The application is the classic
 *  producer/consumer example. The producer task puts data into the buffer. When the buffer
 *  reaches the trigger level, the consumer task is triggered to start fetching data from the buffer. 
 */
 
 
/*-------------------------------------------------------------------------------*/
void interrupt Timer0_ISR(void) {
    qSchedulerSysTick();   
}
/*-------------------------------------------------------------------------------*/
qTask_t TSK_PRODUCER, TSK_CONSUMER; /*task handlers*/
qRBuffer_t handler_RBuffer; /*Ring-Buffer Handler*/

/*-------------------------------------------------------------------------------*/
/*  The producer task puts data into the buffer if there is enought free space in it, otherwise
 *  the task block itself and wait until the ring-buffer is empty to resume.
 */
void TSK_Producer_Callback(qEvent_t e) {
    static uint16_t unData = 0;
    unData++;	
    /*Buffer is empty, enable the producer if it was disabled*/
    if(e->Trigger == byRBufferEmpty){
        qTaskResume(qTaskSelf());
    }

    if (!qRBufferPush(&handler_RBuffer, &unData)){ /*insert data into the buffer*/
        /*if the data insertion fails, the buffer is full and the task disables itself*/
	qTaskSuspend(qTaskSelf()); 
    }
}
/*-------------------------------------------------------------------------------*/
/* The consumer task gets one element from the buffer. 
 */
void TSK_Consumer_Callback(qEvent_t e) {
    uint16_t unData;
    qRBuffer_t *rbuffer;
    if(e->Trigger == byRBufferCount){
	rbuffer = (qRBuffer_t *)e->EventData;
	qRBufferPopFront(rbuffer, &unData);
	return;
    }
}
/*-------------------------------------------------------------------------------*/
void IdleTask_Callback(qEvent_t e){
    /*nothing to do...*/
}	
/*-------------------------------------------------------------------------------*/
int main(void) {    
    uint8_t BufferMem[16*sizeof(uint16_t)] = {0};  
    HardwareSetup();  //hardware specific code
    Configure_Periodic_Timer0_Interrupt_1ms(); // hardware specific code to fire interrupts at 1ms - timer tick
    
    qRBufferInit(&handler_RBuffer, BufferMem /*Memory block used*/, sizeof(uint16_t) /*element size*/, 16 /* element count*/);  
    qSchedulerSetup(TIMER_TICK, IdleTask_Callback, 10);     
   
    /*  Append the producer task with 100mS rate. */
    qSchedulerAddxTask(&TSK_PRODUCER, TSK_Producer_Callback, 50, 0.1, PERIODIC, qEnabled, "consumer");
    /* Append the consumer as an event task. The consumer will wait ultil an event trigger their execution*/
    qSchedulerAddeTask(&TSK_CONSUMER, TSK_Consumer_Callback, 50, "producer");
    /* the ring-buffer will be linked with the consumer task in RB_COUNT mode. This mode
    * sends an event to the consumer task when the buffer fills to a level of 4 elements*/
    qTaskLinkRBuffer(&TSK_CONSUMER, &handler_RBuffer, RB_COUNT, 4);
    /* the ring-buffer will be linked with the producer task in RB_EMPTY mode. This mode
    * sends an event to the producer  task when the rbuffer is empty*/
    qTaskLinkRBuffer(&TSK_PRODUCER, &handler_RBuffer, RB_EMPTY, qLINK);
    qSchedulerRun();
	
    return 0;
}
```

 

## Core extensions

### Quark Finite State Machines (qSM)
The state machine is one of the fundamental programming patterns. Designers use this aproach frequently for solving complex engineering problems.
State machines break down the design into a series of finite steps called "states". Each state performs some narrowly defined actions. Events, on the other hand, are the stimuli wich cause the state to move, or produce a transition between states.

The best FSM running strategy is delegating it to a task. 
For this, the [qSchedulerAddSMTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleraddsmtask) API should be used. Here, the task doesnt have a specific callback, instead, the task will evaluate the active state of FSM, and later, all the other possible states in response to events that mark their own transition.

Consider this example where "FSM_example_Task" is just a periodic task running at 100mS and handling "mySequence" state machine. According to the [qSchedulerAddSMTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleraddsmtask) prototype, "A_State" will be performed as the entry state.  

```c
qSchedulerAddSMTask(&FSM_example_Task, HIGH_Priority, 0.1, &mySequence, A_State, NULL, mySequence_OK , mySequence_Error , NULL, qEnabled, NULL);
```
In QuarkTS, states must be defined as functions taking a pointer to the FSM, and returning the fininsh status of the state.

```c
qSM_Status_t Example_State(qSM_t* fsm){
    /*
    TODO: State code
    */
    return qSM_EXIT_SUCCESS;
}
```

The finish status of the State can be _qSM_EXIT_SUCCESS_(-32768), _qSM_EXIT_FAILURE_(-32767) or any other integer value between -32766 and 32767). The finish status can be handled with additional states stablished in the [qSchedulerAddSMTask](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleraddsmtask) arguments. As you can see in the example,  the  mySequence_OK and  mySequence_Error state where defined for this purpose . (Please read the API documentation).

```c
qSM_Status_t A_State(qSM_t* fsm){
    if(fsm->PreviousState == NULL){
        puts("Running by first time.");
    }
    if(fsm->PreviousState == C_State){
        puts("Sequence started again.");
    }
    puts("1");
    fsm->NextState = B_State;
    return qSM_EXIT_SUCCESS;
}

qSM_Status_t B_State(qSM_t* fsm){
    puts("2");
    fsm->NextState = C_State;
    return qSM_EXIT_SUCCESS;
}

qSM_Status_t C_State(qSM_t* fsm){
    static int count = 0;
    puts("3");
    fsm->NextState = A_State;
    if(++count>=3){
        x = 0;
        return qSM_EXIT_FAILURE;
    }
    return qSM_EXIT_SUCCESS;
}
```

A state can jump to another by changing the **NextState** field of the FSM pointer. Also, aditional information can be retreived, as the **Data**, the **PreviousState** and its corresponding **PreviousReturnStatus**.  

#### Obtain task-EventData from a state machine

```c
qSM_Status_t Example_State(qSM_t* fsm){
    qEvent_t e = fsm->Data;
    if(e->FirstCall){
        /*
        TODO: Task initialization
        */
    }
    switch(e->Trigger){
        case byTimeElapsed:
        /*
        TODO: Code for this case
        */
        break;
        case byQueueExtraction:
        /*
        TODO: Code for this case
        */
        break;
        case byAsyncEvent:
        /*
        TODO: Code for this case
        */
        break;
        default: break;
    }
    /*
    TODO: State code
    */
    return qSM_EXIT_SUCCESS;
}
```

### Co-routines 
A task coded as a Co-routine, is just a task that allows multiple entry points for suspending and resuming execution at certain locations, this feature can bring benefits by improving the task cooperative scheme, for example, when creating producer-consumer patterns.
You only need to surround the coroutine body with [qCoroutineBegin](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinebegin-and-qcoroutineend) and [qCoroutineEnd](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutinebegin-and-qcoroutineend), then,  you can do [qCoroutineYield](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutineyield) inside the coroutine segment, consequently, the next call control will resume just after the [qCoroutineYield](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutineyield) statement.

```c

void CoroutineTask_Callback(qEvent_t e){
    qCoroutineBegin{                  
        /*
        TODO: Coroutine code
        */
    }qCoroutineEnd;
}


```

**Limitations and Restrictions:**
 - The stack of a co-routine is not maintained when a co-routine yields. This means variables allocated on the stack will  loose their values. To overcome this, a variable that must maintain its value across a blocking call must be declared as **static**.
- Another consequence of sharing a stack, is that calls to API functions that could cause the co-routine to block, can only be made from the co-routine function itself - not from within a function called by the co-routine.
- Never put [qCoroutineYield](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qcoroutineyield) within an explicit **'switch'**.

Consider the next example, here **TaskX** and **TaskY** have been scheduled and both have a Coroutine behavior.  
Since both task have the same priority, **TaskX** will be activated first because it was the last task added to the planner.
**TaskX** prints "a" and then yields saving their state, next the scheduler activates **TaskY**, printing "1" and also, yields saving their state. Next, **TaskX** will be activated again but here, **TaskX** will resume their execution after the last yield, so **TaskX** will print "b". The same behavior occurs, when **TaskY** being activated next and it will print "2". According to the task scheduling, this will be repeated indefinitely.

```c
#include <stdio.h>
#include <stdlib.h>
#include "QuarkTS.h"

qTask_t TaskX, TaskY;

void TaskX_Callback(qEvent_t e){
    qCoroutineBegin{
        printf("a");
        qCoroutineYield;
        printf("b");
        qCoroutineYield;
        printf("c");
        qCoroutineYield;
    }qCoroutineEnd;
}

void TaskY_Callback(qEvent_t e){
    qCoroutineBegin{
        printf("1");
        qCoroutineYield;
        printf("2");
        qCoroutineYield;
        printf("3");   
        qCoroutineYield;     
    }qCoroutineEnd;    
}

void interrupt OnTimerInterrupt(){ //hardware specific code
    qSchedulerSysTick(); // 
}

void main(void){
    HardwareSetup();  //hardware specific code
    Configure_Periodic_Timer_Interrupt_10ms(); // hardware specific code
    qSchedulerSetup(0.01, NULL, 10); 
    qSchedulerAddxTask(TaskY, TaskY_Callback, HIGH_Priority, TIME_INMEDIATE, PERIODIC, qEnabled, NULL);
    qSchedulerAddxTask(TaskX, TaskX_Callback, HIGH_Priority, TIME_INMEDIATE, PERIODIC, qEnabled, NULL);    
    qSchedulerRun();
    for(;;){}
}

```

**Program Output**: a1b2c3a1b2c3a1b2c3a1b2c3.....


### STimers
There are several situations were the application don't need such hard real-time precision for timing actions and we just need that a section of code will execute when "at least" some amount of time has elapsed.
For this purposes, STIMERS (Software-Timers) is the right extension to use

Features:
- STimers uses the same QuarkTS clock source, so the time resolution depends of the base-time established in the scheduler when using [qSchedulerSetup](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetup)
- Provides a non-blocking equivalent to delay function.
- Each STimer encapsulate its own expiration (timeout) time.
- Provides elapsed time and remaining time APIs.