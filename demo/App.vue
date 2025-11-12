<template>
  <div class="demo-container">
    <h1>Vue Fabric Canvas 组件测试</h1>
    
    <div class="controls">
      <div class="control-group">
        <label>画笔模式：</label>
        <button @click="changeMode('pen')" :class="{ active: mode === 'pen' }">画笔</button>
        <button @click="changeMode('eraser')" :class="{ active: mode === 'eraser' }">橡皮擦</button>
        <button @click="changeMode('select')" :class="{ active: mode === 'select' }">选择</button>
      </div>
      
      <div class="control-group" v-if="mode === 'pen'">
        <label>画笔颜色：</label>
        <input type="color" v-model="penColor" @input="updatePenColor" />
        <label>画笔大小：</label>
        <input type="range" min="1" max="50" v-model.number="penSize" @input="updatePenSize" />
        <span>{{ penSize }}px</span>
      </div>
      
      <div class="control-group" v-if="mode === 'eraser'">
        <label>橡皮擦大小：</label>
        <input type="range" min="1" max="100" v-model.number="eraserSize" @input="updateEraserSize" />
        <span>{{ eraserSize }}px</span>
      </div>
      
      <div class="control-group">
        <button @click="handleUndo" :disabled="!hasContent">撤销</button>
        <button @click="handleRedo" :disabled="!hasContent">重做</button>
        <button @click="handleClear">清空</button>
      </div>
    </div>
    
    <CanvasEditor
      ref="canvasRef"
      :imgWidth="800"
      :imgHeight="600"
      @contentChange="handleContentChange"
    />
    
    <div class="status">
      <p>状态：{{ hasContent ? '画布有内容' : '画布为空' }}</p>
      <p>提示：使用画笔或橡皮擦在画布上绘制，支持撤销和重做操作</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CanvasEditor from '../src/CanvasEditor.vue'

const canvasRef = ref(null)
const mode = ref('pen')
const penColor = ref('#000000')
const penSize = ref(5)
const eraserSize = ref(20)
const hasContent = ref(false)

const changeMode = (type) => {
  mode.value = type
  if (canvasRef.value) {
    canvasRef.value.changeBrushMode(type)
  }
}

const updatePenColor = (e) => {
  penColor.value = e.target.value
  if (canvasRef.value) {
    canvasRef.value.setBrushColor(penColor.value)
  }
}

const updatePenSize = () => {
  if (canvasRef.value) {
    canvasRef.value.setBrushRange(penSize.value)
  }
}

const updateEraserSize = () => {
  if (canvasRef.value) {
    canvasRef.value.setEraserRange(eraserSize.value)
  }
}

const handleUndo = () => {
  if (canvasRef.value) {
    canvasRef.value.undo()
  }
}

const handleRedo = () => {
  if (canvasRef.value) {
    canvasRef.value.redo()
  }
}

const handleClear = () => {
  if (canvasRef.value) {
    canvasRef.value.clear()
    hasContent.value = false
  }
}

const handleContentChange = (hasContentValue) => {
  hasContent.value = hasContentValue
}

// 初始化画笔模式
import { onMounted } from 'vue'
onMounted(() => {
  if (canvasRef.value) {
    canvasRef.value.changeBrushMode('pen')
    canvasRef.value.setBrushColor(penColor.value)
    canvasRef.value.setBrushRange(penSize.value)
  }
})
</script>

<style scoped>
button.active {
  background: #28a745;
}

button.active:hover {
  background: #218838;
}
</style>

