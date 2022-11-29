# Devices
## Free devices
* https://www.hackerbci.com/
* https://openbci.com/ - 3D printed headset
* https://en.wikipedia.org/wiki/OpenBCI
* https://docs.openbci.com/

## Headset and electrodes
* [Headset - Mercado Livre](https://produto.mercadolivre.com.br/MLB-2040164565-eletrodo-para-eeg-banhado-a-ouro-5-unidades-_JM?matt_tool=17886187&matt_word=&matt_source=google&matt_campaign_id=14303385272&matt_ad_group_id=123813166217&matt_match_type=&matt_network=g&matt_device=c&matt_creative=539491049162&matt_keyword=&matt_ad_position=&matt_ad_type=pla&matt_merchant_id=459713938&matt_product_id=MLB2040164565&matt_product_partition_id=1406962590621&matt_target_id=pla-1406962590621&gclid=CjwKCAiAz--OBhBIEiwAG1rIOuxODB-eOQB3fY_Z0KmfkqBOJP7WCY1sCmgU169-CQ3pqp6SHr__WhoCAL4QAvD_BwE)

# Formulas
## Nernst Equation
* Equilibrium of a particular ion in the neuron.
```
Eion
Voltage = R*T        [ion]out
         ----- * ln(----------)
          z*F        [ion]in
```

* Example:
  * Concentration of `K⁺` outside of a neuron is `10mM` and inside of the neuron is `150mM`, assume the temperature is `37°C`.
  * T is in Kelvin: 37 + 273 = 310K
  * z is the valence of the ion: `K⁺` is `+1` (`Cl⁻` is `-1`, `Ca²⁺` is `+2`).
  * [ion]out is 10mM
  * [ion]in is 150mM
  * R is constant: 8.314 J/K*mol
  * F is constant: 96485 C/mol
```
V = 8.314 * 310       10    = -72.34mV
    ----------- * ln(----)
     1 * 96485       150
```

## GHK Equation
* Steady potential of a membrane with several ions.
* P is the permeability of each ion in the membrane.
```
Vm = R*T        Pk*[K]o + PNa*[Na]o + PCl*[Cl]i
    ----- * ln(--------------------------------)
      F         Pk*[K]i + PNa*[Na]i + PCl*[Cl]o
```
* Example:
  * T is in Kelvin: 37 + 273 = 310K
  * Pk = 100, Pna = 4, Pcl = 10
  * [K]o = 55, [K]i = 140
  * [Na]o = 105, [Na]i = 10
  * [Cl]o = 119, [Cl]i = 12
  * R is constant: 8.314 J/K*mol
  * F is constant: 96485 C/mol
```
V membrane
Vm = 8.314 * 310       100*55 + 4*105 + 10*12   = -22.78mV
    ------------ * ln(------------------------)
        96485          100*140 + 4*10 + 10*119
```

## Driving Force
```
driving force = Vm - Eion
```

# Simulator
## PHET
* [Neuron Simulator](https://phet.colorado.edu/en/simulations/neuron)

# Bookmarks
## Harvard X
### Fundamentals of Neuroscience
* [Part I - Electrical Properties](https://pll.harvard.edu/course/fundamentals-neuroscience-part-1-electrical-properties-neuron?delta=2)
* [Part II - Neuron Networks](https://pll.harvard.edu/course/fundamentals-neuroscience-part-2-neurons-and-networks?delta=2)
* [Part III - The Brain](https://pll.harvard.edu/course/fundamentals-neuroscience-part-3-brain?delta=2)
### YouTube
* [Harvard - Action Potential](https://www.youtube.com/watch?v=oa6rvUJlg7o)