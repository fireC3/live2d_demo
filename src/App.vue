<template>
  <div class="live2d-container">
    <div ref="canvasContainer" class="canvas-box"></div>
    <div class="control-panel">
      <h3>模型控制</h3>
      <div class="control-item">
        <label>张嘴大小:</label>
        <input type="range" v-model="mouthOpenY" min="0" max="1" step="0.01" />
        <span>{{ mouthOpenY }}</span>
      </div>
      <div class="control-item">
        <label>头部左右:</label>
        <input type="range" v-model="angleX" min="-30" max="30" step="1" />
        <span>{{ angleX }}</span>
      </div>
      <div class="control-item">
        <label>头部上下:</label>
        <input type="range" v-model="angleY" min="-30" max="30" step="1" />
        <span>{{ angleY }}</span>
      </div>
      <div class="control-item">
        <label>眼球 X:</label>
        <input type="range" v-model="eyeBallX" min="-1" max="1" step="0.1" />
        <span>{{ eyeBallX }}</span>
      </div>
      <div class="control-item">
        <button @click="changeExpression('f01')">表情 1</button>
        <button @click="changeExpression('f02')">表情 2</button>
        <button @click="tapBody">点击身体</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, onBeforeUnmount } from 'vue';
import * as PIXI from 'pixi.js';
// ✅ Live2DModel 从 cubism4 导入
import { Live2DModel } from 'pixi-live2d-display/cubism4';

const canvasContainer = ref(null);
const mouthOpenY = ref(0);
const angleX = ref(0);
const angleY = ref(0);
const eyeBallX = ref(0);

let app = null;
let model = null;

onMounted(async () => {
  // 检查 Cubism Core
  if (!window.Live2DCubismCore) {
    console.error('❌ Cubism Core 未加载！');
    return;
  }

  // 初始化 Pixi Application
  app = new PIXI.Application({
    width: 400,
    height: 600,
    backgroundAlpha: 0,
    autoStart: true
  });

  canvasContainer.value.appendChild(app.view);

  // ✅ 注册 Ticker（必须在加载模型之前）
  Live2DModel.registerTicker(PIXI.Ticker);

  try {
    model = await Live2DModel.from('/live2d_model/HoshinoAi/Hoshino_Ai.model3.json');
    app.stage.addChild(model);

    model.anchor.set(0.5, 0.5);
    model.x = app.screen.width / 2;
    model.y = app.screen.height / 2;

    const scale = Math.min(
      app.screen.width / model.width,
      app.screen.height / model.height
    );
    model.scale.set(scale * 0.9);

    model.interactive = true;
    model.on('pointertap', () => {
      tapBody();
    });
  } catch (error) {
    console.error('❌ 模型加载失败:', error);
  }
});

watch(mouthOpenY, (newVal) => {
  if (model) {
    model.internalModel.coreModel.setParameterValueById('ParamMouthOpenY', Number(newVal));
  }
});

watch(angleX, (newVal) => {
  if (model) {
    model.internalModel.coreModel.setParameterValueById('ParamAngleX', Number(newVal));
  }
});

watch(angleY, (newVal) => {
  if (model) {
    model.internalModel.coreModel.setParameterValueById('ParamAngleY', Number(newVal));
  }
});

watch(eyeBallX, (newVal) => {
  if (model) {
    model.internalModel.coreModel.setParameterValueById('ParamEyeBallX', Number(newVal));
  }
});

const changeExpression = (expressionName) => {
  if (model) {
    model.expression(expressionName);
  }
};

const tapBody = () => {
  if (model) {
    model.motion('TapBody');
  }
};

onBeforeUnmount(() => {
  if (app) {
    app.destroy(true);
  }
});
</script>

<style scoped>
.live2d-container {
  display: flex;
  border: 1px solid #eee;
  width: 600px;
  height: 600px;
}
.canvas-box {
  width: 400px;
  height: 600px;
  background-color: #f0f0f0;
}
.control-panel {
  flex: 1;
  padding: 20px;
  background: #fff;
}
.control-item {
  margin-bottom: 15px;
}
button {
  margin-right: 10px;
  padding: 5px 10px;
}
</style>