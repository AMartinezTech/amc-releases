# Canales

Manifiestos firmados que consulta AMC ERP para saber qué versión instalar.

| Canal | Para quién |
|---|---|
| `internal` | Pruebas de AMartinezTech |
| `pilot` | Clientes piloto, reciben las versiones primero |
| `stable` | Todos los clientes |

Cada canal tiene `<canal>.json` y `<canal>.json.sig`. Se generan con `AMC.Publisher` y no se
editan a mano: cualquier cambio invalida la firma.
