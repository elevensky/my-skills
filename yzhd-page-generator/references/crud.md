# CRUD Template

## API

```tsx
export async function getList(params) { return request("/api/list", { params }); }
export async function getItem(id) { return request(`/api/${id}`); }
export async function create(data) { return request("/api/create", { method: "POST", data }); }
export async function update(data) { return request("/api/update", { method: "POST", data }); }
export async function deleteItem(id) { return request(`/api/${id}`, { method: "DELETE" }); }
```

## List Page

See list-mode.md

## Form Page

See form-mode.md

## Detail Page

See detail-mode.md
