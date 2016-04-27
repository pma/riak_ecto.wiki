Examples

## Order by

```elixir
q = from(
  auth in __MODULE__,
  order_by: [asc: auth.date_created],
  where: auth.user_id == ^user_id,
  select: auth,
)
```
## Pagination

```elixir
q = from(
  auth in __MODULE__,
  order_by: [asc: auth.date_created],
  where: auth.user_id == ^user_id,
  select: auth,
  limit: ^limit,
  offset: ^offset
)
```
