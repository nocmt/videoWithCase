<script setup lang="ts">
import { computed, onBeforeUnmount, ref } from 'vue';

import desktopShell from './assets/images/new-model/computer.png';
import laptopShell from './assets/images/new-model/laptop.png';
import phoneShell from './assets/images/new-model/mobile.png';
import tabletShell from './assets/images/new-model/tablet.png';

type DeviceId = 'phone' | 'tablet' | 'laptop' | 'desktop';
type BackgroundMode = 'gradient' | 'image';

interface DeviceOption {
  id: DeviceId;
  name: string;
  hint: string;
  shell: string;
  width: number;
  video: {
    width: string;
    top: string;
    bottom: string;
    left: string;
    radius: string;
  };
}

interface PlatformPreset {
  id: string;
  name: string;
  size: string;
  width: number;
  height: number;
  tag: string;
}

interface GradientPreset {
  id: string;
  name: string;
  value: string;
}

const deviceOptions: DeviceOption[] = [
  {
    id: 'phone',
    name: '手机壳',
    hint: '适合竖屏内容、短视频封面和演示录屏。',
    shell: phoneShell,
    width: 188,
    video: {
      width: '90%',
      top: '2.35%',
      bottom: '1.2%',
      left: '50%',
      radius: '23px',
    },
  },
  {
    id: 'tablet',
    name: 'iPad 壳',
    hint: '适合展示平板内容或更宽的应用界面。',
    shell: tabletShell,
    width: 306,
    video: {
      width: '94.35%',
      top: '3.1%',
      bottom: '3.75%',
      left: '50%',
      radius: '12px',
    },
  },
  {
    id: 'laptop',
    name: '笔记本壳',
    hint: '适合产品页、轻办公工具和横屏内容。',
    shell: laptopShell,
    width: 468,
    video: {
      width: '79.2%',
      top: '2.35%',
      bottom: '12%',
      left: '50%',
      radius: '12px 12px 5px 5px',
    },
  },
  {
    id: 'desktop',
    name: '电脑显示器壳',
    hint: '适合桌面应用、官网和大屏演示。',
    shell: desktopShell,
    width: 508,
    video: {
      width: '96.9%',
      top: '2%',
      bottom: '29.45%',
      left: '50%',
      radius: '18px',
    },
  },
];

const platformPresets: PlatformPreset[] = [
  { id: 'xiaohongshu', name: '小红书图文/视频', size: '1080 × 1440', width: 1080, height: 1440, tag: '4:5' },
  { id: 'douyin', name: '抖音 / Reels / Shorts', size: '1080 × 1920', width: 1080, height: 1920, tag: '9:16' },
  { id: 'bilibili', name: 'B 站横屏', size: '1920 × 1080', width: 1920, height: 1080, tag: '16:9' },
  { id: 'weibo', name: '微博 / X 横图', size: '1600 × 900', width: 1600, height: 900, tag: '16:9' },
  { id: 'square', name: '通用方图', size: '1080 × 1080', width: 1080, height: 1080, tag: '1:1' },
];

const gradientPresets: GradientPreset[] = [
  { id: 'aurora', name: '极光雾面', value: 'linear-gradient(135deg, #f7f2ea 0%, #d9ebff 45%, #dff7e8 100%)' },
  { id: 'sunset', name: '落日奶油', value: 'linear-gradient(135deg, #fff1d8 0%, #ffd3c2 48%, #f0c9ff 100%)' },
  { id: 'midnight', name: '深海蓝调', value: 'linear-gradient(135deg, #162033 0%, #224a73 50%, #65a2c8 100%)' },
  { id: 'mint', name: '薄荷留白', value: 'linear-gradient(135deg, #f6fff6 0%, #d8ffe5 52%, #c8ecff 100%)' },
];

const selectedDevice = ref<DeviceId>('phone');
const selectedPlatform = ref(platformPresets[0].id);
const backgroundMode = ref<BackgroundMode>('gradient');
const selectedGradient = ref(gradientPresets[0].id);
const videoUrl = ref('');
const videoName = ref('');
const backgroundImageUrl = ref('');
const backgroundImageName = ref('');
const videoRef = ref<HTMLVideoElement | null>(null);
const isMuted = ref(true);
const isLooping = ref(true);
const showNativeControls = ref(true);

