The system sampling rate is 10Hz, as based on similar movement based projects which had utilised sampling rate in this order of magnitude. We considered 10Hz to be enough to capture sufficient data to characterise movements but also not too large as to place unachievable deadline constraints on the application.

This means the overall maximum system latency from sampling to outputting a prediction from the neural network is 100ms.

## Real-time Software Considerations

* Timer: To achieve the 10Hz sampling rate, the CppTimer wrapper around the Linux Timers was used. Although not giving the best timing accuracy, it was felt for a maximum latency of 100ms it was acceptable to use this as a system clock.

* Threads: Threads are extensively used in order to separate out different tasks that can be performed in parallel. Qt inherently uses threads in its architecture meaning each window is in its own thread and events such as paint events from one window do not depreciate performance of a task performed by another window. The class SampleTimer, responsible for sampling and filtering data, is also placed into its own thread meaning the sampling of data is performed without hindrance from other tasks which might effect consistency in the sampling rate. It also ensures data shared between threads, such as the buffer storing the new data samples, is protected by mutex where required to avoid race conditions.  

* Slots and Signals: Qt provides its own framework for communicating between threads and producing more event driven code. A signal is emitted which then calls a slot similar to a callback. This means the code can be event driven, increasing the real-time performance of the system. 