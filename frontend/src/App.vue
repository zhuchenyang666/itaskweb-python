<script setup>
import {computed, onMounted, onUnmounted, ref, watch} from 'vue'
import ToastHost from './ToastHost.vue'
import ThemeDialog from './ThemeDialog.vue'
import {notify} from './toast'
import BusinessView from './BusinessView.vue'
import {request} from './api'
import {navigationFor, resolvePage} from './routes'
import overviewPhoto from './assets/itime-office-team.jpg'
import recordsPhoto from './assets/itime-header-records.jpg'
import usersPhoto from './assets/itime-header-users.jpg'
import settingsPhoto from './assets/itime-header-settings.jpg'
import accountPhoto from './assets/itime-header-account.jpg'
import profilePhoto from './assets/itime-header-profile.jpg'
import shinWaveOpen from './assets/shin-chan-wave-open.png'
import shinWaveClose from './assets/shin-chan-wave-close.png'
import shinOops from './assets/shin-chan-oops.png'

const headerPhotos = {
  '/overview': overviewPhoto,
  '/records': recordsPhoto,
  '/users': usersPhoto,
  '/settings': settingsPhoto,
  '/account': accountPhoto,
  '/profile': profilePhoto,
}
const headerSubtitles = {
  '/overview': '查看团队工时与工作饱和度',
  '/users': '用户账号信息管理',
  '/settings': '管理任务类型和工时统计规则',
  '/account': '管理个人登录密码',
  '/profile': '查看和维护个人信息',
}
const username = ref(''), password = ref(''), user = ref(null)
const loading = ref(true), busy = ref(false), error = ref(''), notice = ref(''), page = ref('')
const exportLocked = ref(false)
const authStage = ref(''), authProgressOpen = ref(false)
const loginProgress = ref(0)
const loginInProgress = computed(() => authProgressOpen.value && ['checking', 'welcome'].includes(authStage.value))
const feedbackName = ref(''), loginFailure = ref('')
const loginFailureHints = new Map([
  ['账号不存在', '请检查账号拼写，或联系管理员开通账号。'],
  ['账号已停用', '请联系管理员重新启用账号。'],
  ['账号与密码不匹配', '请核对密码后重试。'],
  ['登录验证失败', '请重试。如果问题持续，请联系管理员。'],
])
const authMessageDuration = 1350
const showAuthWave = computed(() => authStage.value === 'welcome' || authStage.value === 'farewell')
const authTitle = computed(() => {
  if (authStage.value === 'checking') return '正在登录…'
  if (authStage.value === 'welcome') return `哈喽，欢迎${feedbackName.value || '你'}~`
  if (authStage.value === 'farewell') return feedbackName.value ? `拜拜咯，${feedbackName.value}~` : '拜拜咯~'
  return authStage.value === 'failure' ? loginFailure.value : '正在返回首页…'
})
const version = 'v20261202'
const versionDialog = ref(false)
const navigation = computed(() => navigationFor(user.value?.role))
const activePath = computed(() => navigation.value.find(route => route.page === page.value)?.path)
const headerSubtitle = computed(() => activePath.value === '/records'
  ? (user.value?.role === 'admin' ? '全员工时记录' : '我的工时记录 · 仅展示本人填报内容')
  : headerSubtitles[activePath.value])
const currentPassword = ref(''), newPassword = ref(''), confirmPassword = ref('')
watch(error, value => {
  if (value) notify(value, 'error')
})
watch(notice, value => {
  if (value) notify(value)
})
watch(user, value => {
  if (!value) {
    finishWorkspaceLoad?.()
    versionDialog.value = false;
    showLogin()
  }
})
let expiryTimer, finishWorkspaceLoad, requestedPath = ''

async function api(path, body) {
  try {
    return await request('auth/' + path, body === undefined ? 'GET' : 'POST', body)
  } catch (e) {
    if (e.status === 401 && user.value) {
      user.value = null;
      password.value = ''
    }
    throw e
  }
}

