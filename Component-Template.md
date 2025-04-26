**Below you will find a template that can be used for any new components made**

# ComponentName

## Overview
> A short description of what the component does and where it's used.

Example:  
`<Button>` is a reusable UI component for clickable actions across the platform.

---

## Props

| Name | Type | Required | Default | Description |
| :--- | :--- | :------: | :------ | :---------- |
| `propName` | `type` | yes / no | `defaultValue` | Brief description of the prop. |

Example:

| Name | Type | Required | Default | Description |
| --- | --- | :---: | --- | --- |
| `label` | `string` | yes | — | Text displayed inside the button. |
| `onClick` | `function` | yes | — | Callback when the button is clicked. |
| `variant` | `string` | no | `"primary"` | Visual style of the button. |

---

## Usage

```jsx
import { ComponentName } from "@/components/ComponentName";

export default function Example() {
  return <ComponentName propName="value" />;
}```
