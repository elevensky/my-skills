# Detail Page Mode

```tsx
import { useState, useEffect } from "react";
import { ProDescriptions } from "@yzhd/components";

export default function DetailPage() {
  const [detail, setDetail] = useState(null);

  useEffect(() => {
    fetchDetail().then(setDetail);
  }, []);

  return (
    <ProDescriptions
      column={2}
      dataSource={detail}
      columns={[
        { title: "ID", dataIndex: "id" },
        { title: "Name", dataIndex: "name" },
        { title: "Status", dataIndex: "status", valueType: "select", valueEnum: { 0: { text: "Off" }, 1: { text: "On" } } },
      ]}
    />
  );
}
```
