# Proyecto 3: API REST y servicio SOAP

## Qué hace

Ofrece el sistema de cuenta corriente de dos formas:

- **API REST** con ASP.NET Web API, que responde en JSON.
- **Servicio SOAP** con ASMX, que responde en XML y consulta el saldo de una cuenta.

Los dos usan la capa `Compartido/CuentaCorriente.Datos` y la base de datos del proyecto 2.

## Rutas de la API REST

| Verbo | Ruta | Qué hace | Respuestas |
|-------|------|----------|------------|
| GET | `/api/cuentas` | Lista las cuentas | 200 |
| GET | `/api/cuentas/{id}` | Devuelve una cuenta | 200, 404 |
| POST | `/api/cuentas` | Crea una cuenta | 201, 400 |
| POST | `/api/cuentas/{id}/movimientos` | Registra un depósito o retiro | 201, 400, 404 |
| PUT | `/api/cuentas/{id}` | Cambia el titular | 200, 400, 404 |
| DELETE | `/api/cuentas/{id}` | Desactiva la cuenta, no la borra | 204, 404 |

Un retiro mayor al saldo devuelve 400 con el mensaje "Saldo insuficiente.".

## Servicio SOAP

- Dirección: `/SaldoService.asmx`
- Contrato: `/SaldoService.asmx?WSDL`
- Operación: `ConsultarSaldo(idCuenta)`
- Si la cuenta no existe, responde con un `soap:Fault`.

## Estructura

| Archivo | Contenido |
|---------|-----------|
| `Controllers/CuentasController.cs` | Rutas de la API REST |
| `SaldoService.asmx.cs` | Servicio SOAP |
| `Models/Pedidos.cs` | Datos que recibe la API |
| `App_Start/WebApiConfig.cs` | Configuración de Web API |
| `postman/` | Colección con las pruebas |

## Cómo ejecutarlo

1. Ejecuta antes los scripts de `02-BaseDatos` (1, 2, 3 y 6).
2. Abre `CuentaCorriente.Api.csproj` en Visual Studio.
3. Revisa la cadena de conexión `CuentaCorriente` en `Web.config`.
4. Presiona **F5**.

## Probarlo en Postman

1. Importa `postman/CuentaCorriente.postman_collection.json`.
2. Cambia la variable `baseUrl` por la dirección que abra Visual Studio.
3. Ejecuta las peticiones. Incluyen casos correctos y casos de error.

![Prueba en Postman](../docs/postman.png)

## Conceptos practicados

Verbos HTTP, códigos de estado, servicios sin estado, estructura de un mensaje SOAP, WSDL y diferencias entre REST y SOAP.
