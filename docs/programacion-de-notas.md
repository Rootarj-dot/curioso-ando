# Programación de notas

Cómo está resuelto en curioseandoando.com que una nota se publique sola a una
fecha y hora futuras, y qué hace falta para replicarlo en otro sitio.

## La idea, en una frase

**Programar no es un estado nuevo: es una nota publicada cuya fecha todavía no
ha llegado.** No hay cron, ni tarea programada, ni proceso que despierte a las
9:00 a cambiarle el estado a nada.

## 1. El esquema: dos columnas, no una

`drizzle/schema.ts`

```ts
status:      mysqlEnum("status", ["draft", "published"]).notNull().default("draft"),
publishedAt: timestamp("publishedAt"),   // admite NULL
```

| Columna | Qué responde |
|---|---|
| `status` | ¿La nota está lista para salir? |
| `publishedAt` | ¿Desde cuándo es visible? |

Las cuatro combinaciones posibles:

| `status` | `publishedAt` | Resultado |
|---|---|---|
| `draft` | lo que sea | Borrador. No se ve. |
| `published` | `NULL` | Visible ya. |
| `published` | en el pasado | Visible ya. |
| `published` | **en el futuro** | **Programada.** No se ve hasta que llegue la hora. |

Que `publishedAt` admita `NULL` importa: significa «sin fecha, visible desde
siempre». Es lo que permite migrar notas antiguas sin inventarles una fecha.

## 2. La regla, escrita una sola vez

`server/db.ts`

```ts
function publishedAtHasArrivedCondition() {
  return sql`(${articles.publishedAt} IS NULL OR ${articles.publishedAt} <= CURRENT_TIMESTAMP)`;
}

function publicArticleCondition() {
  return and(eq(articles.status, "published"), publishedAtHasArrivedCondition());
}
```

Y la misma regla en JavaScript, para los casos en que no hay una consulta SQL
que filtrar:

```ts
export function isArticleCurrentlyPublished(article) {
  if (article.status !== "published") return false;
  if (!article.publishedAt) return true;
  return new Date(article.publishedAt).getTime() <= Date.now();
}
```

**Las dos versiones son necesarias.** La de SQL filtra listas; la de JavaScript
decide sobre una nota suelta que ya tienes en la mano. Con solo la primera se te
escapa el acceso por URL directa.

## 3. Las cuatro puertas que hay que tapar

Aquí es donde falla la mayoría de las implementaciones. Filtrar la portada es la
parte fácil y la menos importante. Si la nota programada sigue siendo accesible
de cualquier otra forma, la programación es decorativa.

| Puerta | Cómo se tapa | Dónde |
|---|---|---|
| Listas (portada, categoría, destacada, relacionadas) | `publicArticleCondition()` en el `WHERE` | `server/db.ts` |
| **URL directa** | `isArticleCurrentlyPublished()` → `next()` → 404 | `server/seo.ts` |
| Sitemap | sale de `getPublishedArticles()`, hereda el filtro | `server/seo.ts` |
| Aviso a buscadores (IndexNow) | solo se dispara `if (isArticleCurrentlyPublished(...))` | `server/routers.ts` |

La última es sutil y conviene no saltársela: avisar a Bing de una URL que aún
devuelve 404 enseña al buscador que tu sitio anuncia páginas que no existen.

## 4. El panel

- Un `<input type="datetime-local">` enlazado al estado `publishedAt`.
- El botón de guardar **cambia de texto solo**: dice «Programar» en vez de
  «Publicar» cuando la fecha elegida es futura.
- La lista de notas pinta una insignia **«Programado»**, distinta de
  «Publicado» y de «Borrador».
- Si marcas publicado y dejas la fecha vacía, se rellena con la de ahora.

Lo de cambiar la etiqueta del botón parece cosmético y no lo es: es la única
señal que confirma que el sitio entendió que estás programando y no publicando.
Sin ella nadie se fía, y con razón.

## 5. Las dos trampas de zona horaria

### La del navegador

