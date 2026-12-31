## Where do you need BreadBoardCrumbs for
A very, very annoying issue when working with a breadboard is loose connections when using resistors, capacitors or LEDs.
You take a resistor, a capacitor or an LED, bend the wires and push them into the holes of a breadboard.
That's all very well, but then the circuit doesn't work because of an intermittent connection between a component and the board, or some other problem caused by poor contacts.
This annoyed me a lot, and it made me think of a better solution.
I designed a small PCB that holds just one resistor, capacitor or LED. It has a pin at either end, spaced exactly 10.16 mm (0.4 inches) apart.
The board has a footprint for one SMD 1210 resistor, capacitor or LED. The SMD component is small, but just large enough to allow you to read its value easily.
When using an SMD 1210 resistor, the resistance value will still be readable.
The distance between the two pin headers is 10.16 mm, spanning five mounting holes.
It could have been designed with four holes between the pins, but then it would have been a bit too small to handle comfortably.
Believe me, I tried.

## Step 1: Getting what you need
What you need is a set of resistors, capacitors and/or LEDs. SMD components in size 1210 are ideal and match the design of the PCBs.
AliExpress can help you with that. Although prices have gone up due to EU greediness, AliExpress is still a good source for this kind of stuff.
Besides, there are hardly any European suppliers for these components other than those importing them from China themselves.
You can buy a set of 100 pieces with different values for around 7 or 8 euros. Then you'll need some pin headers. Again, AliExpress is the place to buy them.
Next, you'll need the PCBs. I've included the Gerber files you need to order them from JLCPCB.com.
They are a very good and reasonably priced supplier. You'll need to have the boards panelized: small 5 × 15 mm PCBs connected together to form a 75 × 75 mm panel, giving you 75 little PCBs.
They come with V-cuts between the individual boards, so you can simply break them apart.
Since JLCPCB and most other suppliers have a minimum order quantity of five panels, you'll end up with 75 × 5 = 375 little boards.
I agree, that's a lot, but you can always share them with other breadboard enthusiasts.
Besides, you'll probably end up with quite a few little breadboard crumbs anyway!
This is how you order them from JLCPCB. Upload the ZIP file to JLCPCB.com and, in the order form, select "Panel by JLCPCB".
A small window will appear where you can enter the required details. Have a look at the example; it shows you the correct settings.
You'll notice that JLCPCB charges an additional fee for V-cuts on small boards.
The second fiel in the folder, BreadBoardCrumbs_2comp.zip, is a PCB with 2 componenets on it, meant for LED's. It is slightly longer and you can use it if you like.
## Step 2: Producing the Boards
Well, once you've got all the bits and pieces, it's time to start soldering them together.
Use your breadboard to get the pin headers at the correct spacing.
If you have no idea how to solder SMD components, have a look on YouTube. You'll find plenty of good instructional videos showing you how to do it.
You can either hand-solder them or use a reflow method; either will do the job.
Build yourself a selection of resistors, capacitors, LEDs and other components you might need. I myself have quite a large collection of components to choose from.
There are some very nice plastic assortment boxes available that you can use to store them.
If you solder LEDs onto the boards, use a coloured pin header on one side to indicate the cathode or anode, and stick to the same convention throughout your collection.
It makes it much easier to mount them with the correct polarity.
## Step 3: Using the Boards
Once you've finished making several boards, you can start using them on your breadboards.
It now becomes much easier to set up even complex circuits that work reliably.
Adding an extra LED to monitor an MCU output, for example, is a piece of cake.
Just grab an LED board and a resistor board, plug them into your breadboard, and off you go!
If you use a lot of LED/resistor combinations, the PCB is just large enough to accommodate an additional 1210 SMD component.
This would require a redesigned PCB, which you would then have to order from JLCPCB, but it might be worth the effort.

### Disclaimer
This PCB design is provided "AS IS", without any warranty of any kind.
The author accepts no responsibility for any damage, loss or injury resulting from the use, assembly or modification of this design.
Use this design entirely at your own risk.
By downloading or using these files, you accept these conditions.

f you like to buy me a cup of coffee: https://paypal.me/JterHart856?locale.x=nl_NL&country.x=NL