let videoObjectUrl = '';
let backgroundObjectUrl = '';

const currentDevice = computed(() => {
  return deviceOptions.find((item) => item.id === selectedDevice.value) ?? deviceOptions[0];
});

const currentPlatform = computed(() => {
  return platformPresets.find((item) => item.id === selectedPlatform.value) ?? platformPresets[0];
});

const currentGradient = computed(() => {
  return gradientPresets.find((item) => item.id === selectedGradient.value) ?? gradientPresets[0];
});

const stageStyle = computed(() => {
  const backgroundImage =
    backgroundMode.value === 'image' && backgroundImageUrl.value
      ? `linear-gradient(rgba(16, 18, 24, 0.08), rgba(16, 18, 24, 0.18)), url(${backgroundImageUrl.value})`
      : currentGradient.value.value;

  return {
    aspectRatio: `${currentPlatform.value.width} / ${currentPlatform.value.height}`,
    backgroundImage,
    backgroundSize: backgroundMode.value === 'image' && backgroundImageUrl.value ? 'cover' : 'auto',
    backgroundPosition: 'center',
  };
});

const deviceStyle = computed(() => {
  const offsetByPlatform: Record<string, string> = {
    square: 'translateY(-58px)',
    xiaohongshu: 'translateY(-42px)',
    douyin: 'translateY(-48px)',
    bilibili: 'translateY(-24px)',
    weibo: 'translateY(-24px)',
  };

  return {
    width: `${currentDevice.value.width}px`,
    transform: offsetByPlatform[currentPlatform.value.id] ?? 'translateY(-34px)',
  };
});

const videoMaskStyle = computed(() => ({
  width: currentDevice.value.video.width,
  top: currentDevice.value.video.top,
  bottom: currentDevice.value.video.bottom,
  left: currentDevice.value.video.left,
  borderRadius: currentDevice.value.video.radius,
}));

const openFilePicker = (targetId: string) => {
  const input = document.getElementById(targetId) as HTMLInputElement | null;
  input?.click();
};

const updateObjectUrl = (event: Event, type: 'video' | 'background') => {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];

  if (!file) {
    return;
  }

  const nextUrl = URL.createObjectURL(file);

  if (type === 'video') {
    if (videoObjectUrl) {
      URL.revokeObjectURL(videoObjectUrl);
    }

    videoObjectUrl = nextUrl;
    videoUrl.value = nextUrl;
    videoName.value = file.name;
    requestAnimationFrame(() => {
      videoRef.value?.load();
      void videoRef.value?.play().catch(() => undefined);
    });
  } else {
    if (backgroundObjectUrl) {
      URL.revokeObjectURL(backgroundObjectUrl);
    }

    backgroundObjectUrl = nextUrl;
    backgroundImageUrl.value = nextUrl;
    backgroundImageName.value = file.name;
    backgroundMode.value = 'image';
  }

  input.value = '';
};

const clearVideo = () => {
  if (videoObjectUrl) {
    URL.revokeObjectURL(videoObjectUrl);
  }

  videoObjectUrl = '';
  videoUrl.value = '';
  videoName.value = '';
};

const clearBackground = () => {
  if (backgroundObjectUrl) {
    URL.revokeObjectURL(backgroundObjectUrl);
  }

  backgroundObjectUrl = '';
  backgroundImageUrl.value = '';
  backgroundImageName.value = '';
  backgroundMode.value = 'gradient';
};

onBeforeUnmount(() => {
  clearVideo();
  clearBackground();
});
</script>

