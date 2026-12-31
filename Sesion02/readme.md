# Workflows del curso

Versión provisional 02.00. Sustituye a la 01.00 y coincide con la carta descriptiva 27-2 v2.

**Qué cambió**

- **Problema nuevo:** ya no se resuelve en el aula. Es responsabilidad del alumno y se entrega en la segunda sesión de la semana siguiente.
- **Código de clase:** es el entregable de la primera sesión de cada semana. Lo escriben y comparten docente y alumnos.
- **Defensa oral:** se quitó.
- **Aplicaciones Móviles:** el mapa pasa de 24 a 28 sesiones.

La **sesión A** es la primera de cada semana y la **sesión B** es la segunda.

**Colores de los diagramas 1 y 2**

- **Morado:** misión, visión y valores
- **Naranja:** lo hace el docente
- **Azul:** lo hace el alumno
- **Gris:** lo hacen juntos
- **Amarillo:** entregable de la sesión A
- **Verde:** examen, en el aula y sin IA

## 1. Workflow general, para todas las clases

```mermaid
flowchart TB
    INI(["Inicio del curso"]):::fin
    U1["Primera sesión del curso<br/>Misión, visión y valores<br/>de la Universidad<br/>Encuadre, fechas de examen<br/>y entregas<br/>Sin examen"]:::uni

    subgraph PREP["PREPARAR LA SEMANA"]
        direction LR
        P1["Planear<br/>2 sesiones y su examen<br/>Docente"]:::doc
        P2["Crear<br/>Práctica, teoría, guía y examen<br/>Docente"]:::doc
        P3["Probar<br/>Práctica y examen, con reloj<br/>Docente"]:::doc
        P4["Publicar<br/>Todo menos el examen<br/>Docente"]:::doc
    end

    subgraph SEM["IMPARTIR LA SEMANA"]
        direction LR
        A["Sesión A<br/>Teoría y práctica<br/>Entregable: código de clase"]:::alu
        B["Sesión B<br/>Teoría y práctica<br/>Se recibe el problema anterior"]:::alu
        EX["Examen semanal, 30 min<br/>Al final de la sesión B<br/>En el aula y sin IA"]:::val
        PN["Problema nuevo<br/>Fuera de clase, individual<br/>Se entrega en la próxima sesión B"]:::alu
    end

    subgraph AJ["AJUSTAR"]
        direction LR
        R1["Calificar y ubicar<br/>lo más fallado<br/>Docente"]:::doc
        R2["Corregir materiales y<br/>preparar el repaso<br/>Docente"]:::doc
    end

    R3{"¿Queda otra<br/>semana?"}:::dec

    FIN(["Fin del curso"]):::fin

    INI --> U1 --> PREP --> SEM --> AJ
    P1 --> P2 --> P3 --> P4
    A --> B --> EX --> PN
    R1 --> R2
    AJ --> R3
    R3 -- "Sí" --> PREP
    R3 -- "No" --> FIN
    class PREP,SEM,AJ grupo

    classDef doc fill:#FFE3C2,stroke:#A65300,color:#1F1F1F
    classDef alu fill:#DCE9FF,stroke:#1F5FBF,color:#1F1F1F
    classDef amb fill:#ECECEC,stroke:#555555,color:#1F1F1F
    classDef val fill:#D8F2DD,stroke:#1E7A37,color:#1F1F1F,stroke-width:3px
    classDef uni fill:#EADFF7,stroke:#6B3FA0,color:#1F1F1F
    classDef fin fill:#1F1F1F,stroke:#1F1F1F,color:#FFFFFF
    classDef dec fill:#FFFFFF,stroke:#555555,color:#1F1F1F
    classDef grupo fill:#FAFAFA,stroke:#888888,color:#1F1F1F
```

1. **Planear.** Definir el problema de la semana, 2 o 3 conceptos nuevos por sesión y qué debe demostrar el alumno.
2. **Crear.** Primero la práctica; después la teoría, la guía docente, el examen en dos versiones y el problema nuevo.
3. **Probar.** Hacer la práctica y resolver el examen con reloj.
4. **Publicar.** Compartir práctica y teoría. El examen y el problema nuevo se guardan hasta la sesión B.
5. **Impartir.** Sesión A con código de clase y sesión B con examen al final.
6. **Ajustar.** Lo más fallado en el examen se repasa al abrir la siguiente sesión A.

## 2. Qué pasa en cada tipo de sesión

Los tiempos son una propuesta para clases de 120 minutos. En la semana 1, la sesión inicial ocupa el lugar de la sesión A; el ciclo completo empieza en la semana 2.

