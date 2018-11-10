### CoDel (Controlled Delay) Algorithm

• It is parameterless—it has no knobs for operators, users, or implementers to adjust.

• It treats good queue and bad queue differently—that is, it keeps the delays low while permitting bursts of traffic.

• It controls delay, while insensitive to round-trip delays, link rates, and traffic loads.

• It adapts to dynamically changing link rates with no negative impact on utilization.

• It is simple and efficient—it can easily span the spectrum from low-end, Linux-based access points and home routers up `  to high-end commercial router silicon.
 
CoDel identifies the persistent delay by tracking the (local) minimum queue delay packets experience. To ensure that the minimum value does not become stale, it has to have been experienced within the most recent interval. When the queue delay has exceeded target for the current interval, a packet is dropped and a control law sets the next drop time. The next drop time is decreased in inverse proportion to the square root of the number of drops since the dropping state was entered, using the well-known relationship of drop rate to throughput to get a linear change in throughput. When the queue delay goes below target, the controller stops dropping. No drops are carried out if the buffer contains fewer than an Maximum Transmission Unit worth of bytes. 

Target and interval are constants with straightforward interpretations. Below a target of 5 ms, utilization suffers for some conditions and traffic loads; above 5 ms there is very little or no improvement in utilization. Interval is loosely related to RTT since it is chosen to give endpoints time to react without being so long that response times suffer. A setting of 100 ms works well across a range of RTTs from 10 ms to 1 second (excellent performance is achieved in the range from 10 to 300 ms).


### Modified CoDel
To ensure that the minimum value does not become stale, it has to have been experienced within the most recent interval. When the queue delay has exceeded target for the current interval, a packet is dropped and a control law sets the next drop time. The next drop time is decreased in inverse proportion to the inverse of the number of drops since the dropping state was entered. When the queue delay goes below target, the controller stops dropping. No drops are carried out if the buffer contains fewer than an Maximum Transmission Unit worth of bytes. 

Target and interval are constants with straightforward interpretations. Below a target of 5 ms, utilization suffers for some conditions and traffic loads; above 5 ms there is very little or no improvement in utilization. Interval is loosely related to RTT since it is chosen to give endpoints time to react without being so long that response times suffer. A setting of 30 ms works well across a range of RTTs from 10 ms to 1 second (excellent performance is achieved in the range from 10 to 300 ms).