<script setup>
import { ref, reactive, watch, onMounted, computed, onUnmounted } from 'vue'
import { notify } from './toast'
import { request } from './api'
import StatChart from './StatChart.vue'
import ThemeSelect from './ThemeSelect.vue'
import ThemeDialog from './ThemeDialog.vue'
import RecordHistoryField from './RecordHistoryField.vue'
import ThemeDatePicker from './ThemeDatePicker.vue'
import RecordColumnFilter from './RecordColumnFilter.vue'
import { clampPage, partialDate, recordFilterError } from './table'
const props = defineProps(['user', 'page'])
const emit = defineEmits(['updated', 'expired', 'export-state', 'ready'])
const today = new Intl.DateTimeFormat('en-CA', { timeZone:'Asia/Shanghai', year:'numeric', month:'2-digit', day:'2-digit' }).format(new Date())
const currentYear = Number(today.slice(0,4))
const recordFilters = reactive({
  start:{year:'',month:'',day:''}, end:{year:'',month:'',day:''},
  name:'',project:'',task_type:'',description:'',remark:'',
  hours_min:'',hours_max:'',code_min:'',code_max:'',
  keyword:'',showInactive:true,pageNumber:1,pageSize:20,jump:1,
})
const userFilters = reactive({keyword:'', showInactive:true, pageNumber:1, pageSize:20, jump:1})
const userColumns = reactive({username:'',name:'',position:'',role:'',status:''})
const userSort = reactive({username:'none',name:'none',position:'none',role:'none',status:'none'})
const userExcluded = reactive({username:[],name:[],position:[],role:[],status:[]})
const taskFilters = reactive({keyword:'',name:'',pageNumber:1,pageSize:20,jump:1})
const taskSort = reactive({name:'none'})
const taskExcluded = reactive({name:[]})
const statsFilters = reactive({year:currentYear, month:Number(today.slice(5,7)), showInactive:true})
const monthOptions = Array.from({length:12},(_,i) => ({value:i+1,label:(i+1)+'月'}))
const pagination = computed(() => props.page === '用户管理' ? userFilters : props.page === '通用设置' ? taskFilters : recordFilters)
const stats = ref(null)
const teamYearlySummary = computed(() => stats.value?.teamYearly?.[0] || null)
function saturationStatus(v) { return v < 0.8 ? { text: '偏低', tone: 'low' } : v > 1 ? { text: '超负荷', tone: 'high' } : { text: '健康', tone: 'ok' } }
const overviewAnchors = [
  { id: 'chart-team-trend', label: '团队月度饱和度' },
  { id: 'chart-task-share', label: '任务类型工时占比' },
  { id: 'chart-monthly-hours', label: '月度实际工时' },
  { id: 'chart-project-hours', label: '项目投入工时' },
  { id: 'chart-personal-yearly', label: '个人年度饱和度' },
  { id: 'chart-personal-monthly', label: '个人月度饱和度' },
  { id: 'chart-project-code', label: '项目有效代码行' },
]
const activeChartId = ref('chart-team-trend')
function jumpToChart(id) {
  activeChartId.value = id
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}
const overviewInsights = computed(() => {
  const data = stats.value
  if (!data) return null
  const activeMonths = (data.teamMonthly || []).filter(m => m.actualHours > 0)
  const peakMonth = activeMonths.reduce((best, cur) => (!best || cur.saturation > best.saturation ? cur : best), null)
  const projects = data.projects || []
  const totalProjectHours = projects.reduce((sum, p) => sum + (Number(p.hours) || 0), 0)
  const topProject = projects.reduce((best, cur) => (!best || cur.hours > best.hours ? cur : best), null)
  const people = data.personalYearly || []
  let high = 0, ok = 0, low = 0
  for (const p of people) {
    if (p.saturation > 1) high++
    else if (p.saturation >= 0.8) ok++
    else low++
  }
  return {
    peakMonth: peakMonth ? { month: Number(peakMonth.month.slice(-2)) + '月', saturation: (peakMonth.saturation * 100).toFixed(1) + '%' } : null,
    topProject: topProject ? { name: topProject.project, hours: Number(topProject.hours).toLocaleString('zh-CN', { maximumFractionDigits: 1 }), share: totalProjectHours ? (topProject.hours / totalProjectHours * 100).toFixed(1) + '%' : '0%' } : null,
    load: { high, ok, low, total: people.length },
  }
})
// 这些数据源被下方的 computed 和 watch 在 setup 阶段读取，必须先于它们声明。
const rows = ref([]), users = ref([]), taskTypes = ref([]), total = ref(0), hours = ref(0), tasks = ref([])
const personalMonthRows = computed(() => stats.value?.personalMonthly.filter(row => row.month === `${statsFilters.year}-${String(statsFilters.month).padStart(2,'0')}`) || [])
const filterError = computed(() => recordFilterError(recordFilters))
const exportDialog = ref(false), exportYear = ref(currentYear)
const exportIncludeInactive = ref(false)
const userFields = u => ({username:u.username,name:u.name,position:u.position,role:u.role === 'admin' ? '管理员' : '普通用户',status:u.is_active ? '正常' : '已停用'})
const visibleUsers = computed(() => users.value.filter(u => userFilters.showInactive || u.is_active))
const filteredUsers = computed(() => visibleUsers.value.filter(u => {
  const values = userFields(u)
  return Object.entries(userColumns).every(([key,value]) => values[key].toLowerCase().includes(value.toLowerCase()) && !userExcluded[key].includes(values[key])) && Object.values(values).some(v => v.toLowerCase().includes(userFilters.keyword.toLowerCase()))
}).sort((a,b) => {
  for(const key of Object.keys(userSort)) if(userSort[key] !== 'none') {
    const difference = userFields(a)[key].localeCompare(userFields(b)[key], 'zh-CN')
    if(difference) return userSort[key] === 'asc' ? difference : -difference
  }
  return a.id-b.id
}))
const userRows = computed(() => filteredUsers.value.slice((userFilters.pageNumber-1)*userFilters.pageSize,userFilters.pageNumber*userFilters.pageSize))
const filteredTasks = computed(() => tasks.value.filter(t => t.name.toLowerCase().includes(taskFilters.name.toLowerCase()) && t.name.toLowerCase().includes(taskFilters.keyword.toLowerCase()) && !taskExcluded.name.includes(t.name)).sort((a,b) => taskSort.name === 'none' ? a.id-b.id : (taskSort.name === 'asc' ? 1 : -1)*a.name.localeCompare(b.name,'zh-CN')))
const taskRows = computed(() => filteredTasks.value.slice((taskFilters.pageNumber-1)*taskFilters.pageSize,taskFilters.pageNumber*taskFilters.pageSize))
const taskColumns = computed(() => [taskRows.value.slice(0,Math.ceil(taskRows.value.length/2)),taskRows.value.slice(Math.ceil(taskRows.value.length/2))])
const rowTotal = computed(() => props.page === '用户管理' ? filteredUsers.value.length : props.page === '通用设置' ? filteredTasks.value.length : total.value)
const pageCount = computed(() => Math.max(1,Math.ceil(rowTotal.value/pagination.value.pageSize)))
const sort = reactive({
  work_date:'desc', name:'none', project:'none', task_type:'none',
  description:'none', hours:'none', code_lines:'none',
})
const recordExcluded = reactive({work_date:[],name:[],project:[],task_type:[],description:[],hours:[],code_lines:[],remark:[]})
const recordOptions = field => request('records/filter-options?' + new URLSearchParams({field,include_inactive:recordFilters.showInactive}))
const sortColumns = computed(() => [
  ['work_date', '日期'],
  ...(props.user.role === 'admin' ? [['name', '填报人']] : []),
  ['project', '所属项目'], ['task_type', '任务类型'], ['description', '任务描述'],
  ['hours', '工时(h)'], ['code_lines', '有效代码行'],
])
const primarySort = computed(() => sortColumns.value.find(([field]) => sort[field] !== 'none')?.[0])
const selected = ref([])
const rowKey = row => props.page === '用户管理' || props.page === '通用设置' ? String(row.id) : row.work_date.slice(0,4)+'/'+row.id
const selectableRows = computed(() => props.page === '用户管理'
  ? userRows.value.filter(user => user.role !== 'admin')
  : props.page === '通用设置' ? taskRows.value : props.page === '工时记录' ? rows.value : [])
