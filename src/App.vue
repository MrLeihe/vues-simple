<template>
  <div class="demo-page">
    <h1>Button 组件演示</h1>

    <!-- 按钮类型 -->
    <section>
      <h2>按钮类型</h2>
      <div class="row">
        <Button>默认</Button>
        <Button type="primary">主要</Button>
        <Button type="secondary">次要</Button>
        <Button type="success">成功</Button>
        <Button type="warning">警告</Button>
        <Button type="danger">危险</Button>
        <Button type="text">文字</Button>
      </div>
    </section>

    <!-- 朴素按钮 -->
    <section>
      <h2>朴素按钮</h2>
      <div class="row">
        <Button type="primary" plain>主要</Button>
        <Button type="success" plain>成功</Button>
        <Button type="warning" plain>警告</Button>
        <Button type="danger" plain>危险</Button>
      </div>
    </section>

    <!-- 圆角按钮 -->
    <section>
      <h2>圆角按钮</h2>
      <div class="row">
        <Button round>默认</Button>
        <Button type="primary" round>主要</Button>
        <Button type="success" round>成功</Button>
        <Button type="warning" round>警告</Button>
        <Button type="danger" round>危险</Button>
      </div>
    </section>

    <!-- 按钮尺寸 -->
    <section>
      <h2>按钮尺寸</h2>
      <div class="row align-center">
        <Button type="primary" size="large">大号</Button>
        <Button type="primary" size="medium">中号</Button>
        <Button type="primary" size="small">小号</Button>
      </div>
    </section>

    <!-- 禁用状态 -->
    <section>
      <h2>禁用状态</h2>
      <div class="row">
        <Button disabled>默认</Button>
        <Button type="primary" disabled>主要</Button>
        <Button type="success" disabled>成功</Button>
        <Button type="danger" disabled>危险</Button>
        <Button type="primary" plain disabled>朴素</Button>
      </div>
    </section>

    <!-- 加载状态 -->
    <section>
      <h2>加载状态</h2>
      <div class="row">
        <Button loading>加载中</Button>
        <Button type="primary" loading>提交中</Button>
        <Button type="success" loading>处理中</Button>
        <Button type="primary" loading round>圆角加载</Button>
      </div>
    </section>

    <!-- 块级按钮 -->
    <section>
      <h2>块级按钮</h2>
      <div class="block-demo">
        <Button type="primary" block>块级主要按钮</Button>
        <Button block style="margin-top: 8px">块级默认按钮</Button>
      </div>
    </section>

    <!-- 事件透传 -->
    <section>
      <h2>事件透传</h2>
      <div class="row">
        <Button type="primary" @click="handleClick" title="我是 title 属性（原生透传）">
          点击我（已点击 {{ clickCount }} 次）
        </Button>
        <Button type="danger" @dblclick="handleDblClick">
          双击我（已双击 {{ dblClickCount }} 次）
        </Button>
        <Button type="secondary" @mouseenter="handleEnter" @mouseleave="handleLeave">
          {{ hovering ? '鼠标悬停中...' : '悬停我' }}
        </Button>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Button } from './components/Button'

const clickCount = ref(0)
const dblClickCount = ref(0)
const hovering = ref(false)

function handleClick() {
  clickCount.value++
}

function handleDblClick() {
  dblClickCount.value++
}

function handleEnter() {
  hovering.value = true
}

function handleLeave() {
  hovering.value = false
}
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: #f5f5f5;
  color: #333;
}

.demo-page {
  max-width: 800px;
  margin: 40px auto;
  padding: 0 24px 60px;
}

h1 {
  font-size: 28px;
  margin-bottom: 32px;
  color: #111;
}

section {
  background: #fff;
  border-radius: 8px;
  padding: 24px;
  margin-bottom: 16px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.06);
}

h2 {
  font-size: 14px;
  color: #999;
  margin-bottom: 16px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.row.align-center {
  align-items: center;
}

.block-demo {
  max-width: 320px;
}
</style>
