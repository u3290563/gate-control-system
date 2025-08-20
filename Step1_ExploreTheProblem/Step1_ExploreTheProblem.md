## 1. Explore the Problem

One of the key infrastructure components of a railway crossing area is a gate control system. The system is in charge of controlling the operation of raising or lowering the gates based on a set of predefined criteria. Such an operation is considerably crucial, as it directly affects the safety concern of vehicles involved. Specifically, the system must be able to monitor and capture the movement status of the vehicles to avoid any potential collisions, which includes but is not limited to these 2 data types:

- Input: train approaching sensor, train on crossing sensor, clear track sensor, vehicle on track sensor, and clock time.

- Output: gate controller (raise up or lower down) and warning light.

Given such a context, there are 3 key stakeholders involved in the scenario, including train drivers, other vehicle drivers and gate administrators. While this solution has been designed based on a general basis of road rules, it is still important to reflect with the designated countries since each country might apply different transportation policies that could alter the system variables. The solution, therefore, cannot cover all cases given such complexity. Additionally, it is under the assumption that the sensors used in this solution are able to capture and monitor effectively the speed of the participating vehicles. This is because, in some cases, vehicles might operate at a much higher speed that could exceed the measurement capability of the sensors.