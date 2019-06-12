Read [this](https://github.com/kmilo17pet/QuarkTS/wiki/Getting-started-with-QuarkTS) to getting started with QuarkTS



### A simple scheduling example
- Initially only tasks 1 and 2 are enabled.
- Task1 runs every 2 seconds 10 times and then stops.
- Task2 runs every 3 seconds indefinitely.
- Task1 enables Task3 at its first run.
- Task3 run every 5 seconds.
- Task1 disables Task3 on its last iteration and changed Task2 to run every 1/2 seconds.
- At the end Task2 is the only task running every 1/2 seconds.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

#include "QuarkTS.h"
#define TIMER_TICK   0.001   /* 1ms */ 

qTask_t task1, task2, task3; /*task nodes*/
/*-------------------------------------------------------------------------------*/
void interrupt Timer0_ISR(void) {
    qSchedulerSysTick();   
}
/*-------------------------------------------------------------------------------*/
void Task1_Callback(qEvent_t e){
    puts("Im Task1");

    if(e->FirstIteration){
        qTaskResume(&Task3);    
    }
    
    if(e->LastIteration){
        qTaskSuspend(&Task3);
        qTaskSetTime(&Task2, 0.5);
    }
}
/*-------------------------------------------------------------------------------*/
void Task2_Callback(qEvent_t e){
    puts("Im Task2");
}
/*-------------------------------------------------------------------------------*/
void Task3_Callback(qEvent_t e){
    puts("Im Task3");
}
/*-------------------------------------------------------------------------------*/
int main(void) {    
    HardwareSetup();  //hardware specific code
    Configure_Periodic_Timer0_Interrupt_1ms(); // hardware specific code to fire interrupts at 1ms - timer tick
    
    qSchedulerSetup(NULL, TIMER_TICK, NULL, 10);     
   
    qSchedulerAdd_Task(&Task1, Task1_Callback, 50, 2.0, 10, qEnabled, NULL);
    qSchedulerAdd_Task(&Task2, Task2_Callback, 50, 3.0, qPeriodic, qEnabled, NULL);
    qSchedulerAdd_Task(&Task2, Task3_Callback, 50, 5.0, qPeriodic, qDisabled, NULL);
    qSchedulerRun();
	
    return 0;
}

```

### Atacched Queues
This example shows the usage of the QuarkTS qQueues. The application is the classic producer/consumer example. The producer task puts data into the queue. When the queue reaches a specific item count, the consumer task is triggered to start fetching data from the queue. 

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

#include "QuarkTS.h"
#define TIMER_TICK   0.001   /* 1ms */ 
 
/*-------------------------------------------------------------------------------*/
void interrupt Timer0_ISR(void) {
    qSchedulerSysTick();   
}
/*-------------------------------------------------------------------------------*/
qTask_t TSK_PRODUCER, TSK_CONSUMER; /*task nodes*/
qQueue_t UserQueue; /*Queue Handler*/

/*-------------------------------------------------------------------------------*/
/*  The producer task puts data into the buffer if there is enough free space in it, otherwise
 *  the task block itself and wait until the ring-buffer is empty to resume.
 */
void TSK_Producer_Callback(qEvent_t e) {
    static uint16_t unData = 0;
    unData++;	
    /*Queue is empty, enable the producer if it was disabled*/
    if(e->Trigger == byQueueEmpty){
        qTaskResume(qTaskSelf());
    }

    if (!qQueueSendToBack(&UserQueue, &unData)){ /*insert data into the queue*/
        /*if the data insertion fails, the queue is full and the task disables itself*/
	qTaskSuspend(qTaskSelf()); 
    }
}
/*-------------------------------------------------------------------------------*/
/* The consumer task gets one element from the queue. 
 */
void TSK_Consumer_Callback(qEvent_t e) {
    uint16_t unData;
    qQueue_t *ptrQueue; /*a pointer to the queue that triggers the event*/
    if(e->Trigger == byRBufferCount){
	ptrQueue= (qQueue_t *)e->EventData;
	qQueueReceive(ptrQueue, &unData);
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
    qSchedulerSetup(NULL, TIMER_TICK, IdleTask_Callback, 10);     
   
    /*  Append the producer task with 100mS rate. */
    qSchedulerAdd_Task(&TSK_PRODUCER, TSK_Producer_Callback, 50, 0.1, qPeriodic, qEnabled, "producer");
    /* Append the consumer as an event task. The consumer will wait until an event trigger their execution*/
    qSchedulerAdd_EventTask(&TSK_CONSUMER, TSK_Consumer_Callback, 50, "consumer");
    /* the ring-buffer will be linked with the consumer task in RB_COUNT mode. This mode
    * sends an event to the consumer task when the buffer fills to a level of 4 elements*/
    qTaskLinkRBuffer(&TSK_CONSUMER, &handler_RBuffer, RB_COUNT, 4);
    /* the ring-buffer will be linked with the producer task in RB_EMPTY mode. This mode
    * sends an event to the producer  task when the rbuffer is empty*/
    qTaskAttachQueue(&TSK_PRODUCER, &UserQueue, QUEUE_EMPTY, qATTACH);
    qSchedulerRun();
	
    return 0;
}
```
 

### Obtain task-EventData from a state machine
When a task is running a dedicated state-machine, the specific task event-info can be obtained througth the **Data** field of the FSM pointer passed as input argument inside every state. Check the example below.

```c
qSM_Status_t Example_State(qSMData_t m){
    qEvent_t e = m->Data; /*Get the event info of the task that handle this state-machine*/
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

### A simple example demonstrating a state machine implementation and STimers usage
In this example system, one press of the button turns on the LED, a second push of the button will make the LED blink, and if the button is pressed again the LED will turn off. Also, our system must turn off the LED after a period of inactivity. If the button hasn't been pressed in the last 10 seconds, the LED will turn off. 

```mermaid
graph LR
A((LED Off))-- Button Press --> B((LED On))
B -- TimeOut--> A
B -- Button Press --> C((LED Blink))
C -- Button Press --> A
C -- Timeout --> A
```
Let's define our global variables...
```c
qTask_t LED_Task; /*The task node*/
qFSM_t LED_FSM; /*The state-machine handler*/
```
Then, we define our states as the flow-diagram showed above.

```c
qSM_Status_t State_LED_Off(qSMData_t m){
    if(m->StateFirstEntry){
        LED_OUTPUT = 0;
    }
    if(BUTTON_PRESSED){
        m->NextState = State_LED_On;
    }
    return qSM_EXIT_SUCCESS;
}
/*-------------------------------------------------------------------------------*/
qSM_Status_t State_LED_On(qSMData_t m){
    static qSTimer_t timeout;
    if(m->StateFirstEntry){
        qSTimerSet(&timeout, 10.0); /*STimer gets armed*/
        LED_OUTPUT = 1;
    }
    if(qSTimerExpired(&timeout)){ /*check if the timeout expired*/
        m->NextState = State_LED_Off;
    }
    if(BUTTON_PRESSED){
        m->NextState = State_LED_Blink;
    }
    return qSM_EXIT_SUCCESS;
}
/*-------------------------------------------------------------------------------*/
qSM_Status_t State_LED_Blink(qSMData_t m){
    static qSTimer_t timeout;
    static qSTimer_t blinktime;
    if(m->StateFirstEntry){
        qSTimerSet(&timeout, 10.0);
    }
    if(qSTimerExpired(&timeout) || BUTTON_PRESSED){
        m->NextState = State_LED_Off;
    }
    if(qSTimerFreeRun(&blinktime, 0.5)){
       LED_OUTPUT = !LED_OUTPUT;
    }
    return qSM_EXIT_SUCCESS;
}

```
Finnaly we add the task to the scheduling scheme running a dedicated state machine.
Note: Remember that you must setup the scheduler before adding a task to the scheduling scheme.
```c
qSchedulerAdd_StateMachineTask(&LED_Task, qHigh_Priority, 0.1, &LED_FSM, State_LED_Off, NULL, NULL, NULL, NULL, qEnabled, NULL);
```

After this, we can run the scheduler and check the functionality.

### Local storage pointer (UserData)
Consider a scenario where you have to build a digital controller for many physical variables, for example a PID controller. The PID algorithm will be the same for all variables. The only difference will be the variable input, the controlled output action and the PID gains. 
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
       1.5, /*time step*/
       28.5, /*Set-Point*/
       0.89, 0.122, 0.001 /*Kc, Ki, Kd*/
    };

    PID_Params_t HumidityControl= {
       0,0,0,0, /*Initial IO state of yt and ut*/
       1, /*time step*/
       60.0, /*Set-Point*/
       2.5, 0.2354, 0.0015 /*Kc, Ki, Kd*/
    };

    PID_Params_t LigthControl= {
       0,0,0,0, /*Initial IO state of yt and ut*/
       0.5, /*time step*/
       45.0, /*Set-Point*/
       5.36, 0.0891, 0.0 /*Kc, Ki, Kd*/
    };

```

A task will be added to the scheme to collect the sensor data and apply the respective control output.
```c
qSchedulerAdd_Task(&IO_TASK, IO_TASK_Callback, qMedium_Priority, 0.1, qPeriodic, qEnabled, "iotask");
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

Then, three different tasks are running to apply the respective PID controller. Note that these tasks refer to the same callback methods and we assign pointers to the respective variables.

```c
qSchedulerAdd_Task(&TEMPERATURE_CONTROL_TASK, PIDControl_Callback, qHigh_Priority, TemperatureControl.dt , qPeriodic, qEnabled, &TemperatureControl);
qSchedulerAdd_Task(&HUMIDITY_CONTROL_TASK, PIDControl_Callback, qHigh_Priority, HumidityControl.dt, qPeriodic, qEnabled, &HumidityControl);
qSchedulerAdd_Task(&LIGHT_CONTROL_TASK, PIDControl_Callback, qHigh_Priority, LigthControl.dt, qPeriodic, qEnabled, &LigthControl);
```

```c
void PIDControl_Callback(qEvent_t e){
    /* Obtain reference to specific controller structure inside the common callback method */
    PID_Params_t *Controller = (PID_Params_t *)e->TaskData; 
    float Error, derivative;
    /*Compute the error*/
    Error = Controller->sp - Controller->yt;
    /*Compute the accumulated error using backward integral approximation*/
    Controller->ie += Error*Controller->dt;
    /*update and compute the derivative term*/
    derivative = (Error - Controller->pe)/Controller->dt;
    /*update the previous error*/
    Controller->pe = Error;
    /*compute the pid control law*/
    Controller->ut = Controller->Kc*Error  +  Controller->Ki*Controller->ie + Controller->Kd*derivative;
}
```


### Using the qTrace# macros

To use the trace macros, an single-char output function must be used. In this example, an UART output function is defined to perform the trace messages. Here, the target MCU is an ARM-Cortex M0 and we reserve the UART1 peripheral for this purpose.

As seen below, the function prototype must follow the QuarkTS output-function definition.
```c
void putUART1(void *sp, const char c){
    UART1_D = c;
    while ( !(UART1_S1 & UART_S1_TC_MASK) ) {} /*wait until is done*/ 
}
```
Later, in the main thread, a call to the qSetDebugFcn is used to setup the output-function

```c
int main(void){
   qSetDebugFcn(putUART1);
   ... 
   ...
}
```


After that, the trace macros will be available for use

```c
void IO_TASK_Callback(qEvent_t e){
   static uint32_t Counter = 0;
   float Sample;
   ...
   ... 
   qTraceMessage("IO_TASK running...");
   Counter++;
   qTraceVariable( Counter, UnsignedDecimal );
   Sample = SensorGetSample();
   qTraceVariable( Sample, Float);
   ...
   ...
}
```

### Microchip XC8 Compiler implementation issues
#### error: can't generate code for this expression
- Cause: When non-required arguments are ignored with a NULL value

Issue response from Microchip:

_The 8 bit PIC architecture has no stack and no registers so parameters passed to functions must be stored in memory as must local variables for functions. The compiler jumps through hoops tracking call trees to understand how memory allocated to locals and parameters can be overlaid. The compiler supports function pointers but needs to know what function they point to so it can place parameters at the locations expected by that function and possibly track overlaying of memory for locals used by that function. All terribly complicated and inefficient (and possibly buggy) but at least it tries to let you use most C features on a very C unfriendly architecture._

- Workaround

1. When NULL is used for a callback (function pointer) use instead a wildcard function.
2. When NULL is used for a void pointer, use instead a random value assuming that you will never de-reference it, for example a wildcard string value.