```mermaid
flowchart TB
    subgraph S1["SESIÓN 1 DEL CURSO"]
        direction LR
        U1["Bienvenida, 10 min<br/>Docente y alumnos"]:::amb
        U2["Misión, visión y valores<br/>de la Universidad, 30 min<br/>Docente"]:::uni
        U3["Los valores en esta materia, 20 min<br/>Casos: honestidad y uso de IA<br/>Docente y alumnos"]:::uni
        U4["Encuadre, 30 min<br/>Evaluación, fechas de<br/>examen y entregas<br/>Docente"]:::doc
        U5["Preparar herramientas, 20 min<br/>Instalar y comprobar<br/>Alumno"]:::alu
        U6["Acuerdos y dudas, 10 min<br/>Docente y alumnos"]:::amb
    end

    subgraph SA["SESIÓN A: SIN QUIZ"]
        direction LR
        A1["Abrir, 10 min<br/>Repaso de lo más fallado<br/>Docente"]:::doc
        A2["Bloques, 60 min<br/>Explicar, predecir,<br/>practicar y comprobar<br/>Docente y alumnos"]:::amb
        A3["Probar, 10 min<br/>Datos válidos y no válidos<br/>Alumno"]:::alu
        A4["Depurar, 20 min<br/>Sin IA<br/>Alumno"]:::alu
        A5["Compartir, 20 min<br/>Código y causa de cada error<br/>Docente y alumnos"]:::amb
        A6["Entregable: código<br/>escrito y compartido<br/>Docente y alumnos"]:::ent
    end

    subgraph SB["SESIÓN B: CON EXAMEN"]
        direction LR
        B1["Abrir, 10 min<br/>Enlace con la sesión A<br/>Docente"]:::doc
        B2["Bloques, 50 min<br/>Explicar, predecir,<br/>practicar y comprobar<br/>Docente y alumnos"]:::amb
        B3["Probar, 15 min<br/>Datos válidos y no válidos<br/>Alumno"]:::alu
        B4["Resumir, 10 min<br/>Docente y alumnos"]:::amb
        subgraph EX["EXAMEN, 30 MIN"]
            direction TB
            E1["Opción múltiple<br/>15 min, situaciones"]:::val
            E2["Seguimiento a mano<br/>15 min, qué hace<br/>o dónde falla"]:::val
        end
        B5["Explicar el problema<br/>nuevo, 5 min<br/>Docente"]:::doc
    end

    subgraph DE["DESPUÉS DE CLASE"]
        direction LR
        D1["Resolver el problema nuevo<br/>Se entrega en la próxima<br/>sesión B<br/>Alumno, individual"]:::alu
        D2["Calificar el examen<br/>Docente"]:::doc
        D3["Preparar el repaso de<br/>lo más fallado<br/>Docente"]:::doc
        D4(["Sesión A de la<br/>siguiente semana"]):::fin
    end

    S1 --> SA --> SB --> DE
    U1 --> U2 --> U3 --> U4 --> U5 --> U6
    A1 --> A2 --> A3 --> A4 --> A5 --> A6
    B1 --> B2 --> B3 --> B4 --> EX
    EX --> B5
    E1 --> E2
    D1 --> D2 --> D3 --> D4
    class S1,SA,SB,EX,DE grupo

    classDef ent fill:#FFF3B0,stroke:#8A6D00,color:#1F1F1F
    classDef doc fill:#FFE3C2,stroke:#A65300,color:#1F1F1F
    classDef alu fill:#DCE9FF,stroke:#1F5FBF,color:#1F1F1F
    classDef amb fill:#ECECEC,stroke:#555555,color:#1F1F1F
    classDef val fill:#D8F2DD,stroke:#1E7A37,color:#1F1F1F,stroke-width:3px
    classDef uni fill:#EADFF7,stroke:#6B3FA0,color:#1F1F1F
    classDef fin fill:#1F1F1F,stroke:#1F1F1F,color:#FFFFFF
    classDef dec fill:#FFFFFF,stroke:#555555,color:#1F1F1F
    classDef grupo fill:#FAFAFA,stroke:#888888,color:#1F1F1F
```

**Sesión 1 del curso.** Usar el texto oficial de la Universidad para la misión, la visión y los valores.

**Evaluación de la semana**

| Parte | Dónde | En programación | En otras clases |
|---|---|---|---|
| Opción múltiple, 15 min | En el aula | Situaciones, no definiciones | Situaciones, no definiciones |
| Seguimiento a mano, 15 min | En el aula | Qué muestra o qué línea falla | Analizar un caso y encontrar el error |
| Problema nuevo | Fuera de clase, individual | Ampliar o modificar la app | Resolver un caso y justificar |

