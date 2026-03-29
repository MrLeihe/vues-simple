---
name: creating-vue-component
description: Use when creating a new reusable Vue component - folder structure, TypeScript props, event passthrough, scoped styles, and documentation
disable-model-invocation: true
---

# Creating Vue Component

## Overview

每个可复用组件独立成文件夹，包含组件本体、导出入口和使用文档。基于本项目 Vue 3 + TypeScript + Vite 技术栈。

## Directory Structure

```
src/components/<ComponentName>/
├── <ComponentName>.vue   # 组件实现
├── index.ts              # 导出入口
└── README.md             # 使用文档
```

## Component Template

```vue
<template>
  <div v-bind="$attrs" :class="classes">
    <slot />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

// 1. 导出类型供外部使用
export type ComponentVariant = 'default' | 'primary'

export interface ComponentNameProps {
  variant?: ComponentVariant
  disabled?: boolean
}

// 2. 运行时 props 声明（兼容性更好）
const props = withDefaults(defineProps<ComponentNameProps>(), {
  variant: 'default',
  disabled: false,
})

// 3. 显式声明 emit，原生事件通过 $attrs 透传
const emit = defineEmits<{
  change: [value: string]
}>()

// 4. 用 computed 组合 class
const classes = computed(() => ({
  'comp': true,
  [`comp-${props.variant}`]: true,
  'comp-disabled': props.disabled,
}))
</script>

<style scoped>
.comp { /* base */ }
.comp-primary { /* variant */ }
.comp-disabled { opacity: 0.5; pointer-events: none; }
</style>
```

## index.ts

```ts
export { default as ComponentName } from './ComponentName.vue'
export type { ComponentNameProps, ComponentVariant } from './ComponentName.vue'
```

## Key Rules

| 规则 | 说明 |
|------|------|
| `v-bind="$attrs"` | 放在根元素上，原生属性和事件自动透传 |
| `defineProps<T>()` | 使用 TypeScript 泛型声明，同时 `export type` |
| `withDefaults` | 为所有 props 提供默认值 |
| `defineEmits<{}>` | 用具名元组声明参数类型 |
| `<style scoped>` | 样式隔离，class 命名用组件缩写前缀 |
| 单独 `index.ts` | 统一导出组件和类型，使用方 `import { X } from '@/components/X'` |

## Event Passthrough 说明

- **原生事件**（`@click`、`@mouseenter` 等）：直接通过 `v-bind="$attrs"` 透传，无需 emit
- **自定义语义事件**（`@change`、`@update:modelValue` 等）：用 `defineEmits` 显式声明

## README.md 必须包含

1. 组件简介
2. Props 表格（属性、类型、默认值、说明）
3. Events 表格
4. Slots 说明
5. 类型定义代码块
6. 使用示例（各种 prop 组合）

## Common Mistakes

| 错误 | 修正 |
|------|------|
| 忘记 `v-bind="$attrs"` | 导致原生事件失效，根元素必须加 |
| 类型只在组件内部，不 export | index.ts 无法重新导出，使用方无类型提示 |
| 所有事件都用 emit | 原生事件应走 $attrs，只有语义事件才 emit |
| class 没有前缀 | scoped 内也应加组件前缀防止全局污染 |
| 忘记写 README.md | 文件夹缺文档，其他人不知道如何使用 |