function scheduleExpiry() {
  clearTimeout(expiryTimer)
  const now = Date.now(), day = 86400000
  const midnight = Math.floor((now + 8 * 3600000) / day + 1) * day - 8 * 3600000
  expiryTimer = setTimeout(restoreSession, midnight - now + 100)
}

async function restoreSession() {
  const previous = user.value
  try {
    const account = await request('auth/me')
    if (busy.value || user.value !== previous) return
    user.value = account
    syncLocation()
    scheduleExpiry()
  } catch {
    if (busy.value || user.value !== previous) return
    user.value = null
    showLogin()
  } finally {
    loading.value = false
  }
}

async function submit() {
  if (busy.value) return
  error.value = '';
  notice.value = '';
  busy.value = true
  authStage.value = 'checking'
  loginProgress.value = 0
  authProgressOpen.value = true
  try {
    const account = await api('login', {username: username.value.trim(), password: password.value})
    feedbackName.value = account.name?.trim() || ''
    const workspaceReady = new Promise(resolve => { finishWorkspaceLoad = resolve })
    authStage.value = 'welcome'
    loginProgress.value = 50
    password.value = ''
    user.value = account
    syncLocation(requestedPath || window.location.pathname)
    requestedPath = ''
    scheduleExpiry()
    await Promise.all([
      new Promise(resolve => setTimeout(resolve, authMessageDuration)),
      workspaceReady.then(async () => {
        if (!user.value) throw new Error('登录已过期，请重新登录')
        loginProgress.value = 100
        await new Promise(resolve => setTimeout(resolve, 340))
      }),
    ])
  } catch (e) {
    if (e.name === 'TimeoutError') loginFailure.value = '请求超时，请稍后重试。'
    else if (e instanceof TypeError) loginFailure.value = '暂时无法连接服务，请稍后重试。'
    else if (e.status === 401 && !loginFailureHints.has(e.message)) loginFailure.value = '登录验证失败'
    else loginFailure.value = e.message
    authStage.value = 'failure'
    await new Promise(resolve => setTimeout(resolve, 2500))
  } finally {
    finishWorkspaceLoad = undefined
    authProgressOpen.value = false
    busy.value = false
  }
}

function showLoginAnnouncement() {
  if (user.value && authStage.value === 'welcome') versionDialog.value = true
}

async function logout() {
  if (busy.value || exportLocked.value) return
  busy.value = true;
  error.value = ''
  feedbackName.value = user.value?.name?.trim() || ''
  authStage.value = 'leaving'
  authProgressOpen.value = true
  try {
    await api('logout', {})
    clearTimeout(expiryTimer)
    authStage.value = 'farewell'
    await new Promise(resolve => setTimeout(resolve, authMessageDuration))
    showLogin(false)
    user.value = null
    password.value = '';
    currentPassword.value = newPassword.value = confirmPassword.value = ''
  } catch {
    error.value = '退出失败，请重试'
  } finally {
    authProgressOpen.value = false
    busy.value = false
  }
}

async function changePassword() {
  error.value = notice.value = ''
  if (newPassword.value !== confirmPassword.value) {
    error.value = '两次输入的新密码不一致';
    return
  }
  busy.value = true
  try {
    await api('password', {current_password: currentPassword.value, new_password: newPassword.value})
    showLogin(false)
    user.value = null;
    clearTimeout(expiryTimer);
    currentPassword.value = newPassword.value = confirmPassword.value = ''
    notice.value = '密码已修改，请使用新密码重新登录。'
  } catch (e) {
    error.value = e instanceof TypeError ? '暂时无法连接服务' : e.message
  } finally {
    busy.value = false
  }
}

function preloadHeaderPhotos() {
  for (const route of navigation.value) {
    const src = headerPhotos[route.path]
    if (!src) continue
    const img = new Image()
    img.src = src
  }
}

function onWorkspaceReady() {
  finishWorkspaceLoad?.()
  preloadHeaderPhotos()
}

function setPage(value) {
  if (page.value === value) return
  page.value = value;
  error.value = notice.value = ''
  currentPassword.value = newPassword.value = confirmPassword.value = ''
}

