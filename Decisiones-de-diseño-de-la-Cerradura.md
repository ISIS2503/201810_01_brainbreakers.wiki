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

```json
{
  numeroCasa: "",
  horaEnvio: "",
  estado: "",
  elementoFisico: ""
}
```
#### El mensaje que se envía cuando la puerta se intenta abrir a una hora no permitida

```json
{
  numeroCasa: "",
  horaEnvio: "",
  elementoFisico: ""
}
```