const selectedRows = computed(() => selectableRows.value.filter(row => selected.value.includes(rowKey(row))))
const selectedActiveUsers = computed(() => selectedRows.value.filter(user => user.is_active))
const allSelected = computed(() => selectableRows.value.length > 0 && selectedRows.value.length === selectableRows.value.length)
function selectAll(checked) { selected.value = checked ? selectableRows.value.map(rowKey) : [] }
watch(() => selectableRows.value.map(rowKey), keys => { selected.value = selected.value.filter(key => keys.includes(key)) })
const error = ref(''), notice = ref(''), busy = ref(false)
const editor = ref(null), oldYear = ref(null), addingUser = ref(false), newUsername = ref(''), newName = ref('')
const profile = reactive({name: props.user.name, position: props.user.position})
const record = reactive({})
const taskEditor = ref(null), taskName = ref(''), exporting = ref(false), exportStage = ref(''), exportProgress = ref(0), exportDetail = ref('')
let exportTimer
const settings = reactive({standard_hours:10,annual_leave_days:7})
const statsCache = new Map()
async function saveSettings() {
  await run(async () => {
    Object.assign(settings, await request('settings','PUT',settings))
    statsCache.clear()
    notice.value = '通用设置已保存'
  })
}
watch(error, value => { if(value) notify(value,'error') })
watch(notice, value => { if(value) notify(value) })
async function saveTask() {
  await run(async () => {
    await request(taskEditor.value === 'new' ? 'tasks' : 'tasks/'+taskEditor.value, taskEditor.value === 'new' ? 'POST' : 'PUT', {name:taskName.value})
    taskEditor.value = null
    statsCache.clear()
    taskTypes.value = (await request('options')).task_types
    notice.value = '任务已保存'
  })
  if(!error.value) await load()
}
async function removeTask(task) {
  if(!await ask('如果删除“'+task.name+'”任务，则所有与此任务相关的工时记录全都会被删除，确定要删除吗？')) return
  await run(async () => {
    await request('tasks/'+task.id,'DELETE')
    taskTypes.value = (await request('options')).task_types
    notice.value = '任务已删除'
    statsCache.clear()
  })
  if(!error.value) await load()
}
const confirmation = ref(''), confirmationOpen = ref(false)
let resolveConfirmation
function ask(message) {
  confirmation.value = message
  confirmationOpen.value = true
  return new Promise(resolve => { resolveConfirmation = resolve })
}
function answer(value) {
  confirmationOpen.value = false
  resolveConfirmation?.(value)
  resolveConfirmation = null
}
function filterParams() {
  const params = new URLSearchParams({keyword:recordFilters.keyword,include_inactive:recordFilters.showInactive})
  for(const field of ['start','end']) {
    const date = partialDate(recordFilters[field])
    if(date) params.set(field,date)
  }
  for(const field of ['name','project','task_type','description','remark','hours_min','hours_max','code_min','code_max']) {
    if(recordFilters[field] !== '') params.set(field,recordFilters[field])
  }
  for(const [field] of sortColumns.value) params.append('sort', field + ':' + sort[field])
  for(const [field, values] of Object.entries(recordExcluded)) for(const value of values) params.append('exclude',field+':'+value)
  return params
}
const personOptions = computed(() => users.value.filter(u => u.role !== "admin").map(u => ({value:u.id,label:u.name+' ('+u.username+')'+(u.is_active ? '' : ' · 已停用')})))
const typeOptions = computed(() => [...new Set([...taskTypes.value,...(record.task_type ? [record.task_type] : [])])].map(t => ({value:t,label:t})))
const sizeOptions = [10,20,30,40,50,100].map(n => ({value:n,label:n+'条'}))
let generation = 0
let lastStatsKey = ''
async function run(action, success = '') {
  error.value = ''; notice.value = ''; busy.value = true
  try { await action(); if(success) notice.value = success }
  catch(e) { error.value = e.name === 'TimeoutError' ? '请求超时，请稍后重试' : e instanceof TypeError ? '无法连接后端服务' : e.message; if(e.status === 401) emit('expired') }
  finally { busy.value = false }
}
async function fetchStatistics(year, includeInactive) {
  const params = new URLSearchParams({year, include_inactive:includeInactive})
  try {
    return await request('statistics?' + params)
  } catch (error) {
    if (error.status !== 400 || !/^no available data for year \d+, only year between /i.test(error.message)) throw error
    // 旧版后端的日历报错无法区分空年份，先核实该年份的工时数量。
    params.set('page_size', '1')
    const {total} = await request('records?' + params)
    if (total === 0) return null
    throw new Error('该年度的节假日数据尚不可用，暂时无法统计饱和度')
  }
}
async function load() {
  clearTimeout(filterTimer)
  const current = ++generation
  if(['个人信息','账户管理'].includes(props.page)) { busy.value = false; return }
  const year = statsFilters.year
  if((props.page === '首页总览' && (!Number.isInteger(year) || year < 1900 || year > 2100)) || (props.page === '工时记录' && filterError.value)) { busy.value = false; return }
  busy.value = true; error.value = ''
  try {
    if(props.page === '通用设置') {
      const [data,config] = await Promise.all([request('tasks'),request('settings')])
      if(current === generation) { tasks.value = data; Object.assign(settings,config); taskFilters.pageNumber = clampPage(taskFilters.pageNumber, filteredTasks.value.length, taskFilters.pageSize) }
      return
    }
    if(props.user.role === 'admin' && props.page !== '首页总览') {
      const data = await request('users')
      if(current !== generation) return
      users.value = data
    }
    if(props.page === '用户管理') {
      userFilters.pageNumber = clampPage(userFilters.pageNumber, filteredUsers.value.length, userFilters.pageSize)
      userFilters.jump = userFilters.pageNumber
      return
    }
    if(props.page === '首页总览') {
      if(props.user.role !== 'admin') return
      const includeInactive = statsFilters.showInactive
      const key = year+'-'+includeInactive
      const cached = statsCache.get(key)
      if(cached) { stats.value = cached.data; lastStatsKey = key; if(Date.now()-cached.at < 30000) return }
      else if(lastStatsKey !== key) { stats.value = null; lastStatsKey = '' }
      const data = await fetchStatistics(year, includeInactive)
      if(current === generation) { stats.value = data; lastStatsKey = key; statsCache.set(key,{data,at:Date.now()}) }
      return
    }
    const query = filterParams()
    const { pageNumber, pageSize } = recordFilters
    query.set('page',pageNumber); query.set('page_size',pageSize)
    let data = await request('records?' + query)
    if(current !== generation) return
    const page = clampPage(pageNumber, data.total, pageSize)
    if(page !== pageNumber) {
      query.set('page',page)
      data = await request('records?' + query)
    }
    if(current !== generation) return
    recordFilters.pageNumber = recordFilters.jump = page
    rows.value = data.items; total.value = data.total; hours.value = data.hours
  } catch(e) {
    if(current !== generation) return
    error.value = e.name === 'TimeoutError' ? '请求超时，请稍后重试' : e instanceof TypeError ? '无法连接后端服务' : e.message
    rows.value = []; stats.value = null; lastStatsKey = ''
    if(e.status === 401) emit('expired')
  } finally { if(current === generation) busy.value = false }
}
let filterTimer
function scheduleLoad(page) {
  if (props.page !== page) return
  selected.value = []
  clearTimeout(filterTimer)
  generation++
  if(['工时记录','用户管理','通用设置'].includes(page)) pagination.value.pageNumber = pagination.value.jump = 1
  filterTimer = setTimeout(load, 250)
}
watch(() => [filterParams().toString(), recordFilters.pageSize], () => scheduleLoad('工时记录'))
watch(() => [userFilters.keyword, userFilters.showInactive, userFilters.pageSize, ...Object.values(userColumns), ...Object.values(userSort), ...Object.values(userExcluded).map(v => v.join('\u0000'))], () => scheduleLoad('用户管理'))
watch(() => [taskFilters.keyword, taskFilters.name, taskFilters.pageSize, taskSort.name, taskExcluded.name.join('\u0000')], () => scheduleLoad('通用设置'))
watch(() => [statsFilters.year, statsFilters.showInactive], () => scheduleLoad('首页总览'))
function reset() {
  if(props.page === '用户管理') {
    Object.assign(userFilters, {keyword:'', showInactive:true})
    for(const key of Object.keys(userColumns)) { userColumns[key]=''; userSort[key]='none'; userExcluded[key]=[] }
  }
  else {
    for(const parts of [recordFilters.start,recordFilters.end]) Object.assign(parts,{year:'',month:'',day:''})
    for(const field of ['name','project','task_type','description','remark','hours_min','hours_max','code_min','code_max','keyword']) recordFilters[field]=''
    for(const field of Object.keys(recordExcluded)) recordExcluded[field]=[]
    recordFilters.showInactive=true
  }
  scheduleLoad(props.page)
}
function goToPage(value) {
  selected.value = []
  const table = pagination.value
  table.pageNumber = table.jump = clampPage(value,rowTotal.value,table.pageSize)
  load()
}
onUnmounted(() => { clearTimeout(filterTimer); clearInterval(exportTimer); generation++; resolveConfirmation?.(false); emit('export-state',false) })
function openEditor(row) {
  error.value = ''
  if(!row && props.user.role === 'admin' && !personOptions.value.length) { notify('请先添加普通用户，再新增工时','error'); return }
  oldYear.value = row ? Number(row.work_date.slice(0,4)) : null
  editor.value = row ? row.id : 'new'
  Object.assign(record, row ? {user_id:row.user_id, work_date:row.work_date, project:row.project, task_type:row.task_type, description:row.description, hours:row.hours, code_lines:row.code_lines, remark:row.remark} : {user_id:props.user.role === 'admin' ? (users.value.find(u => u.role !== 'admin' && u.is_active)?.id ?? personOptions.value[0]?.value) : props.user.id, work_date:today, project:'',task_type:taskTypes.value[0],description:'',hours:8,code_lines:0,remark:''})
}
async function saveRecord() {
  await run(async () => {
    const body = {...record, user_id:Number(record.user_id), hours:Number(record.hours), code_lines:Number(record.code_lines)}
    statsCache.clear()
    await request(editor.value === 'new' ? 'records' : 'records/' + oldYear.value + '/' + editor.value, editor.value === 'new' ? 'POST' : 'PUT', body)
    editor.value = null
    notice.value = '工时已保存'
  })
  if(!error.value) await load()
}
async function remove(row) {
  if(!await ask('确定删除这条工时记录？')) return
  statsCache.clear()
  await run(() => request('records/' + row.work_date.slice(0,4) + '/' + row.id, 'DELETE'), '工时已删除')
  if(!error.value) await load()
}
async function deleteSelected(disableUsers = false) {
  const targets = disableUsers ? selectedActiveUsers.value : selectedRows.value
  if(!targets.length || busy.value) return
  const page = props.page, isUsers = page === '用户管理', isTasks = page === '通用设置'
  const keys = targets.map(rowKey)
  const prompt = disableUsers ? '确定批量停用选中的 '+targets.length+' 个正常账号？账号和历史工时将保留。'
    : isUsers ? '确定永久删除选中的 '+targets.length+' 个账号？这些账号的所有工时记录也会删除，无法恢复。'
    : isTasks ? '如果删除选中的 '+targets.length+' 项任务（'+targets.map(t => t.name).join('、')+'），则所有与这些任务相关的工时记录全都会被删除，确定要删除吗？'
    : '确定删除选中的 '+targets.length+' 条工时记录？'
  if(!await ask(prompt)) return
  const suffix = isUsers && !disableUsers ? '/permanent' : ''
  let deleted = 0, expired = false
  const failed = []
  await run(async () => {
    for(let index=0; index<targets.length; index++) {
      try {
        await request((isUsers ? 'users/' : isTasks ? 'tasks/' : 'records/')+keys[index]+suffix, 'DELETE')
        deleted++
      } catch(e) {
        failed.push(keys[index])
        if(e.status === 401 || !e.status || e.status >= 500) {
          failed.push(...keys.slice(index+1))
          if(e.status === 401) { expired = true; emit('expired') }
          break
        }
      }
    }
    statsCache.clear()
    if(props.page === page) selected.value = failed
  })
  if(!expired) await load()
  const action = disableUsers ? '停用账号' : isUsers ? '删除账号及相关工时' : isTasks ? '删除任务及相关工时' : '删除记录'
  notify(failed.length ? '已'+action+' '+deleted+' 项，'+failed.length+' 项失败，可重试' : '已'+action+' '+deleted+' 项', failed.length ? 'error' : 'success')
}
async function userAction(target, action) {
  const [suffix, method, message, success] = {
    disable: ['', 'DELETE', '停用后该用户不能登录，历史工时仍保留。确定继续？', '用户已停用'],
    enable: ['/enable', 'POST', '确定启用该用户？启用后可使用原密码登录。', '用户已启用'],
    reset: ['/reset-password', 'POST', '确定将密码重置为123456？该用户已有登录将失效。', '密码已重置为123456'],
    delete: ['/permanent', 'DELETE', '确定永久删除账号“'+target.username+'”？该账号的所有工时记录也会删除，无法恢复。', '账号及相关工时已删除'],
  }[action]
  if(!await ask(message)) return
  statsCache.clear()
  await run(() => request('users/' + target.id + suffix, method), success)
  if(!error.value) await load()
}
async function addUser() {
  await run(async () => { await request('users','POST',{username:newUsername.value,name:newName.value || undefined}); addingUser.value = false; newUsername.value = ''; newName.value = ''; notice.value = '用户已添加' })
  if(!error.value) await load()
}
async function saveProfile() {
  await run(async () => { emit('updated', await request('profile','PUT',profile)); notice.value = '个人信息已保存' })
}
function openExport() {
  exportYear.value = currentYear
  exportDialog.value = true
}
function formatBytes(bytes) {
  return bytes >= 1048576 ? (bytes / 1048576).toFixed(2) + ' MB' : Math.max(1, Math.round(bytes / 1024)) + ' KB'
}
async function exportFile() {
  if(exporting.value) return
  if(!Number.isInteger(exportYear.value) || exportYear.value < 1900 || exportYear.value > 2100) return
  const selectedYear = exportYear.value
  const includeInactive = exportIncludeInactive.value
  exportDialog.value = false
  exporting.value = true
  exportProgress.value = 6
  exportStage.value = '正在计算全年统计并生成 Excel 文件…'
  exportDetail.value = '正在汇总年度工时与饱和度公式'
  emit('export-state',true)
  clearInterval(exportTimer)
  const startedAt = Date.now()
  // 服务端计算阶段：按渐近曲线平滑推进至 72%，避免卡死在 0% 或提前假满 100%
  exportTimer = setInterval(() => {
    const elapsed = (Date.now() - startedAt) / 1000
    const target = 6 + 66 * (1 - Math.exp(-elapsed / 4.2))
    if (exportProgress.value < target) exportProgress.value = Math.min(72, target)
  }, 140)
  try {
    const response = await fetch('/api/export?' + new URLSearchParams({year:selectedYear,include_inactive:includeInactive}),{credentials:'same-origin',signal:AbortSignal.timeout(600000)})
    clearInterval(exportTimer)
    if(!response.ok) {
      let data; try { data = await response.json() } catch { throw new Error('导出服务响应异常') }
      const e = new Error(typeof data.detail === 'string' ? data.detail : '导出失败')
      e.status = response.status; throw e
    }
    exportProgress.value = Math.max(exportProgress.value, 76)
    exportStage.value = '正在接收导出文件…'
    const totalBytes = Number(response.headers.get('Content-Length')) || 0
    let blob
    if (response.body?.getReader) {
      const reader = response.body.getReader()
      const chunks = []
      let received = 0
      while (true) {
        const { done, value } = await reader.read()
        if (done) break
        chunks.push(value)
        received += value.byteLength
        if (totalBytes > 0) {
          exportProgress.value = Math.min(97, 76 + (received / totalBytes) * 21)
          exportDetail.value = `已接收 ${formatBytes(received)} / ${formatBytes(totalBytes)}`
        } else {
          exportProgress.value = Math.min(95, exportProgress.value + 3)
          exportDetail.value = `已接收 ${formatBytes(received)}`
        }
      }
      blob = new Blob(chunks, { type: response.headers.get('Content-Type') || 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' })
    } else {
      blob = await response.blob()
    }
    if(!blob.size) throw new Error('导出文件为空，请重试')
    exportProgress.value = 100
    exportStage.value = '导出完成，正在保存文件…'
    exportDetail.value = `文件大小 ${formatBytes(blob.size)}`
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a'); a.href = url; a.download = 'worktime-' + selectedYear + '.xlsx'
    document.body.appendChild(a); a.click(); a.remove()
    setTimeout(() => URL.revokeObjectURL(url),30000)
    await new Promise(resolve => setTimeout(resolve, 340))
    notify('年度统计文件已导出')
  } catch(e) {
    notify(e.name === 'TimeoutError' ? '导出超过10分钟，请稍后重试或检查服务日志' : e.message,'error')
    if(e.status === 401) emit('expired')
  } finally { clearInterval(exportTimer); exporting.value = false; emit('export-state',false) }
}
watch(() => props.page, () => { selected.value = []; editor.value = null; taskEditor.value = null; addingUser.value = false; exportDialog.value = false; Object.assign(profile, {name:props.user.name,position:props.user.position}); load() })
onMounted(async () => {
  await run(async () => { taskTypes.value = (await request('options')).task_types })
  await load()
  emit('ready')
})
function resetPageScroll() {
  window.scrollTo(0, 0)
}
</script>

<template>
  <section class="business">
    <Transition name="page-fade-rise" mode="out-in" @after-leave="resetPageScroll">
      <div v-if="page === '账户管理'" key="账户管理" class="form-page">
        <slot name="account" />
      </div>
      <div v-else-if="page === '个人信息'" key="个人信息" class="form-page">
    <form class="profile-form" @submit.prevent="saveProfile">
      <h2 class="panel-title">基本信息</h2>
      <p class="subtitle">完善姓名与职位，便于工时统计。</p>
      <label for="fixed-account">登录账号</label><input id="fixed-account" :value="user.username" disabled />
      <p class="field-help">账号不可修改。</p>
      <label for="profile-name">姓名</label><input id="profile-name" v-model="profile.name" required maxlength="80" />
      <label for="profile-position">职位</label><input id="profile-position" v-model="profile.position" required maxlength="80" />
      <button class="primary submit" :disabled="busy">保存修改</button>
    </form>
    <aside class="form-aside">
      <h2>关于个人信息</h2>
      <ul>
        <li>登录账号由管理员统一开通，不能自行修改。</li>
        <li>姓名会显示在工时记录与统计报表中。</li>
        <li>职位用于区分岗位，请与实际保持一致。</li>
      </ul>
    </aside>
    </div>
    <div v-else-if="page" :key="page" class="business-panel" :class="{ 'overview-page': page === '首页总览' }">
    <template v-if="page === '通用设置' && user.role === 'admin'">
      <form class="settings-form" @submit.prevent="saveSettings"><h2>工时统计设置</h2><div class="form-grid"><label>标准日工时（小时/天）<input v-model.number="settings.standard_hours" type="number" min="0.1" max="24" step="0.1" required /></label><label>年度年假总额（天/人/年）<input v-model.number="settings.annual_leave_days" type="number" min="0" max="365" step="0.5" required /></label></div><button class="primary" :disabled="busy">保存设置</button></form>
      <h2 class="settings-heading">任务设置</h2>
      <p class="subtitle">删除任务会同时删除所有年份中关联的工时记录。</p>
      <div class="filters"><label class="keyword">关键词<input v-model="taskFilters.keyword" placeholder="搜索任务名称" /></label><button type="button" class="text-button" @click="taskFilters.keyword='';taskFilters.name='';taskSort.name='none';taskExcluded.name=[]">重置</button></div>
      <div class="toolbar summary"><span>任务设置 · {{ filteredTasks.length }}条</span><div class="summary-actions"><button class="batch-delete" :disabled="busy || !selectedRows.length" @click="deleteSelected()">批量删除</button><button class="primary" :disabled="busy" @click="taskEditor = 'new'; taskName = ''">添加任务</button></div></div>
      <div class="task-columns"><div v-for="(column,side) in taskColumns" :key="side" class="table-scroll"><table class="tasks-table"><colgroup><col style="width:40px" /><col style="width:52px" /><col /><col style="width:130px" /></colgroup><thead><tr><th class="selection-cell"><input type="checkbox" :checked="column.length > 0 && column.every(t => selected.includes(String(t.id)))" :disabled="busy || !column.length" :aria-label="'全选'+(side ? '右' : '左')+'侧任务'" @change="selected=$event.target.checked ? [...new Set([...selected,...column.map(t => String(t.id))])] : selected.filter(id => !column.some(t => String(t.id) === id))" /></th><th class="serial">序号</th><th><div class="column-heading">任务名称<RecordColumnFilter field="name" label="任务名称" :filters="taskFilters" :sort="taskSort" :excluded="taskExcluded" :options="tasks.map(t => t.name)" /></div></th><th>操作</th></tr></thead>
        <tbody><tr v-for="(task,i) in column" :key="task.id"><td class="selection-cell"><input v-model="selected" type="checkbox" :value="String(task.id)" :disabled="busy" :aria-label="'选择任务'+task.name" /></td><td class="serial">{{ (taskFilters.pageNumber-1)*taskFilters.pageSize + side*Math.ceil(taskRows.length/2)+i+1 }}</td><td :title="task.name">{{ task.name }}</td><td class="actions"><button class="text-button" title="编辑" :disabled="busy" @click="taskEditor = task.id; taskName = task.name">编辑</button><button class="text-button danger" title="删除" :disabled="busy" @click="removeTask(task)">删除</button></td></tr></tbody>
      </table></div></div>
    </template>
    <template v-else-if="page === '用户管理'">
      <p class="page-note">停用用户会保留全部历史工时及账号。</p>
      <div class="filters"><label class="keyword">关键词<input id="user-search" v-model="userFilters.keyword" placeholder="账号、姓名、职位或状态" /></label><label class="checkbox"><input id="users-show-inactive" v-model="userFilters.showInactive" type="checkbox" />显示停用人员</label><button type="button" class="text-button" @click="reset">重置</button></div>
      <div class="toolbar summary"><div class="summary-text"><span class="summary-label">用户管理</span><span class="summary-meta">{{ filteredUsers.length }} 位用户</span></div><div class="summary-actions"><button class="batch-delete batch-disable" :disabled="busy || !selectedActiveUsers.length" @click="deleteSelected(true)">批量停用</button><button class="batch-delete" :disabled="busy || !selectedRows.length" @click="deleteSelected()">批量删除</button><button class="primary" :disabled="busy" @click="addingUser = true">添加用户</button></div></div>
      <div class="table-scroll"><table class="users-table"><colgroup><col style="width:40px" /><col style="width:52px" /><col style="width:30%" /><col /><col /><col /><col /><col style="width:190px" /></colgroup><thead><tr><th class="selection-cell"><input type="checkbox" :checked="allSelected" :indeterminate="selectedRows.length > 0 && !allSelected" :disabled="busy || !selectableRows.length" aria-label="全选当前页普通用户" @change="selectAll($event.target.checked)" /></th><th class="serial" title="序号">序号</th><th v-for="[field,label] in [['username','账号'],['name','姓名'],['position','职位'],['role','角色'],['status','状态']]" :key="field"><div class="column-heading">{{ label }}<RecordColumnFilter :field="field" :label="label" :filters="userColumns" :sort="userSort" :excluded="userExcluded" :options="[...new Set(visibleUsers.map(u => userFields(u)[field]))].sort()" /></div></th><th title="操作">操作</th></tr></thead>
      <tbody><tr v-for="(target,index) in userRows" :key="target.id" :class="{inactive: !target.is_active}">
        <td class="selection-cell"><input v-model="selected" type="checkbox" :value="String(target.id)" :disabled="busy || target.role === 'admin'" :aria-label="'选择用户 '+target.name" /></td>
        <td class="serial" :title="(userFilters.pageNumber-1)*userFilters.pageSize+index+1">{{ (userFilters.pageNumber-1)*userFilters.pageSize+index+1 }}</td><td :title="target.username">{{ target.username }}</td><td :title="target.name">{{ target.name }}</td><td :title="target.position">{{ target.position }}</td><td :title="target.role === 'admin' ? '管理员' : '普通用户'">{{ target.role === 'admin' ? '管理员' : '普通用户' }}</td><td :title="target.is_active ? '正常' : '已停用'">{{ target.is_active ? '正常' : '已停用' }}</td>
        <td class="actions"><template v-if="target.role !== 'admin'"><button class="text-button" title="重置密码" aria-label="重置密码" :disabled="busy" @click="userAction(target,'reset')">重置</button><button class="text-button" :class="target.is_active ? 'disable-button' : 'green-button'" :disabled="busy" @click="userAction(target,target.is_active ? 'disable' : 'enable')">{{ target.is_active ? '停用' : '启用' }}</button><button class="text-button danger" :disabled="busy" @click="userAction(target,'delete')">删除</button></template><span v-else title="固定管理员">固定管理员</span></td>
      </tr></tbody></table></div>
    </template>
    <template v-else-if="page === '工时记录'">
      <form class="filters" @submit.prevent>
        <label class="keyword">关键词<input v-model="recordFilters.keyword" maxlength="200" placeholder="在各列筛选结果中继续搜索" /></label>
        <label v-if="user.role === 'admin'" class="checkbox"><input id="records-show-inactive" v-model="recordFilters.showInactive" type="checkbox" />显示停用人员</label><button type="button" class="text-button" @click="reset">重置</button>
      </form>
      <p class="field-help filter-note">点击表头漏斗设置各列条件；日期范围留空时查询全部年份。</p>
      <p v-if="filterError" class="filter-error" role="status">{{ filterError }}</p>
      <div class="toolbar summary"><div class="summary-text"><span class="summary-label">{{ user.role === 'admin' ? '全员' : '我的' }}工时明细</span><span class="summary-meta">{{ total }} 条 · {{ hours }} 小时</span></div><div class="summary-actions"><button class="batch-delete" :disabled="busy || !selectedRows.length" @click="deleteSelected()">批量删除</button><button v-if="user.role === 'admin'" class="primary" :disabled="exporting" @click="openExport">导出年度统计</button><button class="primary" :disabled="busy" @click="openEditor(null)">新增记录</button></div></div>
      <div class="table-scroll records-scroll" tabindex="0" role="region" aria-label="工时记录，可左右滚动"><table class="records-table"><colgroup><col style="width:40px" /><col style="width:52px" /><col style="width:116px" /><col v-if="user.role === 'admin'" style="width:88px" /><col style="width:166px" /><col style="width:104px" /><col style="width:360px" /><col style="width:84px" /><col style="width:108px" /><col style="width:220px" /><col style="width:132px" /></colgroup>
      <thead><tr><th class="selection-cell"><input type="checkbox" :checked="allSelected" :indeterminate="selectedRows.length > 0 && !allSelected" :disabled="busy || !selectableRows.length" aria-label="全选当前页工时记录" @change="selectAll($event.target.checked)" /></th><th class="serial" title="序号">序号</th>
        <th v-for="[field, label] in sortColumns" :key="field" class="record-heading" :class="{ 'compact-heading':field === 'hours' || field === 'code_lines' }"
            :aria-sort="field === primarySort ? (sort[field] === 'desc' ? 'descending' : 'ascending') : undefined">
          <div class="column-heading">
          {{ label }}
          <RecordColumnFilter :field="field" :label="label" :filters="recordFilters" :sort="sort" :excluded="recordExcluded" :fetch-options="recordOptions" />
          </div>
        </th>
        <th title="备注"><div class="column-heading">备注<RecordColumnFilter field="remark" label="备注" :filters="recordFilters" :excluded="recordExcluded" :fetch-options="recordOptions" /></div></th><th title="操作">操作</th>
      </tr></thead>
      <tbody><tr v-for="(row,index) in rows" :key="row.work_date.slice(0,4) + '-' + row.id" :class="{inactive: !row.is_active}">
        <td class="selection-cell"><input v-model="selected" type="checkbox" :value="row.work_date.slice(0,4)+'/'+row.id" :disabled="busy" :aria-label="'选择 '+row.work_date+' '+row.name+' 的工时记录'" /></td>
        <td class="serial" :title="(recordFilters.pageNumber-1)*recordFilters.pageSize+index+1">{{ (recordFilters.pageNumber-1)*recordFilters.pageSize+index+1 }}</td><td :title="row.work_date">{{ row.work_date }}</td><td v-if="user.role === 'admin'" :title="row.name + (row.is_active ? '' : '（已停用）')">{{ row.name }}<span v-if="!row.is_active" class="sr-only">（已停用）</span></td>
        <td :title="row.project">{{ row.project }}</td><td :title="row.task_type">{{ row.task_type }}</td><td :title="row.description">{{ row.description }}</td><td class="compact-cell" :title="row.hours.toFixed(1)">{{ row.hours.toFixed(1) }}</td><td class="compact-cell" :title="row.code_lines">{{ row.code_lines }}</td><td :title="row.remark || null">{{ row.remark }}</td>
        <td class="actions"><button class="text-button" title="编辑" :disabled="busy" @click="openEditor(row)">编辑</button><button class="text-button danger" title="删除" :disabled="busy" @click="remove(row)">删除</button></td>
      </tr><tr v-if="!rows.length"><td :colspan="user.role === 'admin' ? 11 : 10" class="empty-row">{{ busy ? '正在加载…' : '暂无符合条件的工时记录' }}</td></tr></tbody></table></div>
    </template>
    <template v-else-if="page === '首页总览' && user.role === 'admin'">
      <div class="filters overview-filters"><label>统计年份<input v-model.number="statsFilters.year" type="number" min="1900" max="2100" /></label><label class="checkbox"><input v-model="statsFilters.showInactive" type="checkbox" />显示停用人员</label></div>
      <template v-if="stats">
        <dl class="overview-totals" aria-label="年度统计摘要">
          <div v-if="teamYearlySummary" class="overview-kpi-hero" :data-tone="saturationStatus(teamYearlySummary.saturation).tone">
            <dt>
              团队年度饱和度
              <span class="kpi-pill">{{ saturationStatus(teamYearlySummary.saturation).text }}</span>
            </dt>
            <dd>{{ (teamYearlySummary.saturation * 100).toFixed(1) }}<small>%</small></dd>
            <p class="kpi-sub">标准工时 {{ teamYearlySummary.expectedHours.toLocaleString('zh-CN', { maximumFractionDigits: 1 }) }} 小时</p>
          </div>
          <div><dt>实际工时</dt><dd>{{ stats.totalHours.toLocaleString('zh-CN', { maximumFractionDigits: 1 }) }} <small>小时</small></dd></div>
          <div><dt>统计人数</dt><dd>{{ stats.peopleCount.toLocaleString('zh-CN') }} <small>人</small></dd></div>
          <div><dt>项目数量</dt><dd>{{ stats.projectCount.toLocaleString('zh-CN') }} <small>个</small></dd></div>
          <div><dt>有效代码行</dt><dd>{{ stats.totalCodeLines.toLocaleString('zh-CN') }} <small>行</small></dd></div>
        </dl>
        <p class="field-help overview-note">饱和度：低于80%为黄色，80%–100%为绿色，高于100%为红色。年假计入实际工时，不计入项目投入和有效代码行。</p>
        <div class="overview-body">
          <div class="charts-grid">
            <StatChart id="chart-team-trend" title="团队月度饱和度" :rows="stats.teamMonthly" label="month" value="saturation" kind="line" unit="%" />
            <StatChart id="chart-task-share" title="任务类型工时占比" :rows="stats.tasks" label="taskType" value="share" kind="bar" unit="%" />
            <StatChart id="chart-monthly-hours" title="月度实际工时" :rows="stats.teamMonthly" label="month" value="actualHours" kind="bar" unit="小时" />
            <StatChart id="chart-project-hours" title="项目投入工时（不含年假）" :rows="stats.projects" label="project" value="hours" kind="bar" unit="小时" />
            <StatChart id="chart-personal-yearly" title="个人年度饱和度" :rows="stats.personalYearly" label="person" value="saturation" kind="bar" unit="%" />
            <StatChart id="chart-personal-monthly" title="个人月度饱和度" :rows="personalMonthRows" label="person" value="saturation" kind="bar" unit="%"><template #controls><label class="month-control">月份<ThemeSelect v-model="statsFilters.month" :options="monthOptions" label="个人月度饱和度月份" /></label></template></StatChart>
            <StatChart id="chart-project-code" title="项目有效代码行" :rows="stats.projects" label="project" value="codeLines" kind="bar" unit="行" />
          </div>
          <aside class="overview-aside" aria-label="图表目录与年度洞察">
            <section class="aside-card">
              <h3>图表快捷目录</h3>
              <nav class="chart-toc" aria-label="总览图表目录">
                <button v-for="item in overviewAnchors" :key="item.id" type="button"
                        :class="{ active: activeChartId === item.id }" @click="jumpToChart(item.id)">
                  {{ item.label }}
                </button>
              </nav>
            </section>
            <section v-if="overviewInsights" class="aside-card">
              <h3>年度自动洞察</h3>
              <div class="insight-list">
                <div class="insight-item">
                  <span>饱和度峰值月份</span>
                  <strong>{{ overviewInsights.peakMonth ? overviewInsights.peakMonth.month + ' · ' + overviewInsights.peakMonth.saturation : '暂无数据' }}</strong>
                </div>
                <div class="insight-item">
                  <span>投入最高项目</span>
                  <strong :title="overviewInsights.topProject?.name">{{ overviewInsights.topProject ? overviewInsights.topProject.name : '暂无数据' }}</strong>
                  <small v-if="overviewInsights.topProject">{{ overviewInsights.topProject.hours }} 小时（占项目总投入 {{ overviewInsights.topProject.share }}）</small>
                </div>
                <div class="insight-item" :class="{ warn: overviewInsights.load.high > 0 || overviewInsights.load.low > 0 }">
                  <span>人员年度负荷分布</span>
                  <div class="load-chips">
                    <em class="chip-high">超负荷 {{ overviewInsights.load.high }}</em>
                    <em class="chip-ok">健康 {{ overviewInsights.load.ok }}</em>
                    <em class="chip-low">偏低 {{ overviewInsights.load.low }}</em>
                  </div>
                </div>
              </div>
            </section>
          </aside>
        </div>

      </template>
      <p v-else-if="busy" class="empty-row">正在加载统计数据…</p>
      <p v-else-if="!error" class="empty-row">该年度暂无可统计的工时记录</p>
    </template>
    <div v-if="page === '工时记录' || page === '用户管理' || page === '通用设置'" class="pagination">
      <label class="page-size">每页<ThemeSelect v-model="pagination.pageSize" :options="sizeOptions" label="每页条数" /></label>
      <span class="pagination-total">共 {{ rowTotal }} 条</span>
      <div class="pagination-pages">
        <button class="page-button" :disabled="busy || pagination.pageNumber <= 1" @click="goToPage(pagination.pageNumber-1)">上一页</button>
        <span class="page-indicator">{{ pagination.pageNumber }} / {{ pageCount }}</span>
        <button class="page-button" :disabled="busy || pagination.pageNumber >= pageCount" @click="goToPage(pagination.pageNumber+1)">下一页</button>
      </div>
      <form class="pagination-jump" @submit.prevent="goToPage(pagination.jump)"><label>跳至<input v-model.number="pagination.jump" type="number" min="1" :max="pageCount" required />页</label><button class="page-button" :disabled="busy">跳转</button></form>
    </div>
    </div>
    </Transition>
    <ThemeDialog :open="editor !== null || addingUser" labelledby="dialog-title" @close="!busy && (editor = null, addingUser = false)">
        <div class="toolbar"><h2 id="dialog-title">{{ addingUser ? '添加用户' : editor === 'new' ? '新增工时' : '编辑工时' }}</h2><button :disabled="busy" class="close-button" type="button" aria-label="关闭窗口" title="关闭" @click="editor = null; addingUser = false"><span aria-hidden="true">×</span></button></div>
        <form v-if="addingUser" @submit.prevent="addUser">
          <label for="new-user">用户名</label><input id="new-user" v-model="newUsername" required pattern="[A-Za-z]+" maxlength="64" placeholder="zhangsan" />
          <label for="new-name">姓名</label><input id="new-name" v-model="newName" maxlength="80" placeholder="请输入姓名" /><p class="field-help">账号使用姓名全拼，初始密码为 123456，职位为普工。</p><button class="primary submit" :disabled="busy">添加用户</button>
        </form>
        <form v-else @submit.prevent="saveRecord">
          <label v-if="user.role === 'admin'">填报人<ThemeSelect v-model="record.user_id" :options="personOptions" label="填报人" /></label>
          <div class="form-grid"><ThemeDatePicker v-model="record.work_date" :today="today" />
          <RecordHistoryField v-model="record.project" field="project" label="所属项目" :user-id="record.user_id" :suggest="editor !== null" :maxlength="200" required />
          <label>任务类型<ThemeSelect v-model="record.task_type" :options="typeOptions" label="任务类型" /></label>
          <label>花费工时<input v-model.number="record.hours" type="number" min="0" max="24" step="0.1" required /></label>
          <label>有效代码行<input v-model.number="record.code_lines" type="number" min="0" max="10000000" step="1" required /></label></div>
          <RecordHistoryField v-model="record.description" field="description" label="任务描述" :user-id="record.user_id" :suggest="editor !== null" :maxlength="4000" multiline required />
          <RecordHistoryField v-model="record.remark" field="remark" label="备注" :user-id="record.user_id" :suggest="editor !== null" :maxlength="2000" multiline />
          <button class="primary submit" :disabled="busy">保存工时</button>
        </form>
    </ThemeDialog>
    <ThemeDialog :open="taskEditor !== null" labelledby="task-title" @close="!busy && (taskEditor = null)"><div class="toolbar"><h2 id="task-title">{{ taskEditor === 'new' ? '添加任务' : '编辑任务' }}</h2><button class="close-button" type="button" aria-label="关闭窗口" title="关闭" :disabled="busy" @click="taskEditor = null"><span aria-hidden="true">×</span></button></div><form @submit.prevent="saveTask"><label for="task-name">任务名称</label><input id="task-name" v-model="taskName" required maxlength="80" /><button class="primary submit" :disabled="busy">保存任务</button></form></ThemeDialog>
    <ThemeDialog :open="exportDialog" labelledby="export-year-title" @close="exportDialog = false">
      <div class="toolbar"><h2 id="export-year-title">选择年度统计年份</h2><button type="button" class="close-button" aria-label="关闭" @click="exportDialog = false">×</button></div>
      <form @submit.prevent="exportFile">
        <div class="export-options">
          <label for="export-year">导出年份<input id="export-year" v-model.number="exportYear" type="number" min="1900" max="2100" required /></label>
          <label class="checkbox"><input v-model="exportIncludeInactive" type="checkbox" />包含停用人员</label>
        </div>
        <p class="field-help">导出所选年份的完整年度统计。导出设置独立于浏览页面的筛选。</p>
        <div class="confirmation-actions"><button type="button" class="cancel-button" @click="exportDialog = false">取消</button><button class="primary">导出年度统计</button></div>
      </form>
    </ThemeDialog>
    <ThemeDialog :open="exporting" labelledby="export-progress-title">
      <section class="export-progress" aria-busy="true">
        <div class="export-progress-head">
          <h2 id="export-progress-title">正在导出年度统计</h2>
          <span class="export-percent">{{ Math.round(exportProgress) }}%</span>
        </div>
        <p class="export-stage" role="status">{{ exportStage }}</p>
        <div class="export-bar-track" role="progressbar" aria-label="年度统计导出进度" aria-valuemin="0" aria-valuemax="100" :aria-valuenow="Math.round(exportProgress)">
          <div class="export-bar-fill" :class="{ active: exportProgress < 100 }" :style="{ width: exportProgress + '%' }"></div>
        </div>
        <p class="export-detail">{{ exportDetail }}</p>
        <p class="field-help">数据较多时可能需要几分钟，请勿刷新或关闭页面，完成后将自动下载。</p>
      </section>
    </ThemeDialog>
    <ThemeDialog :open="confirmationOpen" labelledby="confirmation-title" @close="answer(false)"><h2 id="confirmation-title">请确认操作</h2><p class="confirmation-message">{{ confirmation }}</p><div class="confirmation-actions"><button class="cancel-button" @click="answer(false)">取消</button><button class="primary" @click="answer(true)">确定</button></div></ThemeDialog>
  </section>
</template>

<style scoped>
.business {
  min-width: 0;
}

.business-panel {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 0;
}

/* 总览页沿用原有的块级流与元素外边距，不参与列表页的间隔 */
.business-panel.overview-page {
  display: block;
}

/* ---------- 页面切换过渡（方案 A：轻浮现淡入） ---------- */
.page-fade-rise-leave-active {
  transition: opacity .09s ease-out;
  will-change: opacity;
}

.page-fade-rise-leave-to {
  opacity: 0;
}

.page-fade-rise-enter-active {
  transition: opacity .19s cubic-bezier(.22, 1, .36, 1), transform .19s cubic-bezier(.22, 1, .36, 1);
  will-change: transform, opacity;
}

.page-fade-rise-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

@media (prefers-reduced-motion: reduce) {
  .page-fade-rise-leave-active,
  .page-fade-rise-enter-active {
    transition: none;
    transform: none;
    will-change: auto;
  }
}

.page-note {
  margin: 2px 0 -2px;
  color: var(--muted);
  font-size: 12.5px;
}

.filter-note {
  margin: -6px 0 -2px;
}

/* ---------- 筛选卡片 ---------- */
.filters {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 10px 14px;
  margin: 0;
  padding: 13px 16px;
  border: 1px solid var(--card-hairline);
  border-radius: var(--r-card);
  background: var(--card-bg);
  background-clip: padding-box;
  box-shadow: var(--shadow-card);
  transition: border-color .2s ease;
}

.filters:hover {
  border-color: var(--card-hairline-hover);
}

.filters label {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin: 0;
  min-width: 0;
  color: var(--muted);
  font-size: 12px;
  font-weight: 500;
}

.filters .keyword {
  flex: 1 1 260px;
  min-width: 200px;
}

.filters .checkbox {
  flex-direction: row;
  align-items: center;
  gap: 7px;
  min-height: var(--h-control);
  margin-left: auto;
  color: var(--ink-2);
  font-size: 13px;
  font-weight: 500;
  white-space: nowrap;
}

.filters input {
  height: var(--h-control);
  font-size: 13.5px;
}

.filters input[type=number] {
  width: 108px;
}

.filters input[type=checkbox] {
  width: 15px;
  height: 15px;
  min-height: 0;
  margin: 0;
  padding: 0;
  accent-color: var(--sage);
}

.filters > .text-button {
  height: var(--h-control);
  padding: 0 10px;
}

.filters:not(:has(.checkbox)) > .text-button:last-child {
  margin-left: auto;
}

.filter-error {
  margin: -4px 0 0;
  color: var(--danger);
  font-size: 12.5px;
}

/* ---------- 工具栏 ---------- */
.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin: 0;
}

.summary {
  padding: 10px 16px;
  border: 1px solid var(--card-hairline);
  border-radius: var(--r-card);
  background: linear-gradient(180deg, rgb(250 253 246 / .96) 0%, rgb(241 246 233 / .92) 100%);
  background-clip: padding-box;
  box-shadow: var(--shadow-card);
}

.summary-text {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 4px 10px;
}

.summary-label {
  color: var(--ink);
  font-size: 13.5px;
  font-weight: 700;
}

.summary-meta {
  color: var(--muted);
  font-size: 12.5px;
  font-variant-numeric: tabular-nums;
}

.summary-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}

