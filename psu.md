# PSU (Power Supply Unit)
| concept | description | example
| ------- | ----------- | -------
| 80 Plus | A certification program. When a PSU converts AC to DC: how much energy is lost during the conversion? | Types of certification: std (80+%), bronze (81+%), gold (87+%), platinum (89+%), titanium (90+%). A 80% value means that at least 80% of power is preserved at 50% load, that is, 120 W is needed to supply 100 W.
| AC | Alternative Current | The power supplied from a household electrical outlet.
| APFC | Active PFC |
| continuous power | The amount of power that can be supplied continuously. There is no standard definition of what constitutes "continuously".
| DC | Direct Current | The power supplied from a battery.
| peak power, peak surge power | The maximum power above continuous power that can be handled for a limited time without damaging the supplied components. There is no standard definition of what constitutes "peak".
| polarity | A DC jack and plug can have either positive or negative center and must be connected with a pole with the same polarity. An incompatible polarity could cause serious harm to the electronic device.
| PFC | Power Factor Correction |
| PPFC | Passive PFC ["Power supplies with passive PFC should be considered outdated and can be considered inferior. And don't confuse efficiency and PFC!", Picking The Right Power Supply: What You Should Know, by Aris Mpitziopoulos June 8, 2016 at 6:00 PM](http://www.tomshardware.com/reviews/psu-buying-guide,2916-4.html)|

# DC input power jack
If the motherboard has a DC input power jack, ensure information is provided about the
* polarity,
* voltage,
* outer and inner connector dimensions.

If no information is provided then there is no safe method to determine polarity. Using a power adapter with wrong polarity can cause harm to the motherboard.

## using a multimeter to measure polarity
The following method is not verified as secure. Connect the power plug to the jack. Unsure if connecting the adapter without turning the power on will cause any damage. Use the multimeter to measure polarity.

* [Testing DC Jack on a Laptop Motherboard with Multimeter](https://www.youtube.com/watch?v=yh5Ai8tAb1k)
* [HOW TO USE A MULTIMETER to verify polarity and voltage](https://www.youtube.com/watch?v=Cgtsorabhsg)

# important protective circuits
Ensure the `PSU` implements at least the following features.
| feature | protection
| ------- | ----------
| NLO | No-Load Operation
| OCP | Over-Current Protection
| OPP | Over-Power Protection
| OTP | Over-Temperature Protection
| OVP | Over-Voltage Protection (primary and secondary)
| SCP | Short-Circuit Protection
| UVP | Under-Voltage Protection (primary and secondary)

* The electrolytic caps on the secondary side must come from a reputable vendor and have a temperature rating of 105 °C, not 85 °C.
