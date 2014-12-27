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

The design goal of a RTOS is not high throughput, but rather the ability to guarantee deterministic behavior. A RTOS provides the ability to determine when and how long a task can be performed.

## References
* [http://www.faqs.org/faqs/realtime-computing/faq/](http://www.faqs.org/faqs/realtime-computing/faq/)
* [http://www.qnx.com/developers/articles/article_298_1.html](http://www.qnx.com/developers/articles/article_298_1.html)