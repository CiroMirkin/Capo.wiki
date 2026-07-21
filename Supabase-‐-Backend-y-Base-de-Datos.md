
Estructura de la Base de Datos.

<img width="816" height="450" alt="Captura desde 2025-12-18 21-25-13" src="https://github.com/user-attachments/assets/5bba1316-fae2-4adb-bfc3-d2e1ca241796" />

```SQL
CREATE TABLE public.boards (
  id uuid NOT NULL DEFAULT uuid_generate_v4(),
  created_at timestamp with time zone DEFAULT now(),
  name text NOT NULL DEFAULT 'Boar'::text,
  task_list_in_each_column jsonb NOT NULL DEFAULT '{}'::jsonb,
  user_id uuid NOT NULL DEFAULT auth.uid(),
  CONSTRAINT boards_pkey PRIMARY KEY (id),
  CONSTRAINT boards_user_id_fkey FOREIGN KEY (user_id) REFERENCES auth.users(id)
);

CREATE TABLE public.board_accessories (
  id uuid NOT NULL,
  reminders jsonb,
  notes text NOT NULL DEFAULT ''::text CHECK (length(notes) <= 10000),
  actual_tag_group jsonb,
  usage_history jsonb DEFAULT '[]'::jsonb,
  CONSTRAINT board_accessories_pkey PRIMARY KEY (id),
  CONSTRAINT board_accessories_id_fkey FOREIGN KEY (id) REFERENCES public.boards(id)
);

CREATE TABLE public.archive (
  id bigint GENERATED ALWAYS AS IDENTITY NOT NULL,
  task_list jsonb DEFAULT '[]'::jsonb,
  notes jsonb NOT NULL DEFAULT '{"archive": []}'::jsonb,
  board_id uuid,
  CONSTRAINT archive_pkey PRIMARY KEY (id),
  CONSTRAINT archive_board_id_fkey FOREIGN KEY (board_id) REFERENCES public.boards(id)
);
```

## Políticas RLS

Para la tabla `boards` las cuatro políticas siguen la misma estructura. 

```SQL
alter policy "Los usuarios pueden crear sus propios tableros"
on "public"."boards"
to public
using (
 (auth.uid() = user_id)
);
```

Y para las tablas `archive` y `board_accessories` se hace una validación relacionada a la tabla `boards`:

```sql
alter policy "Los usuarios pueden crear su propio archivo"
on "public"."archive"
to authenticated
using (
  (EXISTS ( SELECT 1
   FROM boards
   WHERE ((boards.id = archive.board_id) AND (boards.user_id = auth.uid()))))
);
```