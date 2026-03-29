<template>
  <button
    v-bind="$attrs"
    class="btn"
    :class="classes"
    :disabled="disabled || loading"
    @click="handleClick"
  >
    <span v-if="loading" class="btn-loading-icon">
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <circle cx="12" cy="12" r="10" fill="none" stroke-width="3" />
      </svg>
    </span>
    <slot />
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue'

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

const props = withDefaults(defineProps<ButtonProps>(), {
  type: 'default',
  size: 'medium',
  disabled: false,
  loading: false,
  block: false,
  plain: false,
  round: false,
})

const emit = defineEmits<{
  click: [event: MouseEvent]
}>()

const classes = computed(() => ({
  [`btn-${props.type}`]: true,
  [`btn-${props.size}`]: true,
  'btn-block': props.block,
  'btn-plain': props.plain,
  'btn-round': props.round,
  'btn-loading': props.loading,
  'btn-disabled': props.disabled,
}))

function handleClick(event: MouseEvent) {
  if (props.disabled || props.loading) return
  emit('click', event)
}
</script>

<style scoped>
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid transparent;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  line-height: 1;
  outline: none;
  transition: all 0.2s ease;
  white-space: nowrap;
  user-select: none;
}

/* sizes */
.btn-small  { padding: 5px 12px; font-size: 12px; }
.btn-medium { padding: 8px 16px; font-size: 14px; }
.btn-large  { padding: 11px 22px; font-size: 16px; }

/* block */
.btn-block { display: flex; width: 100%; }

/* round */
.btn-round { border-radius: 999px; }

/* default */
.btn-default { background: #fff; border-color: #d9d9d9; color: #333; }
.btn-default:hover:not(:disabled) { border-color: #4096ff; color: #4096ff; }

/* primary */
.btn-primary { background: #1677ff; border-color: #1677ff; color: #fff; }
.btn-primary:hover:not(:disabled) { background: #4096ff; border-color: #4096ff; }

/* secondary */
.btn-secondary { background: #f0f0f0; border-color: #f0f0f0; color: #333; }
.btn-secondary:hover:not(:disabled) { background: #e0e0e0; border-color: #e0e0e0; }

/* success */
.btn-success { background: #52c41a; border-color: #52c41a; color: #fff; }
.btn-success:hover:not(:disabled) { background: #73d13d; border-color: #73d13d; }

/* warning */
.btn-warning { background: #faad14; border-color: #faad14; color: #fff; }
.btn-warning:hover:not(:disabled) { background: #ffc53d; border-color: #ffc53d; }

/* danger */
.btn-danger { background: #ff4d4f; border-color: #ff4d4f; color: #fff; }
.btn-danger:hover:not(:disabled) { background: #ff7875; border-color: #ff7875; }

/* text */
.btn-text { background: transparent; border-color: transparent; color: #1677ff; padding-left: 4px; padding-right: 4px; }
.btn-text:hover:not(:disabled) { background: rgba(0, 0, 0, 0.06); }

/* plain variant */
.btn-plain.btn-primary { background: #e6f4ff; border-color: #91caff; color: #1677ff; }
.btn-plain.btn-success { background: #f6ffed; border-color: #b7eb8f; color: #52c41a; }
.btn-plain.btn-warning { background: #fffbe6; border-color: #ffe58f; color: #d48806; }
.btn-plain.btn-danger  { background: #fff2f0; border-color: #ffccc7; color: #ff4d4f; }

/* disabled */
.btn-disabled,
.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

/* loading */
.btn-loading { cursor: not-allowed; opacity: 0.8; }
.btn-loading-icon {
  display: inline-flex;
  width: 1em;
  height: 1em;
  animation: btn-spin 0.8s linear infinite;
}
.btn-loading-icon svg {
  width: 100%;
  height: 100%;
  stroke: currentColor;
}
.btn-loading-icon circle {
  stroke-dasharray: 40;
  stroke-dashoffset: 10;
}

@keyframes btn-spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}
</style>