function showLogin(remember = true) {
  clearTimeout(expiryTimer)
  const path = window.location.pathname
  if (!remember) requestedPath = ''
  else if (path !== '/') requestedPath = path
  if (path !== '/') window.history.replaceState(null, '', '/')
  setPage('')
}

function syncLocation(path = window.location.pathname) {
  if (!user.value) {
    showLogin();
    return
  }
  const route = resolvePage(path, user.value.role)
  if (window.location.pathname !== route.path) window.history.replaceState(null, '', route.path)
  setPage(route.page)
}

function goPage(route) {
  if (window.location.pathname !== route.path) window.history.pushState(null, '', route.path)
  setPage(route.page)
}

function onPopState() {
  if (!loading.value) syncLocation()
}

function onVisible() {
  if (document.visibilityState === 'visible' && !authProgressOpen.value) restoreSession()
}

onMounted(() => {
  window.addEventListener('popstate', onPopState)
  document.addEventListener('visibilitychange', onVisible)
  restoreSession()
})
onUnmounted(() => {
  clearTimeout(expiryTimer)
  window.removeEventListener('popstate', onPopState)
  document.removeEventListener('visibilitychange', onVisible)
})
</script>

<template>
  <ToastHost/>
  <ThemeDialog class="auth-feedback-dialog" :open="authProgressOpen" labelledby="auth-progress" @closed="showLoginAnnouncement">
    <div class="login-progress" :class="{ 'login-progress-wave': showAuthWave || authStage === 'failure' }"
         :role="authStage === 'failure' ? 'alert' : 'status'">
      <div v-show="showAuthWave" class="login-wave" aria-hidden="true">
        <img :src="shinWaveOpen" alt=""/>
        <img class="login-wave-frame" :src="shinWaveClose" alt=""/>
      </div>
      <img v-if="authStage === 'failure'" class="login-reaction" :src="shinOops" alt=""/>
      <span v-if="authStage === 'leaving'" class="login-spinner" aria-hidden="true"></span>
      <p id="auth-progress">{{ authTitle }}</p>
      <p v-if="authStage === 'failure' && loginFailureHints.has(loginFailure)" class="login-progress-detail">
        {{ loginFailureHints.get(loginFailure) }}
      </p>
      <div v-if="authStage === 'checking' || authStage === 'welcome'" class="auth-progress-bar"
           role="progressbar" aria-label="登录进度" :aria-valuenow="loginProgress"
           :aria-valuetext="loginProgress === 100 ? '工作台已就绪' : loginProgress === 50 ? '正在加载工作台' : '正在登录'">
        <span :style="{ transform: `scaleX(${loginProgress / 100})` }"></span>
      </div>
      <p v-if="showAuthWave" class="login-progress-detail">
        {{ authStage === 'farewell' ? '正在返回首页…' : loginProgress === 100 ? '工作台已就绪' : '正在加载工作台…' }}
      </p>
    </div>
  </ThemeDialog>
  <div v-if="loading" class="loading" role="status">正在恢复登录状态…</div>
  <main v-else-if="!user || loginInProgress" class="auth-layout">
    <div class="auth-forest" aria-hidden="true">
      <div class="forest-characters">
        <span class="forest-sway forest-canopy-left"></span>
        <span class="forest-sway forest-canopy-top"></span>
        <span class="forest-sway forest-canopy-right"></span>
        <span class="forest-sway forest-canopy-branch"></span>
        <span class="forest-sway forest-hair"></span>
        <span class="forest-sway forest-deer-ear-far"></span>
        <span class="forest-sway forest-deer-ear-near"></span>
        <span class="forest-sway forest-squirrel-ears"></span>
        <span class="forest-sway forest-hedgehog-ear"></span>
        <span class="forest-eye forest-girl-eyelids"></span>
        <span class="forest-eye forest-deer-eye"></span>
        <span class="forest-eye forest-squirrel-eye"></span>
        <span class="forest-eye forest-hedgehog-eye"></span>
        <div class="forest-cloud-bubble">
          <svg class="cloud-shape" viewBox="0 0 240 88" preserveAspectRatio="none" aria-hidden="true">
            <path d="M46 72 C24 72 10 60 10 44 C10 30 21 19 36 18 C43 8 56 3 72 5 C84 1 102 2 115 9 C129 2 150 2 164 10 C179 6 197 12 205 24 C221 25 231 36 231 49 C231 62 218 72 199 72 Z" />
          </svg>
          <span>今天，也是美好的一天~</span>
        </div>
      </div>
      <span class="forest-leaf"></span>
      <span class="forest-leaf"></span>
      <span class="forest-leaf"></span>
      <span class="forest-leaf"></span>
      <span class="forest-leaf"></span>
      <span class="forest-leaf"></span>
      <span class="forest-leaf"></span>
      <span class="forest-rabbit"></span>
      <span class="forest-rabbit"></span>
    </div>
    <section class="auth-form-wrap">
      <div class="brand"><img src="/itime.png" alt=""/>iTime</div>
      <h1>登录工时工作台</h1>
      <form @submit.prevent="submit">
        <label for="username">登录账号</label>
        <input id="username" v-model="username" name="username" autocomplete="username" required maxlength="64"
               placeholder="请输入账号，例如 zhangsan" :disabled="busy"/>
        <label for="password">密码</label>
        <input id="password" v-model="password" name="password" type="password" autocomplete="current-password"
               required maxlength="128" placeholder="请输入密码" :disabled="busy"/>
        <p class="field-help">登录状态保留至当天结束，无需重复登录。</p>
        <button class="primary submit" :disabled="busy">登录</button>
      </form>
      <p class="auth-note">账号由管理员统一开通</p>
    </section>
  </main>
  <main v-if="user && !loading" v-show="!loginInProgress" class="workspace">
    <aside class="sidebar">
      <div class="brand"><img src="/itime.png" alt=""/>
        <div>iTime<small>工时管理</small></div>
      </div>
      <nav aria-label="主导航" :inert="exportLocked">
        <a v-for="route in navigation" :key="route.path" :href="route.path"
           :aria-current="activePath === route.path ? 'page' : undefined" @click.exact.prevent="goPage(route)">
          <svg viewBox="0 0 24 24" width="19" height="19" fill="none" stroke="currentColor" stroke-width="1.7"
               stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path v-if="route.path === '/overview'" d="M3 10l9-7 9 7v10H3z M9 20v-7h6v7"/>
            <path v-else-if="route.path === '/records'" d="M6 3h9l4 4v14H6z M14 3v5h5 M9 12h7 M9 16h7"/>
            <path v-else-if="route.path === '/users'"
                  d="M14 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2 M8 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8 M22 21v-2a4 4 0 0 0-3-4 M16 3a4 4 0 0 1 0 8"/>
            <path v-else-if="route.path === '/profile'"
                  d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2 M12 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8"/>
            <path v-else-if="route.path === '/settings'" d="M4 6h16 M4 12h16 M4 18h16 M8 4v4 M15 10v4 M9 16v4"/>
            <path v-else d="M5 10h14v11H5z M8 10V7a4 4 0 0 1 8 0v3 M12 14v3"/>
          </svg>
          {{ route.page }}
        </a>
      </nav>
      <button type="button" class="version-entry" :disabled="exportLocked" :aria-label="`查看 ${version} 更新公告`"
              @click="versionDialog = true">
        <img src="/version.png" alt=""/><span>{{ version }}</span>
      </button>
      <ThemeDialog :open="versionDialog" labelledby="version-title" @close="versionDialog = false">
        <div class="version-heading"><h2 id="version-title">更新公告 · {{ version }}</h2>
          <button type="button" class="close-button" aria-label="关闭更新公告" @click="versionDialog = false">×</button>
        </div>
        <ul class="version-notes">
          <li><strong>全局液态悬浮卡片</strong>全站指标卡、图表卡、洞察目录、表单/表格容器及弹窗与下拉浮层统一升级为浅色 macOS 液态悬浮风格。</li>
          <li><strong>页面切换轻浮现特效</strong>导航切页新增三层联动过渡（侧栏选中胶囊渐变、页头静物图交叉淡入淡出、主体轻浮现淡入），并自动复位滚动条至顶部。</li>
          <li><strong>按钮与导出进度优化</strong>全站可点击按钮统一悬停轻抬上浮与回位微交互，并优化年度 XLSX 导出进度条视觉样式。</li>
          <li><strong>细节修复</strong>修复工时记录表头列筛选器弹窗的文字排版错位问题。</li>
        </ul>
        <div class="version-footer">
          <p>如果有优化建议或发现问题，欢迎告诉开发者。</p>
          <button type="button" class="primary" @click="versionDialog = false">我知道了</button>
        </div>
      </ThemeDialog>
    </aside>
    <section class="workspace-content">
      <header class="workspace-header" :data-page="activePath">
        <Transition name="header-photo">
          <img v-if="activePath" :key="activePath" class="workspace-header-photo" :src="headerPhotos[activePath]" alt=""/>
        </Transition>
        <div class="workspace-header-top">
          <span class="role-badge">{{ user.role === 'admin' ? '管理员' : '普通用户' }}</span>
          <button :disabled="busy || exportLocked" class="header-action" @click="logout">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"
                 stroke-linejoin="round" aria-hidden="true"><path d="M9 5H5v14h4 M13 8l-4 4 4 4 M9 12h10"/></svg>
            返回首页
          </button>
        </div>
        <Transition name="header-text" mode="out-in">
          <div :key="page" class="workspace-header-text">
            <h1>{{ page }}</h1>
            <p class="subtitle">{{ headerSubtitle }}</p>
          </div>
        </Transition>
      </header>
      <BusinessView :user="user" :page="page" @updated="user = $event"
                    @expired="user = null" @export-state="exportLocked = $event" @ready="onWorkspaceReady">
        <template #account>
          <form class="password-form" @submit.prevent="changePassword">
            <h2 class="panel-title">修改登录密码</h2>
            <p class="subtitle">修改自己的登录密码，修改后需要重新登录。</p>
            <label for="current-password">当前密码</label><input id="current-password" v-model="currentPassword"
                                                                 type="password" autocomplete="current-password" required
                                                                 maxlength="128"/>
            <label for="new-password">新密码</label><input id="new-password" v-model="newPassword" type="password"
                                                           autocomplete="new-password" required minlength="6"
                                                           maxlength="128"/>
            <p class="field-help">6–128位字符</p>
            <label for="confirm-password">确认新密码</label><input id="confirm-password" v-model="confirmPassword"
                                                                   type="password" autocomplete="new-password" required
                                                                   minlength="6" maxlength="128"/>
            <button class="primary submit" :disabled="busy">{{ busy ? '正在保存…' : '保存新密码' }}</button>
          </form>
          <aside class="form-aside">
            <h2>密码与会话</h2>
            <ul>
              <li>密码长度为 6–128 位字符。</li>
              <li>修改成功后当前登录失效，需要使用新密码重新登录。</li>
              <li>登录状态在北京时间次日零点失效。</li>
              <li>忘记密码请联系管理员重置。</li>
            </ul>
          </aside>
        </template>
      </BusinessView>
    </section>
  </main>