El `datetime-local` trabaja en hora local; la base guarda en UTC. Hay que
convertir en los dos sentidos:

```ts
// Base → campo del formulario
function toDatetimeLocalValue(value) {
  const date = new Date(value);
  if (Number.isNaN(date.getTime())) return "";
  const localDate = new Date(date.getTime() - date.getTimezoneOffset() * 60_000);
  return localDate.toISOString().slice(0, 16);
}

// Campo del formulario → base
function toIsoStringFromDatetimeLocal(value) {
  if (!value) return undefined;
  const date = new Date(value);
  return Number.isNaN(date.getTime()) ? undefined : date.toISOString();
}
```

Si te saltas la resta de `getTimezoneOffset()`, **la fecha se corre unas horas
cada vez que editas la nota, y el error se acumula**. Es el fallo más común y el
más difícil de detectar, porque al principio todo parece correcto: solo se nota
después de guardar la misma nota tres o cuatro veces.

### La del servidor de base de datos

`CURRENT_TIMESTAMP` lo resuelve MySQL, no Node. Si la base está en otra zona
horaria que tú, las notas aparecerán a deshora aunque el código sea correcto.

Para comprobarlo:

```sql
SELECT NOW(), UTC_TIMESTAMP(), @@session.time_zone, @@global.time_zone;
```

Si al replicarlo ves que publica con horas de desfase, mira esto **antes** que
el código.

## 6. Por qué no hay cron

Es la decisión de diseño que hace que esto no se rompa, y conviene entenderla
antes de copiar nada.

Lo intuitivo es montar una tarea que a cada hora busque notas cuya fecha ya
pasó y les cambie el estado a publicado. Eso introduce un punto de fallo que no
hace falta: si la tarea no corre, se ejecuta tarde, se ejecuta dos veces, o el
hosting compartido no te deja crearla, la programación deja de funcionar y
normalmente te enteras tarde.

Evaluando la condición **en cada consulta** no hay nada que pueda fallar. Si el
servidor estuvo apagado a la hora señalada, da igual: cuando vuelva, la nota ya
está dentro. El coste es una comparación por consulta, que con un índice sobre
`(status, publishedAt)` es gratis.

> Si vienes de WordPress y «no deja programar», el culpable suele ser justo
> esto: `wp-cron` no es un cron de verdad, se dispara con las visitas. En un
> sitio con poco tráfico las notas programadas salen tarde o no salen.

## 7. Lista de verificación para replicarlo

1. [ ] `publishedAt` existe, es de tipo fecha-hora y **admite NULL**.
2. [ ] La condición de visibilidad está escrita **una sola vez** y se importa
       donde haga falta.
3. [ ] Las listas la usan en el `WHERE`.
4. [ ] La URL directa de una nota programada devuelve **404**, no la nota.
5. [ ] El sitemap no la incluye.
6. [ ] No se avisa a ningún buscador hasta que la fecha llega.
7. [ ] El formulario convierte la zona horaria en los dos sentidos.
8. [ ] El botón y la lista distinguen «Programado» de «Publicado».
9. [ ] Hay un índice sobre `(status, publishedAt)`.

## 8. Cómo probarlo en dos minutos

1. Crea una nota, márcala como publicada y ponle la hora **dentro de 2 minutos**.
   El botón debe decir «Programar».
2. Comprueba las cuatro puertas, una por una:
   - no aparece en la portada ni en su categoría;
   - su URL directa devuelve **404**, no la nota;
   - no está en `/sitemap.xml`;
   - no se envió ningún aviso a buscadores.
3. Espera a que pase la hora y **recarga sin tocar nada más**. Debe aparecer
   sola en los cuatro sitios.
4. Vuelve a abrirla en el panel y guárdala sin cambiar nada, tres veces
   seguidas. **La hora debe seguir siendo exactamente la misma.** Si se mueve,
   tienes el fallo de zona horaria del punto 5.

El paso 4 es el que casi nadie hace y el que caza el error que más tarde duele.
