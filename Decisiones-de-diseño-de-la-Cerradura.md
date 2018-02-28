# Mensaje que sale de la entidad física

## Tipos de Mensajes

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

### Para el orden jerárquico de los componentes de MQTT va ser el siguiente:

 __Criticidad/tipo/unidadResidencial/residencia/dispositivo__

**Criticidad:** Las notificaciones pueden tener 3 niveles de criticidad: 

**- Alta:** Cuando es una emergencia (Batería baja, puerta abierta X tiempo,X intentos de clave incorrecta y apertura de puerta en intervalo de tiempo no permitido).

**-Media:** Cuando es un fallo(Red inalambrica interna caída, Internet del inmueble caído). 

**-Baja:** Cuando el dispositivo está en un estado normal(notificación de puerta abierta, notificación de puerta cerrada).

>Se decidió utilizar la criticidad como tópico de primer nivel para  minimizar el número de suscripciones que el cliente >tiene que hacer y así lograr optimizar el tiempo de respuesta de las mismas.


