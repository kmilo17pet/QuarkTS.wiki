## qSetup
###Prototype : 
``
void qSetup(qTime_t ISRTick, qTaskFcn_t IDLE_Callback, unsigned char QueueSize)``
``````

Task Scheduler Setup. This should be the first call in the application main thread.
Parameters:

*ISRTick - This parameter specifies the ISR background timer period in seconds(Floating-point format)
*IDLE_Callback - Callback function to the **IdleTask**. If you want to disable the Idle Task functionality pass `**`NULL** as argument.

   Returns:

      The two integers multiplied together.

   See Also:

      <Divide>
*/