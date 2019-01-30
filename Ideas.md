# Restricciones
Toda la enegía (excepto un pack de 4 pilas para la parte de control) debe salir del **panel solar**. Sus características teóricas (habrá que estudia las reales) son las siguientes:
* Potencia: 100W
* Medidas: 1060 x 540 x 3 mm
* Características típicas (en condiciones de test: 1000 Wtts/m^2; 25ºC):
	* tensión circuito abierto: 21V
	* corriente de cortocircuito: 6.3A
	* Tensión a máxima potencia: 17.5V
	* Corriente a máxima potencia: 5.7A

# Diseño

## Electrónica
La idea es obtener una tensión constante con la que se pueda contar en todo momento. Para ello se puede poner un circuito _step-down_ que nos dé una tensión de 15v, a partir de los 17-21v del panel. Tiene que ser suficiente para proporcionar la corriente para los motores (5-6A).

## Motores
El barco tendrá uno o dos motores, dependiendo de las características del casco (monocasco o catamarán).
Los motores deberían consumir prácticamente toda la potencia que dé el panel. Por lo tanto, sus características deben ser 15v 5A (si es un único motor) o 15v 2.8A (si son dos motores).

### Motores bushless
Son los motores preferidos. Presentan las siguientes ventajas:
* son los de más rendimiento
* al no tener escobillas, se pueden sumergir. 

Como inconvenientes se puede señalar:
* Tienen la limitación de que los drivers (ESC) suelen ser unidireccionales, por lo que la maniobrabilidad del barco estará limitada.
* Normalmente los motores son de tensiones bajas y corrientes muy altas. Será complicado encontrar unos que se adapten a los requisitos eléctricos
* Normalmente giran muy rápido. En el agua, una velocidad excesiva de la hélice puede ocasionar [_cavitación_](https://es.wikipedia.org/wiki/Cavitaci%C3%B3n), lo que reducirá el rendimiento y degradará la hélice. 

### Motores DC
La opción de motores DC presenta la siguientes ventajas:
* son más baratos y accesibles (reutilizar motores antiguos)
* los drivers son más sencillos y baratos, y pueden ser bidireccionales
* son más lentos, pero suelen tener más par a bajas revoluciones

Las desventajas son: 
* tienen menos rendimiento
* no se pueden sumergir, lo que complica el diseño. Puede haber dos soluciones:
  * hacer un compartimento estanco para el motor, con retén en el eje de la hélice. En este caso puede entrar algo de agua, y hay que prever la forma de sacarla
  * colocar el motor en una posición elevada, por encima del nivel del agua. Esto se suele hacer con un ele de hélice bastante largo situado en diagonal, lo que reduce la eficiencia de la hélice al no empujar exactamente en el sentido del movimiento. Se puede mejorar poniendo un eje dividido en dos secciones unidas por un cardan, con la parte final horizontal.

# CASCO
Este es uno de los aspectos fundamentales del diseño. Las posibilidades son muchas:
* Monocasco: la más sencilla e inmediata. El típico barquito.
* Multicasco:
  * catamarán: dos patines a los lados. Menos resistencia al agua y mayor estabilidad que el monocasco
  * trimarán: un casco central que contiene casi todo el peso y un patín a cada lado para darle más estabilidad.