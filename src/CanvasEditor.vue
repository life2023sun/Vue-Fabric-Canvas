
<script setup>
import {
  onMounted,
  ref,
  getCurrentInstance,
  watch,
  onUnmounted,
  defineExpose,
  defineProps,
  defineEmits,
} from 'vue';

let fabric = null;
const emit = defineEmits(['contentChange']);
const canvasHistory = ref([]);
const resetcanvasHistory = (state) => {
  canvasHistory.value = state;
};
const pluscanvasHistory = (data) => {
  canvasHistory.value.push(data);
};
const clearCanvasHistory = () => {
  canvasHistory.value = [];
};

const props = defineProps({
  imgWidth: {
    type: Number,
    required: true,
  },
  imgHeight: {
    type: Number,
    required: true,
  },
});
const canvas = ref(null);
let fabricCanvas = null;
const currentIndex = ref(-1);

const setBrushColor = (e) => {
  if (!fabricCanvas) return;
  if (fabricCanvas.freeDrawingBrush) {
    fabricCanvas.freeDrawingBrush.color = e;
  }
  penColor.value = e;
  cursorColor.value = e;
  updateCursor(e, cursorSize.value);
};

const setBrushRange = (e) => {
  if (!fabricCanvas) return;
  e = Number(e);
  const width = e <= 0 ? penSize.value : e;
  if (fabricCanvas.freeDrawingBrush) {
    fabricCanvas.freeDrawingBrush.width = width;
  }
  penSize.value = width;
  cursorSize.value = width;
  updateCursor(cursorColor.value, width);
};
const setEraserRange = (e) => {
  if (!fabricCanvas) return;
  e = Number(e);
  const width = e <= 0 ? 1 : e;
  if (fabricCanvas.freeDrawingBrush) {
    fabricCanvas.freeDrawingBrush.width = width;
  }
  eraserSize.value = width;
  updateCursor(cursorColor.value, width);
};

onMounted(async () => {
  try {
    const fabricModule = await import('fabric');
    // 有时模块内部可能直接导出fabric对象，或作为named export存在
    fabric = fabricModule.fabric || fabricModule.default || fabricModule;
    if (fabric && fabric.Canvas) {
      initCanvas();
      document.addEventListener('keydown', handleKeyDown);
    } else {
      console.error('fabric 加载失败');
    }
  } catch (error) {
    console.error('加载 Fabric 失败:', error);
  }
});

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeyDown);
  if (fabricCanvas) {
    fabricCanvas.dispose();
  }
});

const cursorColor = ref('#ffffff');
const cursorSize = ref(5);
const penSize = ref(5);
const eraserSize = ref(20);
const penColor = ref('#ffffff');
const eraserColor = ref('#ffffff');

// 更新光标样式
const updateCursor = (color, size) => {
  if (!fabricCanvas) return;
  const cursor = document.createElement('div');
  cursor.style.width = size + 'px';
  cursor.style.height = size + 'px';
  cursor.style.borderRadius = '50%';
  cursor.style.border = `2px solid ${color}`;
  cursor.style.backgroundColor = color;
  cursor.style.opacity = '0.5';
  fabricCanvas.defaultCursor = `url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='${size}' height='${size}'%3E%3Ccircle cx='${size/2}' cy='${size/2}' r='${size/2-1}' fill='${color}' opacity='0.5'/%3E%3C/svg%3E") ${size/2} ${size/2}, crosshair`;
};

// 键盘快捷键处理
const handleKeyDown = (e) => {
  if ((e.ctrlKey || e.metaKey) && e.key === 'z' && !e.shiftKey) {
    e.preventDefault();
    undo();
  } else if ((e.ctrlKey || e.metaKey) && (e.key === 'y' || (e.key === 'z' && e.shiftKey))) {
    e.preventDefault();
    redo();
  }
};

// 清空画布
const clear = () => {
  if (fabricCanvas) {
    fabricCanvas.clear();
    clearCanvasHistory();
    currentIndex.value = -1;
    saveState();
  }
};

const changeBrushMode = (type) => {
  if (!fabricCanvas || !fabric) return;
  if (type === 'pen') {
    fabricCanvas.freeDrawingBrush = new fabric.PencilBrush(fabricCanvas);
    fabricCanvas.isDrawingMode = true;
    fabricCanvas.freeDrawingBrush.width = penSize.value;
    fabricCanvas.freeDrawingBrush.color = penColor.value;
    cursorColor.value = penColor.value;
    cursorSize.value = penSize.value;
    updateCursor(penColor.value, penSize.value);
  } else if (type === 'eraser') {
    // 若当前 fabric 版本不支持 EraserBrush，则回退为使用白色画笔模拟橡皮擦
    if (fabric.EraserBrush) {
      fabricCanvas.freeDrawingBrush = new fabric.EraserBrush(fabricCanvas);
    } else {
      fabricCanvas.freeDrawingBrush = new fabric.PencilBrush(fabricCanvas);
      fabricCanvas.freeDrawingBrush.color = '#ffffff';
    }
    fabricCanvas.isDrawingMode = true;
    fabricCanvas.freeDrawingBrush.width = eraserSize.value;
    cursorColor.value = '#ffffff';
    cursorSize.value = eraserSize.value;
    updateCursor('#ffffff', eraserSize.value);
  } else {
    fabricCanvas.isDrawingMode = false;
    fabricCanvas.defaultCursor = 'default';
  }
};

const initCanvas = () => {
  if (!fabric) {
    console.error('fabric 尚未加载');
    return;
  }
  fabricCanvas = new fabric.Canvas(canvas.value, {
    width: props.imgWidth,
    height: props.imgHeight,
    preserveObjectStacking: true,
    imageSmoothingEnabled: false,
  });
  if (fabricCanvas.setBackgroundColor) {
    fabricCanvas.setBackgroundColor('#ffffff', () => {
      fabricCanvas.renderAll();
    });
  }
  fabricCanvas.on('path:created', saveState);
  fabricCanvas.on('object:modified', saveState);
  saveState();
};

const saveState = () => {
  const jsonData = fabricCanvas.toJSON();
  if (currentIndex.value < canvasHistory.value.length - 1) {
    resetcanvasHistory(canvasHistory.value.slice(0, currentIndex.value + 1));
  }
  pluscanvasHistory(jsonData);
  currentIndex.value++;
  emit('contentChange', canvasHistory.value.length > 0);
};

const undo = () => {
  if (currentIndex.value > 0) {
    const state = canvasHistory.value[--currentIndex.value];
    if (state) {
      fabricCanvas.loadFromJSON(state, () => {
        setTimeout(() => {
          fabricCanvas.renderAll();
        }, 10);
      });
    }
  }
};

const redo = () => {
  if (currentIndex.value < canvasHistory.value.length - 1) {
    currentIndex.value++;
    const state = canvasHistory.value[currentIndex.value];
    if (state) {
      fabricCanvas.loadFromJSON(state, () => {
        setTimeout(() => {
          fabricCanvas.renderAll();
        }, 10);
      });
    }
  }
};

defineExpose({
  setBrushColor,
  setBrushRange,
  undo,
  redo,
  setEraserRange,
  changeBrushMode,
  clear,
  fabricCanvas,
});
</script>

<template>
  <div>
    <canvas ref="canvas" class="canvas_css"></canvas>
  </div>
</template>

<style scoped>
.canvas_css {
  border: 1px solid #ccc;
}
</style>
