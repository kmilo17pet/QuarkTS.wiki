Read [this](https://github.com/kmilo17pet/QuarkTS/wiki/Getting-started-with-QuarkTS) to getting started with QuarkTS

### Linked RBuffers
This example shows the usage of the QuarkTS RBuffers. The application is the classic producer/consumer example. The producer task puts data into the buffer. When the buffer reaches the trigger level, the consumer task is triggered to start fetching data from the buffer. 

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
 

### Obtain task-EventData from a state machine
When a task is running a dedicated state-machine, the specific task event-info can be obtained a generic pointer inside the **Data** field of the FSM pointer passed as input argument inside every state. Check the example below.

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