.summary-actions .primary,
.batch-delete {
  height: 34px;
  padding: 0 15px;
  font-size: 13px;
}

.batch-delete {
  display: inline-flex;
  align-items: center;
  border: 1px solid var(--danger-line);
  border-radius: var(--r-sm);
  background: var(--surface);
  color: var(--danger);
  font-weight: 600;
  transform: translateY(0);
  transition: transform .18s cubic-bezier(.22, 1, .36, 1), background .15s, border-color .15s, box-shadow .18s;
}

.batch-delete:hover:not(:disabled) {
  background: var(--danger-soft);
  border-color: #e4b3a9;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px #b23c2c1c;
}

.batch-delete:active:not(:disabled) {
  transform: translateY(0);
}

.batch-disable {
  border-color: var(--warn-line);
  color: var(--warn);
}

.batch-disable:hover:not(:disabled) {
  background: var(--warn-soft);
  border-color: #e3cd9c;
  box-shadow: 0 4px 10px #8a62181c;
}

.table-scroll{overflow-x:auto;border:1px solid var(--card-hairline);border-radius:var(--r-card);background:var(--surface);background-clip:padding-box;box-shadow:var(--shadow-card)}
table{border-collapse:separate;border-spacing:0;width:100%;font-size:14px;font-variant-numeric:tabular-nums}
.records-scroll{width:100%;min-width:0;overflow-x:auto}
.records-table{table-layout:fixed;min-width:1470px}
.users-table{table-layout:fixed;min-width:840px}

