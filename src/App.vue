<template>
  <div class="container">
    <div class="left">111</div>
    <Divider direction="x" :minSize="10" :style="dividerStyle" @resizeEnd="handleResizeEnd" />
    <div class="right">
      <div class="top">222</div>
      <Divider direction="y" :minSize="10" :style="dividerStyle" @resizeEnd="handleResizeEnd" />
      <div class="bottom">333</div>
    </div>
  </div>
</template>

<script setup>
import Divider from './components/Dvider.vue'

// 自定义样式配置
const dividerStyle = {
  color: 'rgb(170,173,180)',
  highlightColor: '#60a5fa',
  containerWidth: 0.625,
  lineWidth: 0.125,
  hoverLineWidth: 0.2
}

const handleResizeEnd = (event) => {
  console.log('Resize event:', event)
}
</script>

<style scoped>
.container {
  width: 100vw;
  height: 100vh;
  display: flex;
  padding: 1rem;
  background-color: rgb(220, 220, 220);
}

.left {
  background-color: white;
  flex: 1;
}

.right {
  flex: 1;
  display: flex;
  flex-direction: column;

  .top {
    flex: 1;
    background-color: white;
  }

  .bottom {
    flex: 1;
    background-color: white;
  }
}
</style>
