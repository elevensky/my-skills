# Form Page Mode

Complete form page template:

```tsx
import { useState, useEffect } from "react";
import { ProForm, ProFormText, ProFormSelect } from "@yzhd/components";

export default function FormPage() {
  const [initialValues, setInitialValues] = useState({});

  useEffect(() => {
    // Load detail data for edit mode
  }, []);

  return (
    <ProForm
      initialValues={initialValues}
      onFinish={async (values) => {
        await saveData(values);
      }}
    >
      <ProFormText name="name" label="Name" rules={[{ required: true }]} />
      <ProFormSelect name="type" label="Type" options={[{ label: "A", value: "1" }]} />
    </ProForm>
  );
}
```
