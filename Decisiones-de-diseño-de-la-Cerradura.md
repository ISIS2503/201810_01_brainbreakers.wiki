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



