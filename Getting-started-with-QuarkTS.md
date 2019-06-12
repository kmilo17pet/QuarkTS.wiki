
## Implementing your first QuarkTS-powered firmware
Unpack the source files (QuarkTS.h, QuarkTS.c) and copy it into your project folder. Then include the header file and setup the instance of QuarkTS using the [qSchedulerSetup](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetup) function inside the main thread,
by adding the following code at the top of your main source file:

File: **main.c**

```c
#include "QuarkTS.h"
#define TIMER_TICK   0.001   /* 1ms */ 

void main(void){
    HardwareSetup();  //hardware specific code
    Configure_Periodic_Timer_Interrupt_1ms(); // hardware specific code
    qSchedulerSetup(NULL, TIMER_TICK, IdleTask_Callback, 10); 
    /*
    TODO: add Tasks to the scheduler scheme and run the scheduler
    */
}

```

**Note:** _the fuction  [qSchedulerSetup](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qschedulersetup)  must be called before any interaction with the scheduler._

**Note:** _the procedure *HardwareSetup()* should be a function with all the hardware instructions needed to initialize your specific hardware system._

**Note:** _The procedure *Configure_Periodic_Timer_Interrupt_1ms()* should be a function with all the hardware instructions needed to initialize and run a timer with an overflow tick of 1 millisecond._

Now you can add a task by simply call the function [qSchedulerAdd_Task](https://github.com/kmilo17pet/QuarkTS/wiki/APIs#qscheduleradd_task)

### Programing style example

File: **MyAppTasks.h**

```c
#include "QuarkTS.h"

extern qTask_t CommunicationTask, HardwareCheckTask, CheckUserEventsTask, SignalAnalisysTask;

void CommunicationTask_Callback(qEvent_t);
void HardwareCheckTask_Callback(qEvent_t);
void CheckUserEventsTask_Callback(qEvent_t);
void SignalAnalisysTask_Callback(qEvent_t);
```

File: **MyAppTasks.c**

```c
#include "MyAppTasks.h"

qTask_t CommunicationTask, HardwareCheckTask, CheckUserEventsTask, SignalAnalisysTask;

void CommunicationTask_Callback(qEvent_t e){
    /*
    TODO: Communication Task code
    */
}

void HardwareCheckTask_Callback(qEvent_t e){
    /*
    TODO: Hardware Check Task code
    */
}

void CheckUserEventsTask_Callback(qEvent_t e){
    /*
    TODO: Check User Events Task code
    */
}

void SignalAnalisysTask_Callback(qEvent_t e){
    /*
    TODO: Signal Analisys Task code
    */
}

void IdleTask_Callback(qEvent_t e){ //this task doesnt need an Identifier
    /*
    TODO: Communication Task code
    */
}

```

File: **main.c**

```c
#include "QuarkTS.h"
#include "MyAppTasks.h"

void interrupt OnTimerInterrupt(){ //hardware specific code
    qSchedulerSysTick(); // 
}

void main(void){
    HardwareSetup();  //hardware specific code
    Configure_Periodic_Timer_Interrupt_10ms(); // hardware specific code
    qSchedulerSetup(NULL, 0.01, IdleTask_Callback, 10); 
    qSchedulerAdd_Task(&HardwareCheckTask, HardwareCheckTask_Callback, 120, 0.25, qPeriodic, qEnabled, NULL);
    qSchedulerAdd_Task(&SignalAnalisysTask, SignalAnalisysTask_Callback, qHigh_Priority, 0.1, 200, qEnabled, NULL);
    qSchedulerAdd_Task(&CheckUserEventsTask, CheckUserEventsTask_Callback, qMedium_Priority, NULL); 
    qSchedulerAdd_Task(&CommunicationTask, CommunicationTask_Callback, qHigh_Priority, qTimeInmediate, qPeriodic, qEnabled, NULL);
    qSchedulerRun();
    for(;;){}
}

```

### Using a tick provider function instead feeding the clock from the ISR
Some modern embedded frameworks and SDKs, provides a simple API from the HAL to get the number of time elapsed since startup, usually in milliseconds. When this kind of API is available, you can override feeding the clock from the ISR and instead, just inform the scheduler where to get the clock information from the provided API. Please see how the qSchedulerSetup is invoked.

```c
#include "mcu_HAL.h"
#include "QuarkTS.h"
#include "MyAppTasks.h"

void main(void){
    HAL_Init();  //hardware specific code
    qSchedulerSetup(HAL_GetTick, 0.001, IdleTask_Callback, 10); 
    qSchedulerAdd_Task(&HardwareCheckTask, HardwareCheckTask_Callback, 120, 0.25, qPeriodic, qEnabled, NULL);
    qSchedulerAdd_Task(&SignalAnalisysTask, SignalAnalisysTask_Callback, qHigh_Priority, 0.1, 200, qEnabled, NULL);
    qSchedulerAdd_Task(&CheckUserEventsTask, CheckUserEventsTask_Callback, qMedium_Priority, NULL); 
    qSchedulerAdd_Task(&CommunicationTask, CommunicationTask_Callback, qHigh_Priority, qTimeInmediate, qPeriodic, qEnabled, NULL);
    qSchedulerRun();
    for(;;){}
}

```



For implementation guidelines and application notes go [here](https://github.com/kmilo17pet/QuarkTS/wiki/Implementation-guidelines-and-application-notes)
