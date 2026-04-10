<template>
  <div
    class=""
  >
    <div class="bg-black">
      <div class="cube-container">
        <div class="cube">
          <div class="face front"></div>
          <div class="face back"></div>
          <div class="face right"></div>
          <div class="face left"></div>
          <div class="face top"></div>
          <div class="face bottom"></div>
        </div>
      </div>

      <div class="sphere-container">
        <div class="sphere">
          <div class="sphere-core"></div>
          <div class="ring ring-1"></div>
          <div class="ring ring-2"></div>
          <div class="ring ring-3"></div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.cube-container {
  width: 200px;
  height: 200px;
  perspective: 800px; /* 必備：啟動 3D 空間感 */
  margin: 100px auto;
}

.cube {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d; /* 必備：讓子元素在 3D 空間活動 */
  animation: rotate 10s infinite linear; /* 讓它自動轉動 */
}

.face {
  position: absolute;
  width: 200px;
  height: 200px;
  color: rgb(21, 153, 214);
  font-size: 1.125em;
  text-align: center;
  line-height: 200px;
  background: transparent;
  opacity: 0.9;
  border: 2px solid;
  border-image: linear-gradient(
    90deg,
    rgba(14, 8, 110, 1) 0%,
    rgba(15, 15, 167, 1) 26%,
    rgba(20, 45, 255, 1) 85%
  );
  box-shadow: 0 0 100px rgba(8, 178, 245, 0.61);
}

/* 各個面的定位 */
.front {
  transform: translateZ(100px);
  background-color: #0093e9;
  background-image: linear-gradient(160deg, #0093e9 0%, #80d0c7 100%);
}

.back {
  transform: rotateY(180deg) translateZ(100px);
  background-color: #0093e9;
  background-image: linear-gradient(160deg, #0093e9 0%, #80d0c7 100%);
}

.right {
  transform: rotateY(90deg) translateZ(100px);
  background-color: #0093e9;
  background-image: linear-gradient(160deg, #0093e9 0%, #80d0c7 100%);
}

.left {
  transform: rotateY(-90deg) translateZ(100px);
  background-color: #0093e9;
  background-image: linear-gradient(160deg, #0093e9 0%, #80d0c7 100%);
}

.top {
  transform: rotateX(90deg) translateZ(100px);
  background-color: #0093e9;
  background-image: linear-gradient(160deg, #0093e9 0%, #80d0c7 100%);
}

.bottom {
  transform: rotateX(-90deg) translateZ(100px);
  background-color: #0093e9;
  background-image: linear-gradient(160deg, #0093e9 0%, #80d0c7 100%);
}

@keyframes rotate {
  0% {
    transform: rotateX(0) rotateY(0) rotateZ(0);
  }
  100% {
    transform: rotateX(360deg) rotateY(360deg) rotateZ(360deg);
  }
}

/* 滑鼠移上去時暫停，方便觀察細節 */
.cube-container:hover .cube {
  animation-play-state: paused;
}

/* --- 背景與容器 --- */

.sphere-container {
  width: 250px;
  height: 250px;
  perspective: 1000px;
}

.sphere {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  animation: rotateSphere 20s infinite linear;
}

/* --- 核心發光球體 (偽 3D 玻璃質感) --- */
.sphere-core {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  /* 核心漸層：外部深色到內部亮色，模擬球體受光 */
  background: radial-gradient(
    circle at 30% 30%,
    rgba(0, 242, 254, 0.8) 0%,
    rgba(79, 172, 254, 0.4) 40%,
    rgba(0, 0, 0, 0) 80%
  );
  box-shadow:
    inset -10px -10px 50px rgba(0, 0, 0, 0.5),
    0 0 60px rgba(0, 242, 254, 0.4);
  /* 讓球體永遠面向使用者（非 3D 旋轉，僅作為底色） */
  transform: translateZ(0px);
}

/* --- 科技環 (真正的 3D 結構) --- */
.ring {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 2px solid rgba(0, 242, 254, 0.8);
  box-shadow: 0 0 15px rgba(0, 242, 254, 0.6);
  background: transparent;
  pointer-events: none;
}

/* 讓三個環以不同角度交錯 */
.ring-1 {
  transform: rotateY(0deg);
}
.ring-2 {
  transform: rotateY(60deg);
}
.ring-3 {
  transform: rotateX(60deg);
}

/* --- 旋轉動畫 --- */
@keyframes rotateSphere {
  0% {
    transform: rotateX(0deg) rotateY(0deg);
  }
  100% {
    transform: rotateX(360deg) rotateY(720deg);
  }
}

/* --- 增加流光效果 --- */
/* .ring::after {
  content: "";
  position: absolute;
  top: -5px;
  left: 50%;
  width: 10px;
  height: 10px;
  background: #fff;
  border-radius: 50%;
  box-shadow:
    0 0 20px #00f2fe,
    0 0 40px #00f2fe;
} */
</style>
