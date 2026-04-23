Requirements for the CB

Planning on beating $900 price set by NK on their product... By how much?? I don't know\! 50% or more probably.  
WIll examine coxbox further at SRA.

[https://nksports.com/coxbox-gps](https://nksports.com/coxbox-gps)  
[https://www.ifixit.com/Guide/Nielsen-Kellerman+CoxBox+Battery+Replacement/183648](https://www.ifixit.com/Guide/Nielsen-Kellerman+CoxBox+Battery+Replacement/183648)  
[https://www.amphenol-sine.com/44-series](https://www.amphenol-sine.com/44-series)  
[https://youritech-online.com/products/lq050t5dw03-sharp-5-inch-400x240-lcd-display-with-cmos-1-ch-6-bit-for-automotive-display?variant=45027883122997\&country=US\&currency=USD](https://youritech-online.com/products/lq050t5dw03-sharp-5-inch-400x240-lcd-display-with-cmos-1-ch-6-bit-for-automotive-display?variant=45027883122997&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic)  
(5in display)

3.20" tall x 4.4" diameter

Possibly introduce built-in audio recording?

Features in CoxBox GPS:  
Speed (GPS)  
Memory  
Cumulative Splits  
Distance per Stroke  
Instantaneous split speed  
LiNK Logbook™ integration

Reqs:  
Standard file formats (FIT TCX)

Power Input:  
15v at 1.2amps (original NK)  
Likely need to reverse engineer the connectors. 100% the audio one, maybe also the microphone connector as well. Power connector too

Cannot certify water proofing, but we can aim to be on the level of ip67

Items List

* RPI Zero 2w (easiest board to work on, don’t want to write assembly, linux is helpful for device support\!)  
* GPS: SparkFun Ublox NEO-M9N Breakout  
* Display: Sharp Memory LCD  
* Audio Amp: Unsure need to do research  
  * This is the hardest thing to do BY FAR  
  * Computer can control bits and pieces of it (volume, etc.), but fundamentally it’s a separate circuit  
  * MAX Amplifier  
  * [https://www.amazon.com/max98357a/s?k=max98357a](https://www.amazon.com/max98357a/s?k=max98357a)  
* Amphenol C091 Series Connectors (Maybe another spec)  
* Battery  
  * Need capacity..   
  * 18650 cells might work well, 2-3 of them  
  * http://batteries.parametrek.com/index.html?size=18650\&chemistry=%C2%AF%5C\_(%E3%83%84)\_%2F%C2%AF  
* Bongiornio\!\!\! thoughts????

