# Mensaje que sale de la entidad física

## Tipos de Mensajes

#### Alerta1: *Apertura no permitida*, se detecta una presencia en horarios no permitidos
#### Alerta2: *Puerta abierta*, se ha abierto la puerta y lo ha estado por más del tiempo permitido
#### Alerta3: *Apertura sospechosa*, se han hecho 3 intentos de clave, todos incorrectos.


#### El mensaje que se va a enviar para una apertura no permitida: 

Teclado numérico:

```json
{
  numeroCasa: "",
  horaEnvio: "",
  claveIngresada: "",
  elementoFisico: ""
}
```
#### El mensaje que se envía cuando la puerta esta abierta mucho tiempo

Sensor de abierto:

```json
{
  numeroCasa: "",
  horaEnvio: "",
  estado: "",
  elementoFisico: ""
}
```
#### El mensaje que se envía cuando la puerta se intenta abrir a una hora no permitida

esta funciona con el reloj del hub
```json
{
  numeroCasa: "",
  horaEnvio: ""
}
```

# URLs de MQTT

### El orden jerárquico de los componentes de MQTT va ser el siguiente:

 _criticidad/tipo/unidadResidencial/residencia/dispositivo_

**Criticidad:** Las notificaciones pueden tener 3 niveles de criticidad: 

**- Alta:** Cuando es una emergencia (Batería baja, puerta abierta X tiempo,X intentos de clave incorrecta y apertura de puerta en intervalo de tiempo no permitido).

**-Media:** Cuando es un fallo(Red inalambrica interna caída, Internet del inmueble caído). 

**-Baja:** Cuando el dispositivo está en un estado normal(notificación de puerta abierta, notificación de puerta cerrada).

>Se decidió utilizar la criticidad como tópico de primer nivel para  minimizar el número de suscripciones que el cliente >tiene que hacer y así lograr optimizar el tiempo de respuesta de las mismas.

**Tipo**: Cata criticidad tiene tipos, por ejemplo, como se explicó anteriormente, la criticidad alta corresponde a emergencias, luego en tipo tenemos: aperturaNoPermitida, puertaAbierta, claveIncorrecta.
Así mismo, para fallos: redCaida, sinInternetInmueble. Para estado normal: open, close.

>En cuanto a los _topics_:  *_unidadResidencial,residencia,dispositivo_*, corresponden a la unidad residencial o conjunto, >la casa o apartamento y la puerta, respectivamente. Estos nos permiten tener en detalle la residencia sobre la cual se >está notificando.