<template>
  <main class="workspace">
    <aside class="sidebar">
      <div class="brand">
        <p class="eyebrow">nocmt / local creator tool</p>
        <h1>视频带壳录屏工作台</h1>
        <p class="summary">
          设备、平台和背景都做成紧凑控制，首屏直接看到主要工作区，方便你在大屏上快速录屏。
        </p>
      </div>

      <details class="panel" open>
        <summary class="panel-title summary-toggle">
          <h2>视频素材</h2>
          <span>{{ videoName || '未加载' }}</span>
        </summary>
        <div class="panel-body">
          <div class="actions">
            <button type="button" class="primary" @click="openFilePicker('video-input')">选择视频</button>
            <button type="button" class="ghost" :disabled="!videoUrl" @click="clearVideo">清除</button>
          </div>
          <input id="video-input" class="hidden-input" type="file" accept="video/*" @change="updateObjectUrl($event, 'video')" />

          <div class="toggle-row">
            <label><input v-model="isMuted" type="checkbox" />静音</label>
            <label><input v-model="isLooping" type="checkbox" />循环</label>
            <label><input v-model="showNativeControls" type="checkbox" />控制条</label>
          </div>
        </div>
      </details>

      <details class="panel" open>
        <summary class="panel-title summary-toggle">
          <h2>设备壳</h2>
          <span>{{ currentDevice.name }}</span>
        </summary>
        <div class="panel-body">
          <label class="field">
            <span>设备类型</span>
            <select v-model="selectedDevice" class="select-input">
              <option v-for="device in deviceOptions" :key="device.id" :value="device.id">{{ device.name }}</option>
            </select>
          </label>
          <p class="helper">{{ currentDevice.hint }}</p>
        </div>
      </details>

      <details class="panel">
        <summary class="panel-title summary-toggle">
          <h2>平台尺寸</h2>
          <span>{{ currentPlatform.size }}</span>
        </summary>
        <div class="panel-body">
          <label class="field">
            <span>平台预设</span>
            <select v-model="selectedPlatform" class="select-input">
              <option v-for="platform in platformPresets" :key="platform.id" :value="platform.id">
                {{ platform.name }} · {{ platform.size }}
              </option>
            </select>
          </label>
          <div class="compact-meta">
            <span>{{ currentPlatform.name }}</span>
            <em>{{ currentPlatform.tag }}</em>
          </div>
        </div>
      </details>

      <details class="panel">
        <summary class="panel-title summary-toggle">
          <h2>舞台背景</h2>
          <span>{{ backgroundMode === 'image' && backgroundImageName ? backgroundImageName : currentGradient.name }}</span>
        </summary>
        <div class="panel-body">
          <div class="tab-row">
            <button type="button" class="tab" :class="{ active: backgroundMode === 'gradient' }" @click="backgroundMode = 'gradient'">
              渐变
            </button>
            <button type="button" class="tab" :class="{ active: backgroundMode === 'image' }" @click="backgroundMode = 'image'">
              背景图
            </button>
          </div>

          <div v-if="backgroundMode === 'gradient'">
            <label class="field">
              <span>渐变方案</span>
              <select v-model="selectedGradient" class="select-input">
                <option v-for="gradient in gradientPresets" :key="gradient.id" :value="gradient.id">{{ gradient.name }}</option>
              </select>
            </label>
            <div class="gradient-preview" :style="{ backgroundImage: currentGradient.value }"></div>
          </div>

          <div v-else class="background-picker">
            <div class="actions">
              <button type="button" class="primary" @click="openFilePicker('background-input')">选择背景</button>
              <button type="button" class="ghost" :disabled="!backgroundImageUrl" @click="clearBackground">移除</button>
            </div>
            <input
              id="background-input"
              class="hidden-input"
              type="file"
              accept="image/*"
              @change="updateObjectUrl($event, 'background')"
            />
            <p class="helper">舞台标签已经移到背景外，录屏不会被一起录进去。</p>
          </div>
        </div>
      </details>
    </aside>

    <section class="stage-panel">
      <div class="stage-header">
        <div>
          <p>录屏参考尺寸</p>
          <h2>{{ currentPlatform.name }}</h2>
        </div>
        <div class="stage-header-right">
          <div class="stage-meta">
            <span>{{ currentPlatform.tag }}</span>
            <span>{{ currentDevice.name }}</span>
            <span>{{ videoName || '等待载入视频' }}</span>
          </div>
          <div class="size-badge">{{ currentPlatform.size }}</div>
        </div>
      </div>

      <div class="stage-shell">
        <div class="stage" :style="stageStyle">
          <div class="floating-device" :style="deviceStyle">
            <img class="device-image" :src="currentDevice.shell" :alt="currentDevice.name" />
            <div class="video-mask" :style="videoMaskStyle">
              <video
                ref="videoRef"
                class="device-video"
                :src="videoUrl || undefined"
                :muted="isMuted"
                :loop="isLooping"
                :controls="showNativeControls"
                playsinline
                autoplay
              ></video>

              <div v-if="!videoUrl" class="empty-state">
                <strong>把本地视频放进来</strong>
                <span>选择视频后，这里会自动播放。</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<style lang="less">
