# Pruebas Funcionales Manuales — Sprint 1

Diseño de **38 casos de prueba** asociados a HUs y criterios de aceptación (Dado/Cuando/Entonces).

## Inventario

Ver tabla completa en el repo:

[https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/README.md](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/README.md)

| HU | Issue | CP |
|---|---:|---|
| Registro tenant | #1 | [CP-HU-01](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-01.md) |
| Login | #2 | [CP-HU-02](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-02.md) |
| RBAC | #3 | [CP-HU-03](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-03.md) |
| Marca blanca | #4 | [CP-HU-04](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-04.md) |
| Auditoría | #5 | [CP-HU-05](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-05.md) |
| Health + CI | #6 | [CP-HU-06](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-06.md) |
| Leads CRUD | #7 | [CP-HU-07](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-07.md) |
| Pipeline | #8 | [CP-HU-08](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-08.md) |
| Tareas | #9 | [CP-HU-09](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-09.md) |
| Filtros | #11 | [CP-HU-11](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-11.md) |
| Asignación | #12 | [CP-HU-12](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/CP-HU-12.md) |

## Ejecución y errores

- Log: [EXECUTION-LOG.md](https://github.com/Jeronimo0228/travel-OS/blob/main/documentation/sprint-1/functional-tests/EXECUTION-LOG.md)
- Bugs: Issues con label `type:bug` enlazando HU + CP
- **Estado actual:** CP diseñados; ejecución cuando cada rol entregue la HU

## Conexión HU → CP → Bug

```
HU (Issue) → AC Gherkin → CP-XX-NN → (si falla) Bug Issue
```