th,td{padding:8px 12px;border-right:1px solid #e2e9e4;border-bottom:1px solid #e2e9e4;text-align:left;line-height:1.45}
.compact-cell{padding-inline:8px}
.record-heading{padding-inline:8px}
.compact-heading{padding-inline:4px}
.column-heading{display:flex;align-items:center;gap:2px;flex-wrap:nowrap;white-space:nowrap}

th{background:var(--sage-dark);color:#fff;font-weight:500;white-space:nowrap;position:sticky;top:0;z-index:2;height:40px}
td:not(.actions,.empty-row){overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
tbody tr{background:#fff;transition:background .12s}
tbody tr:nth-child(even){background:#f5f8f1}
tbody tr:hover{background:#e8f0e5}
tbody tr.inactive{background:#fff4ce}
tbody tr.inactive:hover{background:#ffebb0}
.serial{position:sticky;left:0;width:52px;min-width:52px;max-width:52px;text-align:center;background:inherit;z-index:1;padding:8px 6px}
th.serial{background:var(--sage-dark);z-index:3}
.selection-cell{position:sticky;left:0;width:40px;text-align:center;background:inherit;z-index:1;padding:8px}
th.selection-cell{background:var(--sage-dark);z-index:3}
.selection-cell input{width:16px;height:16px;margin:auto;cursor:pointer;accent-color:#287646}
.selection-cell input:disabled{cursor:default}
.records-table .serial,.users-table .serial{left:40px}
.actions{white-space:nowrap}
td .text-button{display:inline-block;background:var(--action-50);color:var(--action-dark);border-radius:6px;padding:4px 10px;margin:1px;font-size:13px;text-decoration:none;transform:translateY(0);transition:transform .18s cubic-bezier(.22,1,.36,1),background .15s,color .15s,box-shadow .18s}
td .text-button:hover:not(:disabled){background:var(--action-100);color:#205c24;text-decoration:none;transform:translateY(-2px);box-shadow:0 3px 8px #2f703324}
td .text-button:active:not(:disabled){transform:translateY(0)}
td .text-button.disable-button{background:var(--warn-soft);color:var(--warn)}
td .text-button.disable-button:hover:not(:disabled){background:#f7e8c4;color:#6e4c10;box-shadow:0 3px 8px #8a621824}
td .text-button.green-button{background:var(--action);color:#fff}
td .text-button.green-button:hover:not(:disabled){background:var(--action-dark);color:#fff;box-shadow:0 4px 10px #2f703338}
td .text-button.danger{background:#fde7e4;color:#b33529;margin-left:5px}
td .text-button.danger:hover:not(:disabled){background:#fad6d0;color:#92261c;box-shadow:0 3px 8px #b3352924}
.empty-row{text-align:center;padding:26px;color:var(--muted)}
/* ---------- 分页 ---------- */
.pagination {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: flex-end;
  gap: 8px 12px;
  margin: 2px 0 0;
  color: var(--muted);
  font-size: 12.5px;
  font-variant-numeric: tabular-nums;
}

.pagination label,
.pagination form {
  display: flex;
  align-items: center;
  gap: 6px;
  margin: 0;
  color: var(--muted);
  font-size: 12.5px;
  font-weight: 500;
}

.pagination :deep(.theme-select) {
  width: 84px;
}

.pagination :deep(.select-trigger) {
  height: 32px;
  padding: 0 9px;
  font-size: 12.5px;
}

.pagination-total {
  padding-right: 2px;
}

.pagination-pages {
  display: flex;
  align-items: center;
  gap: 6px;
}

.page-indicator {
  min-width: 58px;
  color: var(--ink-2);
  font-weight: 600;
  text-align: center;
}

.page-button {
  height: 32px;
  padding: 0 11px;
  border: 1px solid var(--line-strong);
  border-radius: var(--r-sm);
  background: var(--surface);
  color: var(--ink-2);
  font-size: 12.5px;
  font-weight: 600;
  transform: translateY(0);
  transition: transform .18s cubic-bezier(.22, 1, .36, 1), background .15s, border-color .15s, color .15s, box-shadow .18s;
}

.page-button:hover:not(:disabled) {
  border-color: var(--action-200);
  background: var(--action-50);
  color: var(--action-dark);
  transform: translateY(-2px);
  box-shadow: 0 3px 8px #2f70331a;
}

.page-button:active:not(:disabled) {
  transform: translateY(0);
}

.pagination-jump input {
  width: 56px;
  height: 32px;
  min-height: 0;
  padding: 0 8px;
  font-size: 12.5px;
  text-align: center;
}

/* ---------- 表单页 ---------- */
.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0 18px;
}

.overview-filters{align-items:center;gap:12px 24px;margin:0 0 14px;padding:11px 16px}
.overview-filters label{flex-direction:row;align-items:center;gap:10px;color:var(--ink-2);font-size:13px;white-space:nowrap}
.overview-filters .checkbox{margin:0;min-height:var(--h-control)}
.overview-totals{display:grid;grid-template-columns:1.28fr repeat(4,minmax(0,1fr));gap:16px;margin:2px 0 4px;font-variant-numeric:tabular-nums}
.overview-totals>div{position:relative;display:flex;flex-direction:column;justify-content:space-between;gap:10px;min-width:0;min-height:112px;padding:18px 20px;border:1px solid var(--card-hairline);border-radius:var(--r-card);background:var(--card-bg);background-clip:padding-box;box-shadow:var(--shadow-card);transition:transform .24s cubic-bezier(.22,1,.36,1),box-shadow .24s cubic-bezier(.22,1,.36,1),border-color .2s ease}
.overview-totals>div:hover{border-color:var(--card-hairline-hover);box-shadow:var(--shadow-card-hover);transform:translateY(-2px)}
.overview-totals .overview-kpi-hero{gap:6px;border-color:rgb(38 120 70 / .14);background:linear-gradient(160deg,rgb(255 255 255 / .97) 0%,rgb(239 247 234 / .92) 100%);box-shadow:0 1px 2px rgb(24 58 37 / .04),0 8px 20px -4px rgb(31 87 52 / .08),0 18px 38px -10px rgb(24 58 37 / .09),var(--card-highlight)}
.overview-totals .overview-kpi-hero:hover{border-color:rgb(38 120 70 / .22);box-shadow:0 2px 5px rgb(24 58 37 / .05),0 12px 26px -6px rgb(31 87 52 / .11),0 24px 46px -12px rgb(24 58 37 / .13),inset 0 1px 0 rgb(255 255 255 / .96)}
.overview-totals .overview-kpi-hero[data-tone="low"]{border-color:rgb(156 114 28 / .16);background:linear-gradient(160deg,rgb(255 255 255 / .97) 0%,rgb(252 245 224 / .92) 100%);box-shadow:0 1px 2px rgb(74 52 12 / .04),0 8px 20px -4px rgb(138 98 24 / .08),0 18px 38px -10px rgb(74 52 12 / .08),var(--card-highlight)}
.overview-totals .overview-kpi-hero[data-tone="low"]:hover{border-color:rgb(156 114 28 / .25);box-shadow:0 2px 5px rgb(74 52 12 / .05),0 12px 26px -6px rgb(138 98 24 / .11),0 24px 46px -12px rgb(74 52 12 / .12),inset 0 1px 0 rgb(255 255 255 / .96)}
.overview-totals .overview-kpi-hero[data-tone="high"]{border-color:rgb(178 60 44 / .16);background:linear-gradient(160deg,rgb(255 255 255 / .97) 0%,rgb(253 238 234 / .92) 100%);box-shadow:0 1px 2px rgb(78 24 18 / .04),0 8px 20px -4px rgb(178 60 44 / .08),0 18px 38px -10px rgb(78 24 18 / .08),var(--card-highlight)}
.overview-totals .overview-kpi-hero[data-tone="high"]:hover{border-color:rgb(178 60 44 / .25);box-shadow:0 2px 5px rgb(78 24 18 / .05),0 12px 26px -6px rgb(178 60 44 / .11),0 24px 46px -12px rgb(78 24 18 / .12),inset 0 1px 0 rgb(255 255 255 / .96)}
.overview-totals dt{display:flex;align-items:center;gap:8px;color:var(--ink-2);font-size:12.5px;font-weight:600;letter-spacing:.01em}
.overview-totals dt::before{content:"";width:7px;height:7px;border-radius:50%;background:var(--sage-light);box-shadow:0 0 0 3px rgb(87 134 106 / .14);flex:none}
.overview-totals .overview-kpi-hero[data-tone="ok"] dt::before{background:#267846;box-shadow:0 0 0 3px rgb(38 120 70 / .15)}
.overview-totals .overview-kpi-hero[data-tone="low"] dt::before{background:#b59842;box-shadow:0 0 0 3px rgb(181 152 66 / .18)}
.overview-totals .overview-kpi-hero[data-tone="high"] dt::before{background:#d32f2f;box-shadow:0 0 0 3px rgb(211 47 47 / .15)}
.overview-totals>div:nth-child(2) dt::before{background:#4e8a75;box-shadow:0 0 0 3px rgb(78 138 117 / .14)}
.overview-totals>div:nth-child(3) dt::before{background:#5f8f4d;box-shadow:0 0 0 3px rgb(95 143 77 / .14)}
.overview-totals>div:nth-child(4) dt::before{background:#477960;box-shadow:0 0 0 3px rgb(71 121 96 / .14)}
.overview-totals>div:nth-child(5) dt::before{background:#3b664e;box-shadow:0 0 0 3px rgb(59 102 78 / .14)}
.kpi-pill{margin-left:auto;padding:1px 8px;border:1px solid rgb(36 104 62 / .14);border-radius:var(--r-pill);background:rgb(226 240 230 / .85);color:#1f5f38;font-size:11px;font-weight:600;line-height:1.55}
.overview-kpi-hero[data-tone="low"] .kpi-pill{border-color:rgb(130 98 19 / .18);background:rgb(245 234 208 / .9);color:#785810}
.overview-kpi-hero[data-tone="high"] .kpi-pill{border-color:rgb(168 46 36 / .18);background:rgb(250 225 220 / .9);color:#9e2a20}
.overview-totals dd{margin:2px 0 0;color:var(--ink);font-size:clamp(21px,2.2vw,28px);line-height:1.18;letter-spacing:-.02em;font-weight:700;overflow-wrap:anywhere}
.overview-totals .overview-kpi-hero dd{margin-top:4px;font-size:clamp(24px,2.4vw,31px);letter-spacing:-.025em}
.overview-totals small{margin-left:4px;color:var(--muted);font-size:12px;font-weight:500;letter-spacing:0;white-space:nowrap}
.kpi-sub{margin-top:2px;color:var(--muted);font-size:11.5px;line-height:1.4}
.overview-note{margin:10px 0 12px}
.overview-body{display:grid;grid-template-columns:minmax(0,1fr) 296px;gap:18px;align-items:start}
.charts-grid{display:flex;flex-direction:column;gap:16px;min-width:0}
.charts-grid :deep(.chart-section){scroll-margin-top:18px}
.overview-aside{position:sticky;top:18px;display:flex;flex-direction:column;gap:14px;min-width:0}
.aside-card{padding:16px 18px;border:1px solid var(--card-hairline);border-radius:var(--r-card);background:var(--card-bg);background-clip:padding-box;box-shadow:var(--shadow-card);transition:transform .24s cubic-bezier(.22,1,.36,1),box-shadow .24s cubic-bezier(.22,1,.36,1),border-color .2s ease}
.aside-card:hover{border-color:var(--card-hairline-hover);box-shadow:var(--shadow-card-hover);transform:translateY(-2px)}
.aside-card h3{font-size:13.5px;color:var(--ink);margin-bottom:10px;padding-bottom:8px;border-bottom:1px solid #e8efe2}
.chart-toc{display:flex;flex-direction:column;gap:3px}
.chart-toc button{display:flex;align-items:center;gap:8px;width:100%;padding:7px 10px;border-radius:var(--r-sm);color:var(--muted);font-size:12.5px;font-weight:500;text-align:left;transition:background .15s,color .15s}
.chart-toc button::before{content:"";width:5px;height:5px;border-radius:50%;background:var(--sage-300);flex:none;transition:background .15s,transform .15s}
.chart-toc button:hover{background:var(--sage-50);color:var(--ink)}
.chart-toc button.active{background:#e7f2e2;color:var(--sage-dark);font-weight:600}
.chart-toc button.active::before{background:var(--sage);transform:scale(1.25)}
.insight-list{display:flex;flex-direction:column;gap:10px}
.insight-item{padding:11px 13px;border:1px solid var(--card-hairline);border-radius:12px;background:rgb(248 251 244 / .82);background-clip:padding-box;font-variant-numeric:tabular-nums}
.insight-item.warn{border-color:rgb(156 114 28 / .18);background:rgb(253 249 236 / .88)}
.insight-item span{display:block;color:var(--muted);font-size:11.5px}
.insight-item strong{display:block;margin-top:3px;color:var(--ink);font-size:13.5px;line-height:1.4;overflow-wrap:anywhere}
.insight-item small{display:block;margin-top:2px;color:var(--muted);font-size:11.5px}
.load-chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:6px}
.load-chips em{font-style:normal;padding:2px 8px;border-radius:var(--r-pill);font-size:11.5px;font-weight:600}
.chip-high{background:#fae2de;color:#a82e24}
.chip-ok{background:#e3efe6;color:#24683e}
.chip-low{background:#f5eac9;color:#826213}
.month-control{display:flex;align-items:center;gap:8px;margin:0;font-size:13px}.month-control :deep(.theme-select){width:90px}.month-control :deep(.select-trigger){height:34px;padding:5px 9px}

@media(max-width:1120px){.overview-totals{grid-template-columns:repeat(2,minmax(0,1fr))}.overview-totals .overview-kpi-hero{grid-column:1/-1}.overview-body{grid-template-columns:minmax(0,1fr)}.overview-aside{position:static}}
@media(max-width:520px){.overview-totals{grid-template-columns:minmax(0,1fr)}}
/* ---------- 通用设置 ---------- */
.settings-form{max-width:650px;margin:4px 0 14px;padding:20px 24px 22px;border:1px solid var(--card-hairline);border-radius:var(--r-card);background:var(--card-bg);background-clip:padding-box;box-shadow:var(--shadow-card);transition:border-color .2s ease}
.settings-form:hover{border-color:var(--card-hairline-hover)}
.settings-form h2,.settings-heading{font-size:18px}.settings-form button{margin-top:18px}

.task-columns{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}.tasks-table{table-layout:fixed;width:100%;min-width:360px}.tasks-table .serial{left:40px}
@media(max-width:900px){.task-columns{grid-template-columns:1fr}}

/* ---------- 弹窗 ---------- */
:deep(.theme-dialog) form {
  margin-top: 6px;
}

:deep(.theme-dialog) label {
  margin: 14px 0 6px;
  font-size: 12.5px;
  font-weight: 600;
}

:deep(.theme-dialog) input {
  height: var(--h-control);
  min-height: 0;
}

:deep(.theme-dialog) .toolbar {
  margin: 0 0 2px;
}

:deep(.theme-dialog) h2 {
  font-size: 18px;
}

.confirmation-message {
  margin: 14px 0 4px;
  color: var(--ink-2);
  font-size: 13.5px;
  line-height: 1.75;
}

.confirmation-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 22px;
}

.export-options {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px 24px;
  margin-top: 14px;
}

.export-options label {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin: 0;
  white-space: nowrap;
}

.export-options #export-year {
  width: 112px;
}

.export-options .checkbox {
  flex-direction: row;
  align-items: center;
  gap: 7px;
  min-height: var(--h-control);
  font-size: 13px;
  font-weight: 500;
}

.export-options .checkbox input {
  width: 15px;
  height: 15px;
  min-height: 0;
  margin: 0;
  padding: 0;
  accent-color: var(--action);
}

.export-progress {
  padding: 4px 2px 2px;
}

.export-progress-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
}

.export-percent {
  color: var(--action-dark);
  font-size: 20px;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}

.export-stage {
  margin: 12px 0 10px;
  color: var(--ink-2);
  font-size: 13.5px;
  font-weight: 500;
}

.export-bar-track {
  position: relative;
  width: 100%;
  height: 10px;
  overflow: hidden;
  border-radius: var(--r-pill);
  background: var(--action-50);
  border: 1px solid var(--action-200);
}

.export-bar-fill {
  position: relative;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--action-light) 0%, var(--action) 100%);
  transition: width 240ms ease-out;
}

.export-bar-fill.active::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(105deg, transparent 0%, #ffffff42 48%, transparent 100%);
  transform: translateX(-100%);
  animation: export-bar-sheen 1.5s ease-in-out infinite;
}

.export-detail {
  margin: 8px 0 0;
  color: var(--muted);
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}

@keyframes export-bar-sheen {
  to { transform: translateX(180%); }
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}

@media (max-width: 600px) {
  .form-grid {
    grid-template-columns: 1fr;
  }
  .filters .keyword {
    flex-basis: 100%;
  }
  .filters .checkbox {
    margin-left: 0;
  }
  .pagination {
    justify-content: flex-start;
  }
}
</style>
