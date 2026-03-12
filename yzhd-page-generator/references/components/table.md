# Table Component

ProTable with columns, request, pagination, row selection, toolbar.

## Columns

```tsx
const columns: ProColumns<DataType>[] = [
  { title: "Name", dataIndex: "name" },
  { title: "Status", dataIndex: "status", valueType: "select", valueEnum: { 0: { text: "Off" }, 1: { text: "On" } } },
  { title: "Date", dataIndex: "date", valueType: "dateTime" },
  { title: "Actions", valueType: "option", render: (_, r) => [<a>Edit</a>, <a>Delete</a>] }
];
```

## Request

```tsx
request={async (params) => {
  const res = await getList(params);
  return { data: res.list, success: true, total: res.total };
}}
```
