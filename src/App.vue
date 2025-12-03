<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue';
import Spline from '@splinetool/vue-spline';

// --- 1. Loading 终端逻辑 ---
const isLoading = ref(true); 
const terminalLogs = ref(["> INITIALIZING SYSTEM..."]);
const bootLogs = [
  "Loading Core Modules...",
  "Verifying User Identity...",
  "Connecting to Neural Network...",
  "Allocating Memory Blocks...",
  "Compiling Assets...",
  "Bypassing Security Protocol...",
  "System Optimization: 100%",
  "> ACCESS GRANTED."
];

const runTerminal = async () => {
  for (const log of bootLogs) {
    if (!isLoading.value) break; 
    await new Promise(r => setTimeout(r, 100 + Math.random() * 200)); 
    terminalLogs.value.push(log);
    nextTick(() => {
      const el = document.getElementById('terminal-box');
      if (el) el.scrollTop = el.scrollHeight;
    });
  }
  // 保底机制：日志跑完后强制进入
  setTimeout(() => { isLoading.value = false; }, 800);
};

const onSplineLoad = () => { console.log("3D Model Loaded!"); };

// --- 2. 光标 & 通知逻辑 ---
const cursorX = ref(0);
const cursorY = ref(0);
let mouseX = 0;
let mouseY = 0;
let animationFrameId = null;
const isMobile = ref(false);
const showNotification = ref(false); // 提示框开关

onMounted(() => {
  runTerminal();
  isMobile.value = window.innerWidth <= 768;
  window.addEventListener('resize', () => { isMobile.value = window.innerWidth <= 768; });

  if (!isMobile.value) {
    cursorX.value = window.innerWidth / 2;
    cursorY.value = window.innerHeight / 2;
    mouseX = window.innerWidth / 2;
    mouseY = window.innerHeight / 2;
    window.addEventListener('mousemove', (e) => { mouseX = e.clientX; mouseY = e.clientY; });
    const loop = () => {
      cursorX.value += (mouseX - cursorX.value) * 0.2;
      cursorY.value += (mouseY - cursorY.value) * 0.2;
      animationFrameId = requestAnimationFrame(loop);
    };
    loop();
  }
});
onUnmounted(() => { if (animationFrameId) cancelAnimationFrame(animationFrameId); });

// 复制邮箱功能
const copyEmail = () => {
  navigator.clipboard.writeText("1905224593@qq.com"); // 替换成你的真实邮箱
  showNotification.value = true;
  setTimeout(() => { showNotification.value = false; }, 2000);
};

// --- 3. 页面配置 & 项目数据 (新增了 image 字段) ---
const sections = {
  home: {
    title: "SOFTWARE ENGINEER",
    mainHeading: ["BUILDING", "THE", "FUTURE"],
    description: "Welcome to my digital workspace. Exploration of Go, Virtualization, and 3D Web.",
    buttonText: "VIEW PORTFOLIO",
    target: 'projects'
  },
  about: {
    title: "ABOUT ME",
    mainHeading: ["STUDENT", "&", "HACKER"],
    description: "I am a software engineering student based in China. Passionate about game dev (Unity) and backend architecture (Golang).",
    buttonText: "CONTACT ME",
    target: 'contact',
    action: copyEmail // 绑定点击事件
  }
};

const projectList = [
  { 
    id: 1, 
    name: "Project Hawkeye", 
    tag: "Go / AI / MySQL", 
    desc: "A visual recognition system backed by robust Go microservices.",
    detail: "Built a high-concurrency visual recognition backend using Go (Gin framework). Integrated OpenCV for image processing and deployed via Docker on a Linux cluster.",
    image: "https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&q=80&w=1000" // 模拟后端监控图
  },
  { 
    id: 2, 
    name: "Cyber RPG", 
    tag: "Unity / C#", 
    desc: "An experimental 3D game project exploring rendering pipelines.",
    detail: "Developed a prototype RPG using Unity URP. Implemented custom shader graphs for holographic effects and optimized particle systems for mobile devices.",
    image: "https://images.unsplash.com/photo-1614726365723-49cfae92782f?auto=format&fit=crop&q=80&w=1000" // 模拟游戏画面
  },
  { 
    id: 3, 
    name: "Virtual Lab", 
    tag: "Docker / Linux", 
    desc: "Automated deployment environment for university experiments.",
    detail: "Designed a virtualization solution using VMware and Docker Compose to instantly provision lab environments for students, reducing setup time by 80%.",
    image: "https://images.unsplash.com/photo-1629654297299-c8506221ca97?auto=format&fit=crop&q=80&w=1000" // 模拟服务器/终端
  },
  { 
    id: 4, 
    name: "Hyper Blog", 
    tag: "Vue 3 / WebGL", 
    desc: "The site you are looking at right now. Pure 3D experience.",
    detail: "A portfolio site challenging standard web layouts. Uses Vue 3 for logic and Spline for real-time 3D rendering, featuring custom cursor physics.",
    image: "https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&q=80&w=1000" // 模拟网页设计
  }
];

