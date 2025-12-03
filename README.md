# Yamaha Pedal

I was curious as to the electrical interface of the Yamaha pedal
received with a keyboard. Since this was a spare, I contributed
some time to the oscilloscope to determine the interface.

Essentially the (very oversized) plug presents two contacts, and
the raw read under normal conditions without the pedal depressed
looks like this.

![image](pedal-released.png)

There is approximately <=210mV of amplitude around zero.

This is just noise.

However, when the pedal is depressed we instead see the
following.

![image](pedal-depressed.png)

Thereis approximately 2V of amplitude around zero.

This is probably coming from the oscilloscope.

In any event, a safe read condition may be +/- 500mV.

Opening up the design is a simple switch (on-off) with strain relief and a spring for mechanical resistance.

![image](internal-design.webp)

![image](internal-mechanism.webp)

The model number is WT73310-4.

The polymer is black ABS.

## Takeaway

Very cheap mass produced design, for a basic foot-pedal on-off switch.

Missing features include cable gland / grommet, water seal, weight, durability, configurable resistance, cable ferrite, and a more spatially efficient interface plug.

It would be simple to repurpose as a foot pedal for other on-off applications, such as machine tools, although the lightweight plastic build quality, poor seal, and electrical interference would presumably be poorly matched to industrial environments.

I would be interested to take a look at alternate designs in sewing machines to see how they vary.

Probably China has much better mechanically more solid pedals available for less money running all manner of small machine tools in low automation fabrication.
