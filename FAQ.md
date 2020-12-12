# Frequently asked questions

## Do you sell finished WLED-wemos-shield?
As of right now I don't assemble and sell shield. All my intend was to help WLED community with affordable DIY solution. Especially for the beginners. You can order PCB and parts very cheap. Talk to your friends DIYers and assemble few PCBs for yourself and friends - have fun. People doing classes for the assembly and fun. Old people who never hold soldering iron in their hands. Participate https://wled.discourse.group/ and you find people from all around the world who already doing shield or think about it. If nothing above is good for you. You can buy similar board from Quinled.

## What fuse should I pick?
To find out what fuse is suitable for you, you need to find out the maximum power consumption of your LED strip.
For reference you can use [_this chart_](https://quinled.info/2020/03/12/digital-led-power-usage/) or you can find out by setting the color to white and measure with a multimeter.

⚠️ **CAUTION:** Never connect parallel when measuring the current flow. Always in series.

Do it like this:

![how to measure current](https://www.electronicshub.org/wp-content/uploads/2015/09/Current-Measurement-using-Multimeter.jpg)

**Or better:** Look into the manual of your multimeter.

Now you should see the amps on your multimeter. Make sure that the color is set to white and brightness is set to maximum. Take smallest possible fuse, but higher than the number on your multimeter.

For example when your multimeter says 1.6A the next smallest fuse i can find on Digikey is 2A. And so you go on.

If you are not sure about something feel free to [ask](https://github.com/srg74/WLED-wemos-shield/issues).

## What can I do with bare minimum?
With the bare minimum shield you can only connect to a 5V power supply and 5V LED strip.
Missed features are:

❌ 5V or 12V power selector. With selector you can use 12V LED strips.<br>
❌ I2C Sensors<br>
❌ OLED display<br>
❌ Buttons<br>
❌ Additional input for sound reactive fork, or add-on boards<br>

## Do I need R2?
If you add the option [Button](https://github.com/srg74/WLED-wemos-shield/wiki/Options#5-button) you have to assamble R2 only if you have trouble to operate that button and have strange behavior. Usually you can skip it. Just instead of resistor put wire jumper. But some boards don’t want to work without it. For for some LED strips the resistor is reducing ringing effect. For old WS2812 (not B) it's recommended to have one.<br>
**Wire jumper:**<br>
<a href="https://ibb.co/d7fdzhP"><img src="https://i.ibb.co/d7fdzhP/IMG-20201211-201626.jpg" alt="IMG-20201211-201626" border="0"></a>

## Do I need R1?
R1 you don’t need too unless your board need pull-up resistor. Just do nothing here. It's only needed if you have a problem with operating button. If your button is not working reliably solder jumper JP3 and add resistor R1. JP3 are the two pads with small gap.

## What is the maximum load i can connect to this?
The maximum load you can connect is **10A**. But if change the relay K1 to [this](https://www.aliexpress.com/item/32842347863.html?spm=a2g0o.detail.1000023.15.21953b72Bjcqy7) relay you can even connect up to 20A.