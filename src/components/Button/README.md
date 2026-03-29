# Button 按钮组件

通用按钮组件，支持多种类型、尺寸、状态配置，并完整透传原生事件。

## 基本用法

```vue
<script setup>
import { Button } from '@/components/Button'
</script>

<template>
  <Button>默认按钮</Button>
  <Button type="primary">主要按钮</Button>
  <Button type="danger">危险按钮</Button>
</template>
```

## Props

| 属性       | 类型                                                                 | 默认值      | 说明                   |
| ---------- | -------------------------------------------------------------------- | ----------- | ---------------------- |
| `type`     | `'default' \| 'primary' \| 'secondary' \| 'success' \| 'warning' \| 'danger' \| 'text'` | `'default'` | 按钮类型               |
| `size`     | `'small' \| 'medium' \| 'large'`                                     | `'medium'`  | 按钮尺寸               |
| `disabled` | `boolean`                                                            | `false`     | 是否禁用               |
| `loading`  | `boolean`                                                            | `false`     | 是否显示加载状态       |
| `block`    | `boolean`                                                            | `false`     | 是否撑满父容器宽度     |
| `plain`    | `boolean`                                                            | `false`     | 是否为朴素（镂空）样式 |
| `round`    | `boolean`                                                            | `false`     | 是否为圆角胶囊按钮     |

## Events

| 事件名  | 回调参数            | 说明                               |
| ------- | ------------------- | ---------------------------------- |
| `click` | `(e: MouseEvent)` | 点击按钮时触发，禁用/加载中不触发  |

> 组件设置了 `inheritAttrs` 默认行为，原生 HTML 属性（如 `id`、`class`、`style` 及其他原生事件）会自动透传到根 `<button>` 元素。

## Slots

| 名称      | 说明     |
| --------- | -------- |
| `default` | 按钮内容 |

## 类型定义

```ts
export type ButtonType = 'default' | 'primary' | 'secondary' | 'success' | 'warning' | 'danger' | 'text'
export type ButtonSize = 'small' | 'medium' | 'large'

export interface ButtonProps {
  type?: ButtonType
  size?: ButtonSize
  disabled?: boolean
  loading?: boolean
  block?: boolean
  plain?: boolean
  round?: boolean
}
```

## 示例

### 按类型

```vue
<Button type="default">默认</Button>
<Button type="primary">主要</Button>
<Button type="secondary">次要</Button>
<Button type="success">成功</Button>
<Button type="warning">警告</Button>
<Button type="danger">危险</Button>
<Button type="text">文字</Button>
```

### 按尺寸

```vue
<Button size="small">小</Button>
<Button size="medium">中</Button>
<Button size="large">大</Button>
```

### 朴素 / 圆角 / 块级

```vue
<Button type="primary" plain>朴素按钮</Button>
<Button type="primary" round>圆角按钮</Button>
<Button type="primary" block>块级按钮</Button>
```

### 状态

```vue
<Button disabled>禁用</Button>
<Button loading>加载中</Button>
```

### 事件

```vue
<Button type="primary" @click="handleClick">点击我</Button>
```
