Generators
---
```
MACHINE      POWER/SEC
Solar Panel  0.625
```
1 Coal = 8 operations  
If we set 1 Coal = 200 power (arbitrary)  
1 operation = 200/8 = 25 power

1 Minecraft day = 10 minutes = 600 seconds  
1 operation = 10 seconds  
600/10 = 60 operations/day  
Continuous coal operation = 60*25 = 1500 power  
If we set 4 solar panels = 1 machine continuously powered (arbitrary)  
1500/4 = 375 pwr/panel/day  
Peak Power = 375/600 = 0.625 pwr/s

Solar Panels
---
Solar panels have a peak generation time at noon, and the generation drops off on a bell curve before and after. Adding a motor flattens this curve at the peak. With an 'Induction Motor' the panel operates at peak efficiency throughout the day.

Power Cables
---
Power cables run along the ground and form a network that transfers power between all connected machines. Power cables require a machine to have a 'Power Port' installed in order to connect and provide power.

Generators function as power sources, inserting power into the network. Machines function as power sinks, taking power out of the network. Power is summed across all attached sources and then is splits across all sinks evenly.

Sinks have a rolling window that tracks the input power rate. The window is the length of a single operation. If power is being supplied at an appropriate rate, the aggregate of the power in the window will be enough for an operation. If not, power will bleed out of the sink. Either the operation can commence only if the sum of the power matches the required amount, or alternatively the machine could still operate but at a speed equivalent to the amount of power being input.