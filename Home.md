### Problemstellung
Ein Punkt soll mit fortschreitender Zeit eine Kreisbewegung nachbilden.

#### 1. Ansatz:
Normalerweise wird ein Graph mittels einer Funktion *`f(x)`* beschrieben.  
In unserem Kontext würde solch eine Kreisfunktion also zu jedem *`x`*-Wert den passenden *`y`*-Wert 
rausspucken.  
```python
def f(x):
    # some calculations...
    return y
```
#### Problem von 1.: Mehrdeutigkeit der Kreisfunktion
Notwendig für eine Funktion ist die *Eindeutigkeit*:  
Für jeden *`x`*-Wert darf es nur einen *`y`*-Wert als Lösung geben, und das ist in unserem Fall nicht gegeben: 
 
![Mehrdeutigkeit im Kreis](https://user-images.githubusercontent.com/32893711/58786949-00df0200-85e9-11e9-9588-c16ae1795f24.png)

* *`P_1`* und *`P_2`* besitzen bei gleichen *`x`*-Wert unterschiedliche *`y`*-Werte.*   


  
#### Lösung des Problems:  
Die Kreisfunktion darf also nicht von *`x`* auf *`y`* projizieren *`(f(x) → y)`*.  
Eine alternative Darstellung eines Punktes zum Koordinatenursprung ist das sogenannte *Polarkoordinatensystem*.  
Hierbei wird jeder Punkt durch seinen Abstand *`r`* zum Koordinatenursprung und dem Winkel *`θ`*(*theta*) zur Waagerechten beschrieben:  
![Darstellung durch Polarkoordinaten](https://user-images.githubusercontent.com/32893711/58786995-1a804980-85e9-11e9-95f1-c68addbb64de.png)

*Der Punkt *`P_1`* wird durch seinen Abstand *`r`* und den Winkel *`θ`* eindeutig definiert*.  
*`x`* und *`y`* sind im Polarkoordinatensystem wiefolgt definiert:  

*`x = r * cos(θ)`*  
*`y = r * sin(θ)`*

Im nachfolgenden Code sind die Formeln zur Bestimmung von *`x`* und *`y`* im Polarkoordinatensystem enthalten:  
```python
def f(current_theta):
    # calculate the bodie's new angle
    new_theta = current_theta + delta_theta
    x = radius * math.cos(new_theta)
    y = radius * math.sin(new_theta)
```