# SPEC.md: RI (理)

## 1. Visión del Producto (El Negocio)

**Nombre del Proyecto:** RI (理 - _Ri_ / _Kotowari_)
**Significado:** La razón, el principio, la lógica subyacente o el orden natural de las cosas. Representa la estructura invisible y correcta de un sistema antes de que el ruido (código irrelevante) la ensucie.

**Objetivo Principal:** `RI` es un motor CLI y servidor MCP (Model Context Protocol) diseñado para extraer, validar y visualizar el contexto arquitectónico semántico de cualquier base de código. Su propósito es dual: proveer a los agentes de IA (como OpenCode) de un mapa estructural limpio para ahorrar tokens y mejorar la precisión, y ofrecer al desarrollador una representación visual inmediata de la arquitectura en su entorno de terminal.

**Capacidades Core:**

- **Agnóstico al Lenguaje:** Soporte universal mediante `tree-sitter` (JS, TS, Python, Go, Java, Rust, C#, etc.).
- **Optimización para IA:** Actúa como un "Minimizador de Contexto". Envía a OpenCode solo los contratos (Puertos) y estructuras (Adaptadores), omitiendo la lógica interna.
- **Validación de Arquitectura Limpia:** Detecta violaciones de dependencias (ej. Dominio importando Infraestructura).
- **TUI/ASCII Nativos:** Dibuja diagramas de arquitectura directamente en la consola sin romper la inmersión del entorno.

---

## 2. Stack Tecnológico & Herramientas

El proyecto se construirá en **Golang**, aprovechando su velocidad, manejo de concurrencia y capacidad de compilar en un binario estático único, ideal para flujos de trabajo basados en terminales rápidas y editores modales.

- **Lenguaje Core:** Go (Golang) >= 1.22
- **Motor de Parseo AST:** Bindings de Go para `tree-sitter` (ej. `go-tree-sitter`). Esto permite cargar gramáticas dinámicamente para cualquier lenguaje.
- **Motor TUI / Renderizado de Terminal:** Ecosistema Charmbracelet (`charmbracelet/bubbletea` para interactividad, `charmbracelet/lipgloss` para estilización ASCII/ANSI).
- **Estructura de Grafos:** `gonum/graph` (o una implementación propia ligera) para mapear el árbol de dependencias.
- **Integración IA:** Implementación nativa del estándar MCP (Model Context Protocol) sobre `stdio` para conexión directa y sin fricción (Plug & Play) con OpenCode y otros agentes locales.

---

## 3. Integración con Agentes de IA (OpenCode)

`RI` no es solo un CLI; expone herramientas explícitas para el agente a través del protocolo MCP.

**Herramientas MCP Expuestas:**

1. `ri_map_architecture`: Recibe un directorio y devuelve un JSON estructurado con los nodos (interfaces, clases, structs) y sus conexiones.
2. `ri_get_contracts`: Extrae exclusivamente los puertos/interfaces de un dominio específico.
3. `ri_check_boundaries`: Evalúa el código actual contra las reglas de Arquitectura Hexagonal/Clean Architecture y devuelve a la IA un reporte de infracciones para que el agente autocorrija su propuesta.

**Flujo de Ahorro de Tokens:**
Cuando le pides a OpenCode "Implementa la persistencia para el Usuario", OpenCode no lee los 15 archivos del módulo. Llama a `ri_get_contracts("user")`, recibe solo la interfaz abstracta con cero lógica, y genera el adaptador exacto usando una fracción de los tokens de entrada.

---

## 4. Arquitectura Interna del Proyecto (Estructura de Directorios)

Siguiendo el estándar de facto de Golang (`golang-standards/project-layout`) y aplicando principios de diseño propios:

```text
ri/
├── cmd/
│   ├── ri/                  # Punto de entrada del CLI.
│   └── ri-mcp/              # Punto de entrada del servidor MCP (para OpenCode).
├── internal/
│   ├── ast/                 # Envolturas de tree-sitter, carga de gramáticas por lenguaje (JS, Go, Py, etc.).
│   ├── domain/              # Entidades core de RI: Nodos, Grafos, Dependencias, Reglas.
│   ├── rules/               # Lógica de validación (El "Kotowari"): detecta violaciones de dependencias.
│   ├── mcp/                 # Servidor stdio y definición de tools para los Agentes IA.
│   └── tui/                 # Renderizado visual, Bubbletea models, constructores de ASCII/Mermaid.
├── grammars/                # (Opcional/Submódulos) Gramáticas pre-compiladas de tree-sitter.
├── pkg/
│   └── diagram/             # Exportador de grafos a texto plano/Mermaid (reutilizable por terceros).
├── go.mod
├── go.sum
└── README.md

```

---

## 5. Flujo de Ejecución (El Pipeline de RI)

1. **Ingesta (Input):** El usuario ejecuta `ri map ./src` o el agente IA invoca `ri_map_architecture`.
2. **Detección de Lenguaje:** `RI` identifica la extensión del archivo y carga la gramática de `tree-sitter` correspondiente.
3. **Extracción Semántica:** El AST ignora bucles, condiciones y valores asignados. Extrae exclusivamente:

- Definiciones de Tipos/Clases/Interfaces/Structs.
- Firmas de Métodos.
- Declaraciones de Importación/Inclusión.

1. **Construcción del Grafo:** Se mapean los nodos. Si el `UserService` de Java/Go importa el `UserRepository`, se crea una arista de dependencia.
2. **Evaluación (El filtro de RI):** Se aplican reglas heurísticas basadas en convenciones de nomenclatura (carpetas como `domain`, `core`, `infrastructure`) para asignar capas a los nodos y detectar anomalías.
3. **Salida (Output):**

- _Si es el humano (CLI):_ Renderiza un mapa ASCII/ANSI en la salida estándar (`stdout`), ideal para visualización rápida en la consola.
- _Si es el agente (MCP):_ Devuelve una estructura JSON minimizada, lista para integrarse al contexto del LLM sin saturar el límite de tokens.
