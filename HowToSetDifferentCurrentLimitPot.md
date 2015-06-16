#How to set different charging current limit (pot)

# Setting different charging current limit (potentiometer) #

You can use a potentiometer to change PWM width (charging current).

![http://evracing.cz/wiki/simple-evse/images/controll_pot.jpg](http://evracing.cz/wiki/simple-evse/images/controll_pot.jpg)

Default charging current 16A is set every time the plug is removed from the electric network (reset).

Here is an algorithm used:
```

//we get current limit from the pot
if (pot_value <= 222) { //<4.4V, amps 6-80
  amps = 6 + (222-pot_value)/3;
}

```

Then if we know ampers and want to determine voltage on the pin:
```
pot_value = 240-3*amps
Vpin = 5*pot_value/255
```

  * for 32A the voltage should be around 2.82V
  * for 10A the voltage should be around 4.12V

Minimum is 6A and the voltage is 4.35V. Above 4.4V it means that this potentiometer feature of setting current is not used and default 16A is used.

Volts = 5*(240 - 3*amps)/256

In brackets you can find approximate values for resistor divider (https://en.wikipedia.org/wiki/Voltage_divider) which can be used instead of potentiometer.

Voltage divider is calculated to match desired volts:
Volts = R1/(R1+R2)*5

  * 18A: 3.63V (R1 = 2k4, R2 = 6k8)
  * 20A: 3.52V (R1 = 2k7, R2 = 6k8)
  * 25A: 3.22V (R1 = 3k9, R2 = 6k8)
  * 32A: 2.81V (R1 = 5k6, R2 = 6k8)