:root {
  color-scheme: light;
  font-family: 'SF Pro Display', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
  color: #18212f;
  background: #eef2f7;
}

* {
  box-sizing: border-box;
}

html,
body,
#app {
  height: 100%;
  overflow: hidden;
}

body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(119, 196, 255, 0.24), transparent 28%),
    radial-gradient(circle at bottom right, rgba(255, 201, 153, 0.28), transparent 32%),
    #eef2f7;
}

button,
input,
select {
  font: inherit;
}

button {
  border: 0;
}

.workspace {
  display: grid;
  grid-template-columns: 278px minmax(0, 1fr);
  height: 100vh;
}

.sidebar {
  padding: 12px;
  background: rgba(248, 250, 253, 0.9);
  border-right: 1px solid rgba(24, 33, 47, 0.08);
  backdrop-filter: blur(18px);
  overflow: hidden;
}

.brand {
  margin-bottom: 8px;

  .eyebrow {
    margin: 0 0 6px;
    font-size: 10px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: #667085;
  }

  h1 {
    margin: 0;
    font-size: 17px;
    line-height: 1.15;
  }

  .summary {
    margin: 6px 0 0;
    font-size: 11px;
    line-height: 1.45;
    color: #566273;
  }
}

.panel {
  margin-top: 8px;
  padding: 10px 11px;
  background: rgba(255, 255, 255, 0.92);
  border: 1px solid rgba(24, 33, 47, 0.08);
  border-radius: 15px;
  box-shadow: 0 10px 24px rgba(24, 33, 47, 0.05);
}

.summary-toggle {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  cursor: pointer;
  list-style: none;
}

.summary-toggle::-webkit-details-marker {
  display: none;
}

.summary-toggle::after {
  content: '▾';
  font-size: 10px;
  color: #718096;
}

details:not([open]) .summary-toggle::after {
  content: '▸';
}

.panel-title {
  h2 {
    margin: 0;
    font-size: 13px;
  }

  span {
    font-size: 10px;
    color: #677487;
  }
}

.panel-body {
  margin-top: 10px;
}

.actions,
.toggle-row,
.tab-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.primary,
.ghost,
.tab {
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
}

.primary,
.ghost {
  padding: 8px 10px;
  border-radius: 11px;
  font-weight: 600;
  font-size: 12px;
}

.primary {
  color: #fff;
  background: linear-gradient(135deg, #222b38 0%, #4976b7 100%);
  box-shadow: 0 10px 24px rgba(48, 82, 132, 0.24);
}

.ghost {
  color: #314155;
  background: #edf2f7;
}

.primary:disabled,
.ghost:disabled {
  cursor: not-allowed;
  opacity: 0.45;
  transform: none;
  box-shadow: none;
}

.hidden-input {
  display: none;
}

.toggle-row {
  margin-top: 8px;

  label {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 8px;
    border-radius: 10px;
    background: #f6f8fb;
    color: #516072;
    font-size: 11px;
  }

  input {
    accent-color: #3d6db1;
  }
}

.field {
  display: grid;
  gap: 6px;

  span {
    font-size: 11px;
    color: #607083;
  }
}

.select-input {
  width: 100%;
  padding: 9px 10px;
  border: 1px solid rgba(49, 65, 85, 0.12);
  border-radius: 12px;
  background: #f7f9fc;
  color: #1f2937;
  font-size: 12px;
  outline: none;
}

.compact-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-top: 8px;
  padding: 8px 10px;
  border-radius: 12px;
  background: #f7f9fc;

  span,
  em {
    font-size: 11px;
    color: #5d6b7c;
    font-style: normal;
  }
}

