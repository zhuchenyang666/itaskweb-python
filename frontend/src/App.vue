<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import ToastHost from './ToastHost.vue'
import ThemeDialog from './ThemeDialog.vue'
import { notify } from './toast'
import BusinessView from './BusinessView.vue'
import { request } from './api'
import { navigationFor, resolvePage } from './routes'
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
const username = ref(''), password = ref(''), user = ref(null)
const loading = ref(true), busy = ref(false), error = ref(''), notice = ref(''), page = ref('')
const exportLocked = ref(false)
const authStage = ref('checking'), authProgressOpen = ref(false)
const feedbackName = ref(''), loginFailure = ref('')
const authMessageDuration = 1350
const showAuthWave = computed(() => authStage.value === 'welcome' || authStage.value === 'farewell')
const authTitle = computed(() => {
  if (authStage.value === 'welcome') return `哈喽～，欢迎${feedbackName.value || '你'}`
  if (authStage.value === 'farewell') return feedbackName.value ? `拜拜咯～，${feedbackName.value}` : '拜拜咯～'
  return authStage.value === 'leaving' ? '正在返回首页…' : '正在验证账号…'
})
const versionDialog = ref(false)
const navigation = computed(() => navigationFor(user.value?.role))
const activePath = computed(() => navigation.value.find(route => route.page === page.value)?.path)
const currentPassword = ref(''), newPassword = ref(''), confirmPassword = ref('')
watch(error, value => { if(value) notify(value,'error') })
watch(notice, value => { if(value) notify(value) })
watch(user, value => { if(!value) { versionDialog.value = false; showLogin() } })
let expiryTimer, requestedPath = ''
async function api(path, body) {
  try { return await request('auth/' + path, body === undefined ? 'GET' : 'POST', body) }
  catch(e) {
    if (e.status === 401 && user.value) { user.value = null; password.value = '' }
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
  }
  finally { loading.value = false }
}
async function submit() {
  if (busy.value) return
  error.value = ''; notice.value = ''; loginFailure.value = ''
  busy.value = true
  authStage.value = 'checking'
  authProgressOpen.value = true
  try {
    const account = await api('login', { username: username.value.trim(), password: password.value })
    feedbackName.value = account.name?.trim() || ''
    authStage.value = 'welcome'
    await new Promise(resolve => setTimeout(resolve, authMessageDuration))
    password.value = ''
    user.value = account
    syncLocation(requestedPath || window.location.pathname)
    requestedPath = ''
    scheduleExpiry()
  } catch (e) {
    if (e.status === 401) loginFailure.value = '账号或密码不对咯，也可能是账号已停用。'
    else if (e.name === 'TimeoutError') loginFailure.value = '请求超时，请稍后重试。'
    else if (e instanceof TypeError) loginFailure.value = '暂时无法连接服务，请稍后重试。'
    else loginFailure.value = e.message
  } finally { authProgressOpen.value = false; busy.value = false }
}
async function logout() {
  if (busy.value || exportLocked.value) return
  busy.value = true; error.value = ''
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
    password.value = ''; currentPassword.value = newPassword.value = confirmPassword.value = ''
  } catch { error.value = '退出失败，请重试' }
  finally { authProgressOpen.value = false; busy.value = false }
}
async function changePassword() {
  error.value = notice.value = ''
  if (newPassword.value !== confirmPassword.value) { error.value = '两次输入的新密码不一致'; return }
  busy.value = true
  try {
    await api('password', { current_password: currentPassword.value, new_password: newPassword.value })
    showLogin(false)
    user.value = null; clearTimeout(expiryTimer); currentPassword.value = newPassword.value = confirmPassword.value = ''
    notice.value = '密码已修改，请使用新密码重新登录。'
  } catch (e) { error.value = e instanceof TypeError ? '暂时无法连接服务' : e.message }
  finally { busy.value = false }
}
function setPage(value) {
  if (page.value === value) return
  page.value = value; error.value = notice.value = ''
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
  if (!user.value) { showLogin(); return }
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
function onVisible() { if (document.visibilityState === 'visible' && !authProgressOpen.value) restoreSession() }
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
  <ToastHost />
  <ThemeDialog class="auth-feedback-dialog" :open="authProgressOpen" labelledby="auth-progress">
    <div class="login-progress" :class="{ 'login-progress-wave': showAuthWave }" role="status">
      <div v-show="showAuthWave" class="login-wave" aria-hidden="true">
        <img :src="shinWaveOpen" alt="" />
        <img class="login-wave-frame" :src="shinWaveClose" alt="" />
      </div>
      <span v-if="!showAuthWave" class="login-spinner" aria-hidden="true"></span>
      <p id="auth-progress">{{ authTitle }}</p>
      <p v-if="showAuthWave" class="login-progress-detail">{{ authStage === 'welcome' ? '正在进入工作台…' : '正在返回首页…' }}</p>
    </div>
  </ThemeDialog>
  <div v-if="loading" class="loading" role="status">正在恢复登录状态…</div>
  <main v-else-if="!user" class="auth-layout">
    <section class="brand-panel">
      <div class="brand"><img src="/itime.png" alt="" />iTime<span>工时管理</span></div>
      <div class="brand-copy">
        <h1>专注工作，<br />记录每一份价值。</h1>
        <p>从日常工时填报到年度工作饱和度统计，<br />让记录更简单，让协作更有序。</p>
        <div class="brand-features"><span>便捷填报</span><span>清晰统计</span><span>年度归档</span></div>
      </div>
      <footer>iTime · 工时与工作饱和度管理</footer>
    </section>
    <section class="auth-content">
      <div class="auth-form-wrap">
        <h2>登录工时工作台</h2>
        <p class="subtitle">使用您的账号，继续今天的工作记录。</p>
        <form @submit.prevent="submit">
          <label for="username">登录账号</label>
          <input id="username" v-model="username" name="username" autocomplete="username" required maxlength="64" placeholder="请输入账号，例如 zhangsan" :disabled="busy" @input="loginFailure = ''" />
          <label for="password">密码</label>
          <input id="password" v-model="password" name="password" type="password" autocomplete="current-password" required maxlength="128" placeholder="请输入密码" :disabled="busy" @input="loginFailure = ''" />
          <p class="field-help">登录状态保留至当天结束，无需重复登录。</p>
          <div v-if="loginFailure" class="login-failure" role="alert">
            <img :src="shinOops" alt="" />
            <p id="login-failure">{{ loginFailure }}</p>
          </div>
          <button class="primary submit" :aria-describedby="loginFailure ? 'login-failure' : undefined" :disabled="busy">{{ busy ? '正在登录…' : '登录' }}</button>
        </form>
        <p class="auth-note">账号由管理员统一开通</p>
      </div>
      <footer>简洁记录 · 有序工作</footer>
    </section>
  </main>
  <main v-else class="workspace">
    <aside class="sidebar">
      <div class="brand"><img src="/itime.png" alt="" /><div>iTime<small>工时管理</small></div></div>
      <nav aria-label="主导航" :inert="exportLocked">
        <a v-for="route in navigation" :key="route.path" :href="route.path" :class="{active:page === route.page}"
           :aria-current="page === route.page ? 'page' : undefined" @click.exact.prevent="goPage(route)">
          <svg viewBox="0 0 24 24" width="19" height="19" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path v-if="route.path === '/overview'" d="M3 10l9-7 9 7v10H3z M9 20v-7h6v7" />
            <path v-else-if="route.path === '/records'" d="M6 3h9l4 4v14H6z M14 3v5h5 M9 12h7 M9 16h7" />
            <path v-else-if="route.path === '/users'" d="M14 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2 M8 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8 M22 21v-2a4 4 0 0 0-3-4 M16 3a4 4 0 0 1 0 8" />
            <path v-else-if="route.path === '/profile'" d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2 M12 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8" />
            <path v-else-if="route.path === '/settings'" d="M4 6h16 M4 12h16 M4 18h16 M8 4v4 M15 10v4 M9 16v4" />
            <path v-else d="M5 10h14v11H5z M8 10V7a4 4 0 0 1 8 0v3 M12 14v3" />
          </svg>
          {{ route.page }}
        </a>
      </nav>
      <button type="button" class="version-entry" :disabled="exportLocked" aria-label="查看 v.20261112 更新说明" @click="versionDialog = true">
        <img src="/version.png" alt="" /><span>v.20261112</span>
      </button>
      <ThemeDialog :open="versionDialog" labelledby="version-title" @close="versionDialog = false">
        <div class="version-heading"><h2 id="version-title">版本更新 · v.20261112</h2><button type="button" class="close-button" aria-label="关闭更新说明" @click="versionDialog = false">×</button></div>
        <ol class="version-notes">
          <li>首页总览补齐全年月份、所有人员和所有任务类型的数据；个人年度与月度饱和度分栏展示，月度可选择月份。</li>
          <li>工时记录、用户管理和通用设置的表头提供可选项复选框筛选，并支持逐列排序；关键词可继续筛选结果。</li>
          <li>通用设置删除任务时会同时删除相关工时记录，删除前明确提示。任务支持批量删除。</li>
          <li>表格随每页条数自然撑开，保留表格横向滚动。</li>
        </ol>
      </ThemeDialog>
    </aside>
    <section class="workspace-content">
      <header class="workspace-header" :data-page="activePath">
        <img v-if="activePath" class="workspace-header-photo" :src="headerPhotos[activePath]" alt="" />
        <div class="workspace-actions"><span class="role-badge">{{ user.role === 'admin' ? '管理员' : '普通用户' }}</span><button :disabled="busy || exportLocked" class="text-button" @click="logout">返回首页</button></div>
        <h1>{{ page }}</h1>
        <p v-if="page === '首页总览'" class="subtitle">查看团队工时与工作饱和度</p>
        <p v-else-if="page === '工时记录'" class="subtitle">{{ user.role === 'admin' ? '全员工时记录' : '我的工时记录 · 仅展示本人填报内容' }}</p>
      </header>
      <form v-if="page === '账户管理'" class="password-form" @submit.prevent="changePassword">
        <p class="subtitle">修改自己的登录密码，修改后需要重新登录。</p>
        <label for="current-password">当前密码</label><input id="current-password" v-model="currentPassword" type="password" autocomplete="current-password" required maxlength="128" />
        <label for="new-password">新密码</label><input id="new-password" v-model="newPassword" type="password" autocomplete="new-password" required minlength="6" maxlength="128" /><p class="field-help">6–128位字符</p>
        <label for="confirm-password">确认新密码</label><input id="confirm-password" v-model="confirmPassword" type="password" autocomplete="new-password" required minlength="6" maxlength="128" />
        <button class="primary submit" :disabled="busy">{{ busy ? '正在保存…' : '保存新密码' }}</button>
      </form>
      <BusinessView v-show="page !== '账户管理'" :user="user" :page="page" @updated="user = $event" @expired="user = null" @export-state="exportLocked = $event" />
    </section>
  </main>
</template>

<style scoped>
.login-progress { display: grid; justify-items: center; gap: 16px; padding: 16px; }
.login-progress p { margin: 0; }
.login-spinner { width: 32px; height: 32px; border: 3px solid #dceee2; border-top-color: #287646; border-radius: 50%; animation: login-spin .75s linear infinite; }
:global(.theme-dialog.auth-feedback-dialog) { width:min(400px,calc(100% - 32px));padding:12px;border-radius:16px; }
.login-progress-wave { gap:8px;padding:12px 16px 20px;text-align:center; }
.login-progress-wave #auth-progress { color:var(--ink);font-size:24px;font-weight:700;overflow-wrap:anywhere; }
.login-progress-detail { color:var(--muted);font-size:13px; }
.login-wave { display:grid;width:156px;aspect-ratio:1;isolation:isolate; }
.login-wave::before { content:"";grid-area:1/1;margin:10px;border-radius:50%;background:#edf4e8;z-index:-1; }
.login-wave img { --wave-start:1;--wave-switch:0;grid-area:1/1;width:100%;height:100%;object-fit:contain;animation:login-wave .56s steps(1,end) 2; }
.login-wave .login-wave-frame { --wave-start:0;--wave-switch:1;opacity:0; }
.login-failure { display:flex;align-items:center;gap:10px;margin-top:12px;min-height:64px;padding:4px 12px 4px 6px;border:1px solid #e7d6be;border-radius:10px;background:#fbf5ea;color:#643e27;font-size:14px; }
.login-failure img { width:54px;height:54px;object-fit:contain;flex:none;animation:login-reaction .48s ease-out; }
.version-entry { display:flex;align-items:center;gap:8px;margin-top:auto;padding:16px 8px 5px;border-top:1px solid #f0f7ef38;color:#d6e7d7;font-size:12px;white-space:nowrap; }
.version-entry img { width:19px;height:19px;object-fit:contain; }
.version-entry:hover:not(:disabled) { background:#ffffff17;color:#fff;text-decoration:underline; }
.version-heading { display:flex;align-items:center;justify-content:space-between;gap:16px; }
.version-heading h2 { font-size:21px; }
.version-notes { padding-left:22px;margin:20px 0 0;line-height:1.9;color:#31543b; }
.version-notes li + li { margin-top:10px; }
@keyframes login-spin { to { transform: rotate(360deg); } }
@keyframes login-wave { 0%,100% { opacity:var(--wave-start); } 50% { opacity:var(--wave-switch); } }
@keyframes login-reaction { 0% { transform:rotate(-12deg) scale(.82); } 45% { transform:rotate(9deg) scale(1.06); } 100% { transform:none; } }
@media (prefers-reduced-motion: reduce) { .login-spinner,.login-wave img,.login-failure img { animation:none; } }
</style>
