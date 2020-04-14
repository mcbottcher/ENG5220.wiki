## Real-time Requirements
The system sampling rate was chosen to be 10Hz, as based on similar movement based projects which had utilised sampling rate in this order of magnitude. We considered 10Hz to be enough to capture sufficient to data to characterise a movement but also not too large as to place unachievable deadline constraints on the application.

This meant the overall maximum system latency from sampling to outputting a prediction from the neural network had to be 100ms.

## Real-time Software Considerations

* Timer: To achieve the 10Hz sampling rate, the CppTimer wrapper around the Linux Timers was used. Although not giving the best timing accuracy, it was felt for a maximum latency of 100ms it was acceptable to use this as a system clock.

* Threads: The use of threads was extensively used in order to separate out different tasks that could be performed in parallel. Qt inherently uses threads in its architecture meaning each window was in its own thread, meaning events such as paint events from one window would not depreciate performance of a task performed by another window. The class SampleTimer, responsible for sampling and filtering data, was also placed into its own thread meaning the sampling of data would be performed without hindrance from other tasks which might effect consistency in the sampling rate. It was also ensured data shared between threads, such as the buffer storing the new data samples, was protected by mutex where required to avoid race conditions.  

* Slots and Signals: Qt provides its own framework for communicating between threads and producing more event driven code. A signal is emitted which then calls a slot similar to a callback. This meant the code could be more event driven, increasing the real-time performance of the system. 