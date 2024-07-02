# Rainsensor

The rainsensor on the **Parkside PMRA 20-Li A1** consisist of 2 screws on the rear of the robot.
The screws are mounted close together.
The first screw is tied to (electrical) ground; the negative pole of the battery.
The second screw is connected via a resistor to a supply voltage. A droplet of water will complete the circuit and will cause the voltage on the second screw to drop.

I measured the circuit and the supply voltage on my robot is 2.7V, and when the 2 screws are short-circuited, 86mA will pass through.
This means that the resistor should be about 31 Ohm.

One output pin of the ESP will be spliced into the cable running to the second screw. Configured as open open drain output, it will not affect the rain sensor as long as the output is high. It will drop the voltage on the second screw when the output is made low. A 270 Ohm resistor will limit the maximum current output of the pin, protecting the ESP output. I found that a higher resistance value will work just as well.

![afbeelding](https://github.com/Gabriel-LG/HA_Mower/assets/373107/79cf5a83-f94a-4686-a7ae-296cb65d4ef4)