const activeSection = ref('home');
const currentContent = computed(() => sections[activeSection.value] || sections['home']);
const isTransitioning = ref(false);

const switchSection = (sectionName) => {
  if (activeSection.value === sectionName) return;
  triggerTransition();
  setTimeout(() => { activeSection.value = sectionName; }, 100);
};

// 这里的按钮点击逻辑稍微改了一下，支持 action
const handleButtonClick = () => {
  if (currentContent.value.action) {
    currentContent.value.action();
  } else if (currentContent.value.target) {
    switchSection(currentContent.value.target);
  }
};

const triggerTransition = () => {
  isTransitioning.value = true;
  setTimeout(() => { isTransitioning.value = false; }, 600);
};

// 弹窗逻辑
const selectedProject = ref(null);
const openModal = (project) => { selectedProject.value = project; };
const closeModal = () => { selectedProject.value = null; };

const sceneUrl = "https://prod.spline.design/7V0-Z2gtuudEftbP/scene.splinecode";
</script>

<template>
  <div class="app-root">
    
    <Transition name="slide-up">
      <div v-if="isLoading" class="loading-overlay">
        <div class="terminal-container">
          <div class="terminal-header">
            <span class="dot red"></span><span class="dot yellow"></span><span class="dot green"></span>
            <span class="terminal-title">ROOT@LUCY-DEV:~</span>
          </div>
          <div id="terminal-box" class="terminal-content">
            <div v-for="(log, index) in terminalLogs" :key="index" class="log-line">{{ log }}</div>
            <div class="typing-cursor">_</div>
          </div>
        </div>
        <div class="loading-bar-container"><div class="loading-bar"></div></div>
      </div>
    </Transition>
    
    <Transition name="fade">
      <div v-if="showNotification" class="notification-toast">
        ✨ Email Copied to Clipboard!
      </div>
    </Transition>

    <div class="layout-container">
      <div v-if="!isMobile" class="cursor-ring" :style="{ left: cursorX + 'px', top: cursorY + 'px' }"></div>

      <div class="text-panel">
        <nav class="nav-bar">
          <span class="logo nav-btn" @click="switchSection('home')">LUCY.DEV</span>
          <div class="menu-links">
            <span class="nav-btn" :class="{ active: activeSection === 'projects' }" @click="switchSection('projects')">Projects</span>
            <span class="nav-btn" :class="{ active: activeSection === 'about' }" @click="switchSection('about')">About</span>
          </div>
        </nav>

        <Transition name="fade-slide" mode="out-in">
          <div v-if="activeSection === 'projects'" class="project-list-container" key="projects">
            <h2 class="sub-title">SELECTED WORKS</h2>
            <div class="scroll-area">
              <div v-for="item in projectList" :key="item.id" class="project-card" @click="openModal(item)">
                <div class="card-header">
                  <span class="project-tag">{{ item.tag }}</span>
                  <span class="arrow">↗</span>
                </div>
                <h3>{{ item.name }}</h3>
                <p>{{ item.desc }}</p>
              </div>
            </div>
          </div>

          <div v-else class="hero-content" :key="activeSection">
            <h2 class="sub-title">{{ currentContent.title }}</h2>
            <h1 class="main-title">
              <div v-for="(line, index) in currentContent.mainHeading" :key="index">
                <span :class="{ highlight: index === currentContent.mainHeading.length - 1 }">{{ line }}</span>
              </div>
            </h1>
            <p class="description">{{ currentContent.description }}</p>
            <div class="action-group">
              <button class="primary-btn" @click="handleButtonClick">{{ currentContent.buttonText }}</button>
            </div>
          </div>
        </Transition>

        <div class="footer-status">
          <span class="status-dot"></span> System Online [Page: {{ activeSection.toUpperCase() }}]
        </div>
      </div>

      <div class="visual-panel" :class="{ 'blur-active': isTransitioning }">
        <Spline :scene="sceneUrl" class="spline-canvas" @load="onSplineLoad" />
      </div>

      <Transition name="modal-fade">
        <div v-if="selectedProject" class="modal-backdrop" @click.self="closeModal">
          <div class="modal-content">
            <button class="modal-close" @click="closeModal">×</button>
            
            <div class="modal-image-container">
              <img :src="selectedProject.image" alt="Project Preview" class="modal-image" />
            </div>

            <div class="modal-header">
              <span class="modal-tag">{{ selectedProject.tag }}</span>
              <h2>{{ selectedProject.name }}</h2>
            </div>
            <div class="modal-body">
              <p>{{ selectedProject.detail }}</p>
            </div>
            <div class="modal-actions">
              <button class="primary-btn">GITHUB</button>
              <button class="secondary-btn">DEMO</button>
            </div>
          </div>
        </div>
      </Transition>

    </div>
  </div>