</template>

<style scoped>
.login-progress {
  display: grid;
  justify-items: center;
  gap: 16px;
  padding: 16px;
}

.login-progress p {
  margin: 0;
}

.login-spinner {
  width: 32px;
  height: 32px;
  border: 3px solid #e2ecdc;
  border-top-color: var(--sage);
  border-radius: 50%;
  animation: login-spin .75s linear infinite;
}

:global(.theme-dialog.auth-feedback-dialog) {
  width: min(408px, calc(100% - 32px));
  padding: 10px;
  background: linear-gradient(155deg, rgb(252 254 249 / .95), rgb(238 245 230 / .9));
}

.login-progress-wave {
  gap: 8px;
  padding: 12px 16px 20px;
  text-align: center;
}

.login-progress-wave #auth-progress {
  color: var(--ink);
  font-size: 23px;
  font-weight: 700;
  overflow-wrap: anywhere;
}

.login-progress-detail {
  color: var(--muted);
  font-size: 12.5px;
}

.auth-progress-bar {
  width: min(100%, 280px);
  height: 7px;
  overflow: hidden;
  border-radius: var(--r-pill);
  background: #e3ecdc;
}

.auth-progress-bar span {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--sage-light), var(--sage));
  transform-origin: left;
  transition: transform 220ms ease-out;
}

