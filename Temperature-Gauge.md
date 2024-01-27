The **Temperature Gauge** is a utility block that can detect the environmental temperature around it.  However, this does not include blocks that give off temperature, only biome temperature, time of day, weather, and so on.  Depending on whether the Temperature Gauge is detecting cold temperatures or warm temperatures, and what the current environmental temperature is, it will give off a redstone signal.

If the Temperature Gauge is set to detect **cold temperatures**, and the environmental temperature is **neutral**, it will output a signal of 0.  If the temperature is **cold**, it will output a signal of 7.  And if the temperature is **icy**, it will output a signal of 15.

If the Temperature Gauge is set to detect **warm temperatures**, and the environmental temperature is neutral, it will output a signal of 0.  If the temperature is **warm**, it will output a signal of 7.  And if the temperature is **hot**, it will output a signal of 15.

# Usage
When used, the Temperature Gauge will switch between detecting cold temperatures or warm temperatures.