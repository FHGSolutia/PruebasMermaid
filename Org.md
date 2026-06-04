```mermaid
graph TD
A[GISS Responsable del contrato Dirección, supervisión y validación]
B[Coordinador técnico del adjudicatario saliente Interlocutor principal del Plan de Devolución]
C[Responsables funcionales]
D[Responsables técnicos / aplicaciones]
E[Soporte documental y control de entregables]
F[Proveedor entrante / receptor del servicio]
A --> B
B --> C
B --> D
B --> E
C --> F
D --> F
E --> F
G[Escalado operativo]
H[Escalado de planificación, alcance o riesgo]
I[Resolución de aspectos de transición]
C -.-> G
D -.-> G
E -.-> G
G --> B
B --> H
H --> A
A --> I
B --> I
F --> I