.login-wave {
  display: grid;
  width: 156px;
  aspect-ratio: 1;
  isolation: isolate;
}

.login-wave::before {
  content: "";
  grid-area: 1/1;
  margin: 10px;
  border-radius: 50%;
  background: radial-gradient(ellipse, #b4d5a8 12%, #d0e4c7 50%, transparent 72%);
  z-index: -1;
}

.login-wave img {
  --wave-start: 1;
  --wave-switch: 0;
  grid-area: 1/1;
  width: 100%;
  height: 100%;
  object-fit: contain;
  animation: login-wave .56s steps(1, end) 2;
}

.login-wave .login-wave-frame {
  --wave-start: 0;
  --wave-switch: 1;
  opacity: 0;
}

.login-reaction {
  width: 132px;
  height: 132px;
  object-fit: contain;
  animation: login-reaction .48s ease-out;
}

.version-entry {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-top: auto;
  padding: 12px 8px 2px;
  border-top: 1px solid #eaf3ea1f;
  color: #a9c3ae;
  font-size: 11.5px;
  letter-spacing: .02em;
  white-space: nowrap;
  border-radius: 0;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
  text-decoration-color: #a9c3ae66;
}

.version-entry img {
  width: 16px;
  height: 16px;
  object-fit: contain;
  opacity: .85;
}

.version-entry:hover:not(:disabled) {
  color: #fff;
  text-decoration-color: currentColor;
}

.version-heading {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
}

.version-heading h2 {
  font-size: 19px;
}

.version-notes {
  padding-left: 20px;
  margin: 16px 0 0;
  line-height: 1.9;
  color: var(--ink-2);
  font-size: 13.5px;
}

.version-notes li + li {
  margin-top: 8px;
}

.version-notes strong { margin-right: .4em; color: var(--ink); }

.version-footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--line);
  color: var(--muted);
  font-size: 12px;
}

