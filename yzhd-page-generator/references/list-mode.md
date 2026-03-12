# List Page Mode

Complete list page template with ProTable:

```tsx
import { useRef } from "react";
import { ProTable } from "@yzhd/components";
import type { ProColumns, ActionType } from "@yzhd/components";

export default function ListPage() {
  const actionRef = useRef<ActionType>();

  const columns: ProColumns<DataType>[] = [
    { title: "ID", dataIndex: "id", width: 80 },
    { title: "Name", dataIndex: "name" },
    { title: "Status", dataIndex: "status", valueType: "select", valueEnum: { 0: { text: "Disabled" }, 1: { text: "Enabled" } } },
    { title: "Actions", valueType: "option", render: (_, r) => [<a onClick={() => edit(r)}>Edit</a>, <a onClick={() => del(r)}>Delete</a>] }
  ];

  return (
    <ProTable
      actionRef={actionRef}
      columns={columns}
      request={async (params) => ({ data: [], success: true, total: 0 })}
      rowKey="id"
      toolBarRender={() => [<Button type="primary">New</Button>]}
    />
  );
}
```
