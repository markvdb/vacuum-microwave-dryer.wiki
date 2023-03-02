# Technical inspiration
- https://www.sciencedirect.com/science/article/pii/S0260877415002848
- http://stainlessstuff.net/dehydrator.html
- https://edgeryders.eu/t/how-to-build-a-diy-microwave-vacuum-dryer/3575
- https://www.sciencedirect.com/science/article/pii/S0260877411004973
- Vacuum-assisted microwave drying characteristics of green bell pepper, http://dx.doi.org/10.7455/ijfs/6.1.2017.a7
- A fast drying method for the production of salted-and-dried meat, https://www.scielo.br/j/cta/a/xkN9TCFct3bt8T3CJK9QsJs/

# bom
- flatbed microwave
  - ceramic bottom plate
  - no turntable: ohne Drehteller, zonder draaiplateau 
  - examples:
    - Casio M 20 Cube Ceramic 20l, 114.61€ amazon.de warehouse
    - Medion MD10744 20l, 96.02€ amazon.de warehouse
    - Severin MW7761 20l, 94.72€ amazon.de warehouse
    - Severin MW7777 25l, 229.63€ amazon.de warehoue
    - Sharp RAS202FI 23l, 127.85€ bol.com
    - Sharp RAS232FI 23l, not available
    - Sharp R360BK 23l, 155€ bol.com 
    - Sharp R360S 23l, 168.95€ bol.com
    - Sharp QS204AEB 20l, 99.30€ amazon.de warehouse
    - Sharp QS254AEB 25l, 139.83€ amazon.de warehouse
    - Sharp QS302AEB 30l, 236.61€ amazon.de warehouse
- condenser
  - preferably stainless steel & copper
  - preferably Graham or Dimroth, see https://en.wikipedia.org/wiki/Condenser_(laboratory)#Modern_condensers
- chiller
  - dimensioning?
- vacuum pump
  - preferably oilless
  - dimensioning?
  - reuse existing compressor?
- 2l+ microwave safe glass bowl
- bowl lid
  - solid glass or food grade microwave resistant
  - flat
- straight angle ptfe fitting
  - food grade
  - connects to tubing inside microwave
- silicone gaskets
  - for use between bowl and lid
  - for use between lid and ptfe fitting
- tubing
  - food grade silicone, de: Silikonchlauch lebensmitteltauglich
  - dimensioning?
- metal tube clamps
- heat sensor
- weight sensor
- temperature sensor (ds18b20? bme280?)
- pressure sensor
- embedded controller: esp32, banana pi or raspberry pi
- embedded controller user interface: non-touch screen wuth keypad, or touch screen
- heatshrink tubing

# tools
- soldering iron
- cordless drill
- screwdriver
- (optional) microwave radiation measure
- (optional) thermometer gun
- food moisture meter

# faq
### Avoiding microwave radiation escaping
The hole in microwave wall is within tolerance according to the research paper. It's a metal cylinder that protrudes about 4 cm on the back of the oven (for extra attenuation). It's way below the wavelength. Check the hole with a microwave radiation measure or put organic material in front of it and measure temperature delta.