@keyframes login-spin {
  to {
    transform: rotate(360deg);
  }
}

@keyframes login-wave {
  0%, 100% {
    opacity: var(--wave-start);
  }
  50% {
    opacity: var(--wave-switch);
  }
}

@keyframes login-reaction {
  0% {
    transform: rotate(-12deg) scale(.82);
  }
  45% {
    transform: rotate(9deg) scale(1.06);
  }
  100% {
    transform: none;
  }
}

.header-photo-enter-active {
  z-index: -2;
  transition: opacity .26s cubic-bezier(.22, 1, .36, 1);
  will-change: opacity;
}

.header-photo-leave-active {
  z-index: -3;
  transition: opacity .22s ease .06s;
  will-change: opacity;
}

.header-photo-enter-from,
.header-photo-leave-to {
  opacity: 0;
}

.header-text-leave-active {
  transition: opacity .08s ease-out;
  will-change: opacity;
}

.header-text-leave-to {
  opacity: 0;
}

.header-text-enter-active {
  transition: opacity .18s cubic-bezier(.22, 1, .36, 1), transform .18s cubic-bezier(.22, 1, .36, 1);
  will-change: transform, opacity;
}

.header-text-enter-from {
  opacity: 0;
  transform: translateY(6px);
}

@media (prefers-reduced-motion: reduce) {
  .login-spinner, .login-wave img, .login-reaction {
    animation: none;
  }
  .header-photo-enter-active,
  .header-photo-leave-active,
  .header-text-leave-active,
  .header-text-enter-active {
    transition: none;
    transform: none;
    will-change: auto;
  }
}
</style>