</template>

<style scoped>
/* --- 基础通用样式 --- */
.cursor-ring { position: fixed; top: 0; left: 0; width: 36px; height: 36px; border: 1.5px solid #00ffcc; border-radius: 50%; pointer-events: none; z-index: 9999; transform: translate(-50%, -50%); box-shadow: 0 0 15px rgba(0, 255, 204, 0.3); mix-blend-mode: difference; transition: width 0.2s, height 0.2s; }
.fade-slide-enter-from, .fade-slide-leave-to { opacity: 0; transform: translateY(20px); }
.fade-slide-enter-active, .fade-slide-leave-active { transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1); }

.layout-container { display: flex; width: 100vw; height: 100vh; background-color: #020204; overflow: hidden; position: relative; }
.layout-container::before { content: ""; position: absolute; top: 0; left: 0; width: 100%; height: 100%; opacity: 0.03; pointer-events: none; z-index: 0; background-image: url("data:image/svg+xml,%3Csvg width='100%25' height='100%25' xmlns='http://www.w3.org/2000/svg'%3E%3Cdefs%3E%3Cpattern id='circuit' width='100' height='100' patternUnits='userSpaceOnUse'%3E%3Cpath d='M10 10 L90 10 L90 90 L10 90 Z' fill='none' stroke='%23ffffff' stroke-width='0.5' stroke-dasharray='2,4'/%3E%3Cpath d='M30 30 L70 70 M70 30 L30 70' fill='none' stroke='%23ffffff' stroke-width='0.5'/%3E%3C/pattern%3E%3C/defs%3E%3Crect width='100%25' height='100%25' fill='url(%23circuit)'/%3E%3C/svg%3E"); }
.layout-container::after { content: ''; position: absolute; top: -30%; left: -20%; width: 80%; height: 80%; background: radial-gradient(circle, rgba(0, 255, 204, 0.1) 0%, transparent 50%); z-index: 0; pointer-events: none; filter: blur(100px); }

.text-panel { width: 40%; height: 100%; padding: 3rem 4rem; display: flex; flex-direction: column; justify-content: space-between; z-index: 10; background: rgba(5, 5, 5, 0.5); backdrop-filter: blur(25px); border-right: 1px solid rgba(255, 255, 255, 0.02); }
.visual-panel { width: 60%; height: 100%; position: relative; background: radial-gradient(circle at 90% 90%, rgba(138, 43, 226, 0.08) 0%, transparent 40%); overflow: hidden; transition: all 0.6s cubic-bezier(0.22, 1, 0.36, 1); filter: blur(0px) brightness(1); transform: scale(1); opacity: 1; }
.blur-active { filter: blur(15px) brightness(1.2); transform: scale(0.97); opacity: 0.6; }

.nav-bar { display: flex; justify-content: space-between; align-items: center; color: #fff; }
.nav-btn { cursor: pointer; transition: color 0.3s; font-weight: 600; letter-spacing: 1px; }
.logo { font-weight: 900; font-size: 1.2rem; letter-spacing: 2px; color: #fff; }
.menu-links .nav-btn { color: #555; margin-left: 30px; font-size: 0.85rem; position: relative; text-transform: uppercase; }
.menu-links .nav-btn:hover, .menu-links .nav-btn.active { color: #fff; }
.menu-links .nav-btn.active::after { content: ''; position: absolute; bottom: -8px; left: 0; width: 100%; height: 1px; background-color: #00ffcc; box-shadow: 0 0 8px #00ffcc; }
.hero-content { min-height: 400px; display: flex; flex-direction: column; justify-content: center; }
.sub-title { color: #00ffcc; font-size: 0.85rem; letter-spacing: 6px; margin-bottom: 1.5rem; font-weight: 600; }
.main-title { color: #fff; font-size: 5.5rem; line-height: 0.85; font-weight: 800; margin: 0; font-family: 'Arial Black', sans-serif; letter-spacing: -2px; }
.highlight { color: transparent; -webkit-text-stroke: 2px #fff; }
.description { color: #888; margin-top: 2.5rem; line-height: 1.7; max-width: 420px; font-size: 1rem; font-weight: 300; }
.action-group { margin-top: 4rem; }
.primary-btn { background: #fff; color: #000; border: none; padding: 16px 38px; font-weight: 700; cursor: pointer; transition: all 0.3s; letter-spacing: 2px; font-size: 0.9rem; }
.primary-btn:hover { transform: translateY(-3px); box-shadow: 0 5px 25px rgba(255,255,255,0.3); }
.secondary-btn { background: transparent; color: #fff; border: 1px solid rgba(255,255,255,0.3); padding: 16px 38px; font-weight: 600; cursor: pointer; transition: all 0.3s; letter-spacing: 2px; font-size: 0.9rem; }
.secondary-btn:hover { border-color: #fff; background: rgba(255,255,255,0.05); }
.footer-status { color: #444; font-size: 0.75rem; display: flex; align-items: center; gap: 12px; font-family: monospace; letter-spacing: 1px; }
.status-dot { width: 6px; height: 6px; background-color: #00ffcc; border-radius: 50%; box-shadow: 0 0 8px #00ffcc; animation: pulse 2s infinite; }
@keyframes pulse { 0% { opacity: 0.4; } 50% { opacity: 1; } 100% { opacity: 0.4; } }
.spline-canvas { width: 100% !important; height: 100% !important; }
.project-list-container { height: 65vh; display: flex; flex-direction: column; justify-content: center; }
.scroll-area { flex: 1; overflow-y: auto; padding-right: 10px; margin-top: 2rem; }
.scroll-area::-webkit-scrollbar { width: 3px; }
.scroll-area::-webkit-scrollbar-thumb { background: #222; border-radius: 2px; }
.project-card { background: transparent; border-bottom: 1px solid rgba(255,255,255,0.05); padding: 1.8rem 0; margin-bottom: 0; border-radius: 0; cursor: pointer; transition: all 0.3s ease; position: relative; }
.project-card::before { content: ''; position: absolute; top: 50%; left: -20px; width: 0; height: 1px; background: #00ffcc; transition: all 0.3s; }
.project-card:hover { background: transparent; padding-left: 20px; border-bottom-color: rgba(255,255,255,0.1); }
.project-card:hover::before { width: 15px; left: 0; }
.project-card h3 { margin: 0.5rem 0; font-size: 1.8rem; color: #fff; letter-spacing: 0; font-weight: 700; }
.project-card p { color: #666; font-size: 0.9rem; line-height: 1.4; margin: 0; max-width: 80%; }
.card-header { display: flex; justify-content: flex-start; gap: 15px; margin-bottom: 0.8rem; font-size: 0.75rem; color: #555; text-transform: uppercase; letter-spacing: 1px; }
.project-tag { color: #00ffcc; }
.arrow { margin-left: auto; opacity: 0; transition: all 0.3s; transform: translateX(-10px); color: #00ffcc; }
.project-card:hover .arrow { opacity: 1; transform: translateX(0); }

/* Loading & Toast */
.loading-overlay { position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; background-color: #000; z-index: 20000; display: flex; flex-direction: column; justify-content: center; align-items: center; }
.terminal-container { width: 350px; height: 200px; background: rgba(20, 20, 20, 0.9); border: 1px solid #333; border-radius: 6px; padding: 10px; font-family: 'Courier New', monospace; box-shadow: 0 10px 30px rgba(0,0,0,0.5); display: flex; flex-direction: column; }
.terminal-header { display: flex; align-items: center; gap: 6px; margin-bottom: 10px; border-bottom: 1px solid #333; padding-bottom: 8px; }
.dot { width: 10px; height: 10px; border-radius: 50%; }
.red { background: #ff5f56; } .yellow { background: #ffbd2e; } .green { background: #27c93f; }
.terminal-title { margin-left: 10px; color: #888; font-size: 12px; }
.terminal-content { flex: 1; overflow: hidden; color: #00ffcc; font-size: 12px; line-height: 1.5; }
.typing-cursor { display: inline-block; width: 8px; height: 14px; background: #00ffcc; animation: blink 1s infinite; margin-left: 5px; vertical-align: middle; }
.loading-bar-container { width: 350px; height: 2px; background: #333; margin-top: 20px; position: relative; overflow: hidden; }
.loading-bar { width: 100%; height: 100%; background: #00ffcc; animation: loading 2s infinite ease-in-out; transform-origin: left; }
.slide-up-leave-active { transition: transform 0.8s cubic-bezier(0.7, 0, 0.3, 1); }
.slide-up-leave-to { transform: translateY(-100%); }
.notification-toast { position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%); background: #00ffcc; color: #000; padding: 12px 24px; border-radius: 50px; font-weight: bold; z-index: 20000; box-shadow: 0 5px 20px rgba(0, 255, 204, 0.4); }
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* 升级版弹窗 */
.modal-backdrop { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0, 0, 0, 0.85); backdrop-filter: blur(10px); z-index: 10000; display: flex; justify-content: center; align-items: center; }
.modal-content { width: 90%; max-width: 700px; background: #0a0a0a; border: 1px solid rgba(255, 255, 255, 0.1); padding: 3rem; position: relative; box-shadow: 0 20px 50px rgba(0,0,0,0.5); overflow: hidden; }
/* 新增图片样式 */
.modal-image-container { width: 100%; height: 250px; overflow: hidden; border-radius: 8px; margin-bottom: 2rem; border: 1px solid rgba(255,255,255,0.1); }
.modal-image { width: 100%; height: 100%; object-fit: cover; transition: transform 0.5s; }
.modal-image-container:hover .modal-image { transform: scale(1.05); }

.modal-close { position: absolute; top: 20px; right: 30px; background: none; border: none; color: #555; font-size: 2rem; cursor: pointer; transition: color 0.3s; z-index: 10; }
.modal-close:hover { color: #fff; }
.modal-header { margin-bottom: 1.5rem; border-bottom: 1px solid rgba(255,255,255,0.05); padding-bottom: 1rem; }
.modal-tag { color: #00ffcc; font-size: 0.8rem; font-family: monospace; letter-spacing: 1px; display: block; margin-bottom: 0.5rem; }
.modal-header h2 { margin: 0; font-size: 2.5rem; color: #fff; font-family: 'Arial Black', sans-serif; letter-spacing: -1px; }
.modal-body { color: #aaa; line-height: 1.8; font-size: 1rem; margin-bottom: 2rem; }
.modal-actions { display: flex; gap: 20px; }
.modal-fade-enter-active, .modal-fade-leave-active { transition: all 0.3s ease; }
.modal-fade-enter-from, .modal-fade-leave-to { opacity: 0; transform: scale(0.95); }

@media (max-width: 768px) {
  .layout-container { flex-direction: column; }
  .visual-panel { width: 100%; height: 40vh; order: 1; background: radial-gradient(circle at 50% 50%, rgba(138, 43, 226, 0.1) 0%, transparent 60%); }
  .text-panel { width: 100%; height: 60vh; order: 2; padding: 2rem; border-right: none; border-top: 1px solid rgba(255, 255, 255, 0.05); }
  .main-title { font-size: 3rem; letter-spacing: -1px; }
  .hero-content { min-height: auto; justify-content: flex-start; padding-top: 1rem; }
  .description { margin-top: 1.5rem; font-size: 0.9rem; max-width: 100%; }
  .action-group { margin-top: 2rem; }
  .primary-btn { padding: 12px 25px; font-size: 0.8rem; }
  .modal-content { padding: 2rem; width: 95%; max-height: 90vh; overflow-y: auto; }
  .modal-image-container { height: 180px; }
  .modal-header h2 { font-size: 1.8rem; }
  .modal-body { font-size: 0.95rem; margin-bottom: 2rem; }
  .project-list-container { height: auto; display: block; }
  .scroll-area { margin-top: 1rem; padding-right: 0; }
}
</style>