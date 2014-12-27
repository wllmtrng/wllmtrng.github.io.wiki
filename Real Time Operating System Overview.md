## Definition of a Real Time
From Donald Gilles:

"A real-time system is one in which the correctness of the computations not only depends upon the logical correctness of the computation but also upon the time at which the result is producted. If the timing constraints of the system are not me, system failure is said to have occurred."

POSIX Standard 1003.1 defines "real-time" for operating systems as:

"Realtime in operating systems: the ability of the operating system to provide a required level of service in a bounded response time"

## Hard Real Time
A hard real time system requires computations to be performed on time, with a late computation being catastrophic to the system.

A life example of a hard real time is a robot that performs certain tasks in an fast paced assembly line. The robot needs to perform its tasks with a guaranteed time requirement. Any delay will result in a serious failure in the assembly line.

An example of a hard real time system is a fly-by-wire Flight Control Computer. The FCC must transmit the pilot's commands with a guaranteed time requirement. If there is any delay with transferring the pilot's commands, the aircraft can become unstable, which can result in a crash.

## Soft Real Time
A soft real time system does not require computations to be performed on time. The tardiness of computations can be tolerated until the value diminishes to zero.

A life example of a soft real time system is a waiter at a dine in restaurant. When a customer orders food or asks for the check, the waiter can fulfill the customer's request within a certain timeframe, as long as it's reasonable.

An example of a soft real time system is a digital camera. When the user takes a picture, there may be some reasonable delay with taking the picture based on the memory card. Because the delay can be tolerated and catastrophic, a digital camera is considered a soft real time system.

## Real Time Operating System
A real time operating system is an operating system intended to serve applications that are developed with the intention of processing data as it comes in without any buffering delays.

The design goal of an RTOS is not high throughput, but rather the ability to guarantee deterministic behavior. An RTOS provides the ability to determine when and how long a task can be performed. To achieve this, an RTOS usually has to meet these basic requirements, as described by QNX Engineer, Steve Furr:

" In order to do so, the following basic requirements must be met:

1. Higher-priority tasks always execute in preference to lower-priority tasks.
2. Priority inversions, which may result when a higher-priority task needs a resource allocated to a lower-priority one, are bounded.
3. Non-schedulable activities, including both non-realtime activities and operating-system activities, don't exceed the remaining capacity in any particular division.

Because of condition 3, we must discount those activities outside of the control of the operating system, yielding the external factors provision above.

We can then derive the following operating system requirements (OSRs):

1. The OS must support fixed-priority preemptive scheduling for tasks (both threads and processes, as applicable).
2. The OS must provide priority inheritance or priority-ceiling emulation for synchronization primitives.
3. The OS kernel must be preemptible.
4. Interrupts must have a fixed upper bound on latency.
    * By extension, nested interrupt support is required.
5. Operating-system services must execute at a priority determined by the client of the service.
    * All services on which it is dependent must inherit that priority.
    * Priority inversion avoidance must be applied to all shared resources used by the service.

OSR 3 and OSR 4 impose a fixed upper bound on the latency imposed on the onset of any particular realtime activity. OSR 5 ensures that operating system services themselves - which are internal factors - don't introduce non-schedulable activities into the system that could violate basic requirement 3.
"

## Difference between an RTOS and conventional OS
The main difference is that a conventional OS like Linux implements a fairness policy in regards to processes. Each process has an equal chance to perform its task which can result in unpredictable delays in regards to computations.

## References
* [http://www.faqs.org/faqs/realtime-computing/faq/](http://www.faqs.org/faqs/realtime-computing/faq/)
* [http://www.qnx.com/developers/articles/article_298_1.html](http://www.qnx.com/developers/articles/article_298_1.html)