En las semanas de examen bimestral o final no hay examen semanal.

**Calificación en Aplicaciones Móviles**

| Concepto | Peso |
|---|---|
| Examen bimestral | 20% |
| Promedio de los exámenes semanales, semanas 1 a 6 | 20% |
| Examen final | 25% |
| Promedio de los exámenes semanales, desde la semana 8 | 12.5% |
| Proyecto final | 12.5% |
| Participación: entrega de prácticas, una cada dos sesiones | 10% |
| **Total** | **100%** |

## 3. Aplicaciones Móviles: las 28 sesiones

- **Amarillo:** estás aquí
- **Azul:** apps del curso
- **Naranja:** exámenes y cierre
- **Verde:** logro de la fase
- **✎:** examen semanal al final de esa sesión. Son 11: S2, S4, S6, S8, S10, S12, S16, S18, S20, S22 y S24

```mermaid
flowchart TB
    INICIO(["Inicio del curso<br/>✎ = examen semanal"]):::fin

    subgraph P1["FASE 1: BASES"]
        direction LR
        S1["Conocer la Universidad<br/>S1: misión, visión, valores y encuadre"]:::aqui
        S2["Caja rápida<br/>S2: val y var, tipos, datos que faltan ✎<br/>S3: funciones, View Binding"]:::app
        S4["Calculadora<br/>S4: when, operadores y eventos ✎"]:::app
        L1[/"Ya puedo: leer datos sin que la app se cierre"/]:::logro
    end

    subgraph P2["FASE 2: LÓGICA"]
        direction LR
        S5["Lista de compras<br/>S5: CheckBox y cantidades<br/>S6: listas, for y total ✎"]:::app
        S7["Cotizador<br/>S7: Spinner y adaptador<br/>S8: mapa de precios ✎"]:::app
        S9["Cajero automático<br/>S9: login, menú e Intent<br/>S10: Bundle, depósito y retiro ✎<br/>S11: ciclo de vida y preferencias"]:::app
        S12["Examen bimestral<br/>S12: repaso ✎<br/>S13: examen, 2 de marzo"]:::exa
        L2[/"Ya puedo: tomar decisiones y conectar pantallas"/]:::logro
    end

    subgraph P3["FASE 3: DATOS"]
        direction LR
        S14["Registro de estudiantes<br/>S14: revisión, clases y objetos<br/>S15: data class y listas"]:::app
        S16["Alumnos con SQLite<br/>S16: guardar y consultar ✎<br/>S17: RecyclerView<br/>S18: editar y eliminar ✎"]:::app
        S19["Agregar contacto<br/>S19: permisos y foto<br/>S20: archivos ✎<br/>S21: ubicación y mapa"]:::app
        L3[/"Ya puedo: guardar, mostrar y cambiar información"/]:::logro
    end

    subgraph P4["FASE 4: INTEGRACIÓN"]
        direction LR
        S22["Consulta web<br/>S22: REST y JSON ✎<br/>S23: corrutinas y errores de red"]:::app
        S24["Internet de las Cosas<br/>S24: control simulado ✎"]:::app
        S25["Music Player<br/>S25: de Java a Kotlin y repaso"]:::app
        S26["Cierre<br/>S26: examen final, 23 de abril<br/>S27: revisión<br/>S28: proyecto final"]:::exa
        L4[/"Ya puedo: construir, depurar y explicar una app"/]:::logro
    end

    INICIO --> P1 --> P2 --> P3 --> P4
    S1 --> S2 --> S4 --> L1
    S5 --> S7 --> S9 --> S12 --> L2
    S14 --> S16 --> S19 --> L3
    S22 --> S24 --> S25 --> S26 --> L4

    classDef app fill:#DCE9FF,stroke:#1F5FBF,color:#1F1F1F
    classDef aqui fill:#FFF3B0,stroke:#8A6D00,color:#1F1F1F,stroke-width:4px
    classDef exa fill:#FFE3C2,stroke:#A65300,color:#1F1F1F
    classDef logro fill:#D8F2DD,stroke:#1E7A37,color:#1F1F1F
    classDef fin fill:#1F1F1F,stroke:#1F1F1F,color:#FFFFFF
    classDef grupo fill:#FAFAFA,stroke:#888888,color:#1F1F1F
    class P1,P2,P3,P4 grupo
```

Para mover el recuadro amarillo, cambiar `:::aqui` por `:::app` en la app terminada y `:::app` por `:::aqui` en la nueva.

*Material creado con Claude con supervisión y revisión del docente.*
