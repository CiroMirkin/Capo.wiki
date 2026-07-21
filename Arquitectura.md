
## Estructura general

```
└── 📁 Boar
    └── 📁src
    └── 📁i18next
    └── 📁lib
    └── 📁modules
        └── 📁board
        └── 📁columnList
        └── 📁LanguageToggle
        └── 📁notes
        └── 📁taskList
        └── 📁Theme
    └── 📁pages
    └── 📁sharedByModules
    └── 📁ui
        └── 📁atoms
        └── 📁molecules
        └── 📁organisms
    ├── App.css
    ├── App.tsx
    ├── ErrorBoundary.tsx
    ├── index.css
    ├── main.tsx
    ├── Router.tsx
    ├── SessionProvider.tsx
    ├── store.ts
    └── vite-env.d.ts
```

## Contexto

```mermaid
flowchart LR
    A[Usuario] -->|usa| B[Boar SPA]
    B -->|lee/escribe| C[(Supabase<br/>PostgreSQL + Auth)]
    B -.->|fallback offline| D[(localStorage)]
```

| Elemento | Rol |
|----------|-----|
| **Usuario** | Gestiona tareas, notas y tableros |
| **Boar SPA** | React + Vite + TypeScript. Con o sin backend |
| **Supabase** | Auth (email/GitHub) + PostgreSQL (3 tablas) |
| **localStorage** | Persistencia offline cuando no hay Supabase |


## Contenedores — Base de Datos

```sql
-- Tablero: nombre + columnas con tareas (jsonb)
boards (id uuid PK, name, task_list_in_each_column jsonb, user_id FK->auth.users)

-- Accesorios 1:1 con boards
board_accessories (id uuid PK FK->boards, notes text, reminders jsonb, actual_tag_group jsonb, usage_history jsonb)

-- Archivo 1:1 con boards
archive (id bigint PK, task_list jsonb, notes jsonb, board_id uuid FK->boards)
```

## Componentes — Mapa de Módulos

Cada módulo es autocontenido: componente principal + hooks + modelo + repositorio (interfaz + impl Supabase + localStorage) + use cases (funciones puras con tests) + estado global (Zustand, opcional).

```
src/
├── modules/
│   ├── board/                           # Nombre del tablero + onboarding
│   ├── Dashboard/                       # Multi-tablero: listar, crear, eliminar
│   ├── TaskBoard/                       # NÚCLEO: columnas, tareas, tags, archive, reminders
│   │   ├── Columns/                     # Gestión de columnas Kanban
│   │   ├── taskList/                    # CRUD de tareas, move, archive, tags
│   │   │   ├── Tags/                    # Grupos de etiquetas por tablero
│   │   │   └── ArchivedTasks/           # Archivo + retorno + PDF
│   │   ├── Reminder/                    # Recordatorio según columna
│   │   ├── ListView.tsx / TableView.tsx
│   │   └── repository/                  # taskListInEachColumnRepository
│   ├── notes/                           # Notas del tablero (rich text Tiptap)
│   │   └── LibraryOfArchiveNotes/       # Notas archivadas
│   ├── UsageHistory/                    # Time tracking por sesiones de actividad
│   ├── Theme/                           # Tema claro/oscuro/sistema
│   ├── TypeOfView/                      # Alternancia LIST | BOARD | NOTE-LIST
│   └── LanguageToggle/                  # i18n ES/EN
│
├── auth/                                # Sesión Supabase + creación de board por omisión
├── pages/                               # 9 rutas (ver Router.tsx)
├── ui/                                  # Design system atómico: atoms → molecules → organisms
│   └── organisms/                       # Header, MinimalTiptapEditor (rich text), BlankTask
├── common/                              # Errores, hooks transversales, utilidades
└── lib/                                 # Cliente Supabase (null si no hay credenciales → offline)
```

## Código — Patrones Clave

### Repositorio dual (online/offline)

```mermaid
flowchart LR
    A[Componente] --> B[Hook TanStack Query]
    B --> C[Repository Interface]
    C --> D[SupabaseRepository<br/>con sesión]
    C --> E[LocalStorageRepository<br/>sin sesión]
```

Toda la app funciona igual con o sin Supabase cambiando solo la implementación del repositorio.

### Casos de uso (Use Cases)

Lógica de negocio en funciones puras sin dependencias externas, con tests unitarios:
`addTask.ts`, `moveTask.ts`, `deleteTask.ts`, `archiveTask.ts`, `changeBoardName.ts`, `updateDailyUsageRecord.ts`, etc.

### Flujo de inicio / Montaje

```mermaid
flowchart TD
    A[main.tsx] --> B[SessionProvider]
    B --> C[QueryClientProvider]
    C --> D[App]
    D --> E[useSaveTimeTracking<br/>Time tracking global]
    D --> F[useUserPreffedLanguage<br/>i18n]
    D --> G[ThemeProvider]
    G --> H[Router]
    H --> I[ErrorBoundary]
    I --> J[Page]
    J --> K[Header]
    J --> L[Módulo funcional]
```