.tab {
  flex: 1;
  min-width: 0;
  padding: 8px 10px;
  border-radius: 999px;
  background: #edf1f6;
  color: #556476;
  font-size: 12px;

  &.active {
    color: #fff;
    background: #243042;
  }
}

.gradient-preview {
  width: 100%;
  height: 48px;
  margin-top: 8px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.72);
}

.helper {
  margin: 6px 0 0;
  color: #677487;
  font-size: 11px;
  line-height: 1.45;
}

.stage-panel {
  display: flex;
  flex-direction: column;
  padding: 12px 16px 22px;
  overflow: hidden;
}

.stage-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 8px;

  p {
    margin: 0 0 3px;
    font-size: 11px;
    color: #667488;
  }

  h2 {
    margin: 0;
    font-size: 16px;
  }
}

.stage-header-right {
  display: grid;
  justify-items: end;
  gap: 8px;
}

.stage-meta {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 6px;

  span {
    padding: 6px 9px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.86);
    backdrop-filter: blur(10px);
    color: #273345;
    font-size: 11px;
    border: 1px solid rgba(24, 33, 47, 0.08);
  }
}

.size-badge {
  padding: 8px 10px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.86);
  border: 1px solid rgba(25, 34, 48, 0.08);
  color: #324154;
  font-weight: 600;
  font-size: 12px;
  box-shadow: 0 8px 24px rgba(36, 48, 66, 0.06);
}

.stage-shell {
  flex: 1;
  min-height: 0;
  display: grid;
  place-items: start center;
  padding: 0 6px 50px;
}

.stage {
  position: relative;
  width: min(100%, 760px);
  max-height: calc(100vh - 116px);
  border-radius: 28px;
  overflow: hidden;
  box-shadow: 0 28px 70px rgba(23, 31, 44, 0.16);
  isolation: isolate;

  &::before {
    content: '';
    position: absolute;
    inset: 0;
    border: 1px solid rgba(255, 255, 255, 0.32);
    border-radius: inherit;
    pointer-events: none;
  }

  &::after {
    content: '';
    position: absolute;
    inset: 16px;
    border-radius: 18px;
    border: 1px dashed rgba(255, 255, 255, 0.48);
    pointer-events: none;
  }
}

.floating-device {
  position: absolute;
  inset: 0;
  margin: auto;
  height: fit-content;
  line-height: 0;
  filter: drop-shadow(0 30px 48px rgba(20, 27, 39, 0.26));
}

.device-image {
  display: block;
  width: 100%;
  height: auto;
}

.video-mask {
  position: absolute;
  transform: translateX(-50%);
  overflow: hidden;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0)),
    #0a0d12;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.05);
}

.device-video,
.empty-state {
  width: 100%;
  height: 100%;
}

.device-video {
  display: block;
  object-fit: cover;
  background: #0a0d12;
}

.empty-state {
  display: grid;
  place-items: center;
  padding: 24px;
  text-align: center;
  color: rgba(255, 255, 255, 0.84);

  strong {
    display: block;
    margin-bottom: 8px;
    font-size: 16px;
  }

  span {
    display: block;
    max-width: 220px;
    line-height: 1.55;
    font-size: 12px;
    color: rgba(255, 255, 255, 0.64);
  }
}

@media (max-width: 1180px) {
  html,
  body,
  #app {
    overflow: auto;
  }

  .workspace {
    grid-template-columns: 1fr;
    height: auto;
  }

  .sidebar {
    overflow: auto;
    border-right: 0;
    border-bottom: 1px solid rgba(24, 33, 47, 0.08);
  }

  .stage-panel {
    min-height: 100vh;
  }
}

@media (max-width: 720px) {
  .sidebar,
  .stage-panel {
    padding: 12px;
  }

  .stage-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .stage-header-right,
  .stage-meta {
    justify-items: start;
    justify-content: flex-start;
  }

  .stage {
    width: 100%;
    border-radius: 22px;
  }

  .stage::after {
    inset: 12px;
    border-radius: 14px;
  }

  .floating-device {
    width: min(76%, 360px) !important;
  }
}
</style>
