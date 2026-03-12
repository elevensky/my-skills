# Form Component

ProForm with ProFormText, ProFormSelect, ProFormDatePicker, ProFormSwitch.

## Basic

```tsx
<ProForm
  onFinish={async (values) => await submit(values)}
>
  <ProFormText name="name" label="Name" rules={[{ required: true }]} />
</ProForm>
```

## Components

- ProFormText - text input
- ProFormTextArea - multiline
- ProFormSelect - dropdown
- ProFormDatePicker - date
- ProFormSwitch - toggle
