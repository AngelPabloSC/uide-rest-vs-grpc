# UIDE — REST vs gRPC: Contratos de pago

Tarea academica que compara contratos de servicio REST (OpenAPI 3.0) y gRPC
(Protocol Buffers) aplicados al procesamiento de pagos en una plataforma
de e-commerce.

**Autor:** Angel Sarango
**Universidad:** Universidad Internacional del Ecuador (UIDE)
**Materia:** Arquitectura e Integracion de Plataformas de TI
**Fecha:** 06/04/2026

## Archivos del contrato

| Archivo          | Descripcion                                      |
|------------------|--------------------------------------------------|
| `openapi.yaml`   | Contrato REST de la Pasarela de Pago (OpenAPI 3) |
| `payment.proto`  | Contrato gRPC equivalente (Protocol Buffers v3)  |

## Como compilar el .proto

    protoc --java_out=. payment.proto
    # o para Python:
    protoc --python_out=. payment.proto

## Como validar el OpenAPI

    npx @redocly/cli lint openapi.yaml

## Resumen del debate

| Criterio       | REST                       | gRPC                          |
|----------------|----------------------------|-------------------------------|
| Transporte     | HTTP/1.1                   | HTTP/2                        |
| Serializacion  | JSON (~300 B)              | Protobuf (~30 B)              |
| Mejor uso      | APIs publicas, navegador   | Microservicios internos       |

Conclusion: arquitectura hibrida — **gRPC** para la comunicacion interna
E-commerce <-> Pasarela, **REST** para integracion externa y navegador.
