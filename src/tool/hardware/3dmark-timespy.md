---
routeMeta:
  itemTitle: 3DMark 跑分对比
  itemDesc: 查看并刷新 Time Spy 显卡分数，按品牌和设备类型筛选
  itemIcon: 3dmark.com
---
# 3DMark 跑分对比
<div class="vp-custom-surface timespy">
  <section class="vp-custom-glass-card timespy-card timespy-controls" aria-labelledby="timespy-title">
    <div class="timespy-heading">
      <div>
        <p id="timespy-title" class="timespy-title">Time Spy 显卡榜</p>
        <p class="timespy-muted">DirectX 12 · 2560 × 1440 · 单卡显卡分数中位数</p>
      </div>
      <button
        class="vp-custom-button vp-custom-button-primary"
        type="button"
        :disabled="!ready || !sortedRows.length || refreshReport?.running"
        @click="refreshScores"
      >
        {{ refreshReport?.running ? '正在刷新…' : '刷新筛选结果' }}
      </button>
    </div>
    <div class="timespy-filters">
      <label class="timespy-field timespy-search">
        <span>显卡型号</span>
        <input
          v-model="query"
          class="vp-custom-control"
          type="search"
          placeholder="例如 RTX 5070、RX 9070、B580"
          autocomplete="off"
        >
      </label>
      <label class="timespy-field">
        <span>品牌</span>
        <select v-model="vendor" class="vp-custom-control">
          <option value="all">全部品牌</option>
          <option v-for="(label, value) in VENDORS" :key="value" :value="value">{{ label }}</option>
        </select>
      </label>
      <label class="timespy-field">
        <span>设备类型</span>
        <select v-model="platform" class="vp-custom-control">
          <option value="all">全部类型</option>
          <option value="desktop">桌面显卡</option>
          <option value="laptop">笔记本显卡</option>
        </select>
      </label>
      <label class="timespy-field">
        <span>排序</span>
        <select v-model="order" class="vp-custom-control">
          <option value="high">分数从高到低</option>
          <option value="low">分数从低到高</option>
          <option value="name">按型号</option>
        </select>
      </label>
    </div>
    <p v-if="storageNotice" class="timespy-muted" role="status">{{ storageNotice }}</p>
    <div
      v-if="refreshReport"
      class="vp-custom-status timespy-status"
      :class="refreshStatusClass"
      role="status"
    >
      <span>{{ refreshMessage }}</span>
      <progress
        v-if="refreshReport.running"
        class="timespy-progress"
        :max="refreshReport.total"
        :value="refreshReport.checked"
        aria-label="刷新进度"
      ></progress>
    </div>
  </section>
  <section class="vp-custom-glass-card timespy-card timespy-chart" aria-labelledby="timespy-chart-title">
    <div class="timespy-heading timespy-chart-heading">
      <div>
        <p id="timespy-chart-title" class="timespy-chart-title">显卡分数</p>
        <p class="timespy-muted" aria-live="polite">{{ sortedRows.length }} 款显卡</p>
      </div>
      <a href="https://www.3dmark.com/search?locale=zh_CN">3DMark 官方成绩库</a>
    </div>
    <div v-if="sortedRows.length" class="timespy-plot">
      <div class="timespy-axis" aria-hidden="true">
        <div class="timespy-ticks">
          <span v-for="tick in scale.ticks" :key="tick" :style="{ left: percent(tick) }">{{ formatScore(tick) }}</span>
        </div>
      </div>
      <ul class="timespy-list" aria-label="Time Spy 显卡分数">
        <li v-for="gpu in sortedRows" :key="gpu.id" class="timespy-row" :data-vendor="gpu.vendor">
          <div class="timespy-model">
            <span class="timespy-model-name">{{ gpu.name }}</span>
            <span class="timespy-model-meta">
              <span class="timespy-vendor-dot" aria-hidden="true"></span>
              {{ VENDORS[gpu.vendor] }} · {{ gpu.platform === 'desktop' ? '桌面' : '笔记本' }}
            </span>
          </div>
          <div class="timespy-track" aria-hidden="true">
            <span class="timespy-bar" :style="{ width: percent(gpu.score) }"></span>
          </div>
          <div class="timespy-value">
            <strong>{{ formatScore(gpu.score) }}</strong>
            <span v-if="gpu.live" class="timespy-live">已刷新</span>
          </div>
        </li>
      </ul>
    </div>
    <div v-else class="timespy-empty">
      <p>没有符合条件的显卡。</p>
      <button class="vp-custom-button vp-custom-button-secondary" type="button" @click="resetFilters">重置筛选</button>
    </div>
    <p class="timespy-muted timespy-footer">未刷新的分数来自 {{ SNAPSHOT_DATE }} 的官方成绩快照。</p>
  </section>
</div>

<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

const SNAPSHOT_DATE = '2026 年 12 月 23 日'
const REFRESH_CONCURRENCY = 3
const STORAGE_KEY = 'infpage:tool:3dmark-timespy'
const SETTINGS_VERSION = 1
const VENDORS = { nvidia: 'NVIDIA', amd: 'AMD', intel: 'Intel' }
const DEFAULT_FILTERS = { vendor: 'all', platform: 'all', order: 'high' }
const SCORE_ENDPOINT = 'https://www.3dmark.com/proxycon/ajax/medianscore'
const SCORE_PARAMS = {
  test: 'spy P',
  cpuId: '',
  gpuCount: '1',
  gpuType: 'ALL',
  deviceType: 'ALL',
  storageModel: 'ALL',
  modelId: '',
  showRamDisks: 'false',
  memoryChannels: '0',
  country: '',
  scoreType: 'graphicsScore',
  hofMode: 'false',
  showInvalidResults: 'false',
  freeParams: '',
  min: '',
  max: '',
  minGpuCoreClock: '',
  maxGpuCoreClock: '',
  minGpuMemClock: '',
  maxGpuMemClock: '',
  minCpuClock: '',
  maxCpuClock: '',
  startDate: '',
  endDate: '',
}

// 3DMark hardware ID, display name and published reference score.
const GPU_GROUPS = {
  desktop: [
    [1687, 'GeForce RTX 5090 D', 47673],
    [1686, 'GeForce RTX 5090', 46860],
    [1509, 'GeForce RTX 4090', 36294],
    [1621, 'GeForce RTX 4090 D', 34153],
    [1688, 'GeForce RTX 5080', 33064],
    [1526, 'Radeon RX 7900 XTX', 30826],
    [1702, 'Radeon RX 9070 XT', 29467],
    [1620, 'GeForce RTX 4080 SUPER', 28269],
    [1520, 'GeForce RTX 4080', 28156],
    [1696, 'GeForce RTX 5070 Ti', 27884],
    [1525, 'Radeon RX 7900 XT', 27138],
    [1701, 'Radeon RX 9070', 26585],
    [1615, 'GeForce RTX 4070 Ti SUPER', 24216],
    [1700, 'GeForce RTX 5070', 22745],
    [1530, 'GeForce RTX 4070 Ti', 22741],
    [1582, 'Radeon RX 7900 GRE', 22586],
    [1463, 'GeForce RTX 3090 Ti', 21851],
    [1471, 'Radeon RX 6950 XT', 21623],
    [1614, 'GeForce RTX 4070 SUPER', 20877],
    [1353, 'Radeon RX 6900 XT', 20821],
    [1593, 'Radeon RX 7800 XT', 20104],
    [1339, 'GeForce RTX 3090', 19888],
    [1389, 'GeForce RTX 3080 Ti', 19636],
    [1348, 'Radeon RX 6800 XT', 19385],
    [1429, 'GeForce RTX 3080 12 GB', 18671],
    [1561, 'GeForce RTX 4070', 17796],
    [1338, 'GeForce RTX 3080', 17666],
    [1592, 'Radeon RX 7700 XT', 17127],
    [1723, 'Radeon RX 9060 XT 16 GB', 16325],
    [1347, 'Radeon RX 6800', 16232],
    [1710, 'GeForce RTX 5060 Ti 16 GB', 16076],
    [1709, 'GeForce RTX 5060 Ti', 16006],
    [1391, 'GeForce RTX 3070 Ti', 14886],
    [1676, 'Intel Arc B580', 14702],
    [1209, 'GeForce RTX 2080 Ti', 14618],
    [1720, 'GeForce RTX 5060', 13774],
    [1342, 'GeForce RTX 3070', 13647],
    [1470, 'Radeon RX 6750 XT', 13559],
    [1508, 'Intel Arc A770', 13551],
    [1570, 'GeForce RTX 4060 Ti 8 GB', 13478],
    [1579, 'GeForce RTX 4060 Ti 16 GB', 13455],
    [1376, 'Radeon RX 6700 XT', 12821],
    [1623, 'Radeon RX 6750 GRE 12 GB', 12667],
    [1680, 'Intel Arc B570', 12623],
    [1507, 'Intel Arc A750', 12422],
    [1529, 'GeForce RTX 3060 Ti GDDR6X', 12230],
    [1352, 'GeForce RTX 3060 Ti', 11709],
    [1290, 'GeForce RTX 2080 SUPER', 11618],
    [1485, 'Radeon RX 6700', 11190],
    [1616, 'Radeon RX 7600 XT', 11142],
    [1674, 'Radeon RX 6750 GRE 10 GB', 11133],
    [1208, 'GeForce RTX 2080', 11071],
    [1572, 'Radeon RX 7600', 10940],
    [1596, 'Intel Arc A580', 10809],
    [1689, 'Radeon RX 7650 GRE', 10806],
    [1575, 'GeForce RTX 4060', 10614],
    [1279, 'GeForce RTX 2070 SUPER', 10164],
    [1127, 'GeForce GTX 1080 Ti', 9951],
    [1469, 'Radeon RX 6650 XT', 9888],
    [1406, 'Radeon RX 6600 XT', 9630],
    [1285, 'Radeon RX 5700 XT', 9419],
    [1214, 'GeForce RTX 2070', 9072],
    [1245, 'Radeon VII', 8930],
    [1375, 'GeForce RTX 3060', 8757],
    [1278, 'GeForce RTX 2060 SUPER', 8728],
    [1284, 'Radeon RX 5700', 8381],
    [1414, 'Radeon RX 6600', 8090],
    [1423, 'GeForce RTX 2060 12 GB', 8025],
    [1313, 'Radeon RX 5600 XT', 7631],
    [1085, 'GeForce GTX 1080', 7565],
    [1236, 'GeForce RTX 2060', 7562],
    [1542, 'GeForce RTX 3060 8 GB', 7407],
    [1590, 'Radeon RX 5600', 6943],
    [1164, 'GeForce GTX 1070 Ti', 6838],
    [1250, 'GeForce GTX 1660 Ti', 6338],
    [1435, 'GeForce RTX 3050', 6237],
    [1090, 'GeForce GTX 1070', 6077],
    [1302, 'GeForce GTX 1660 SUPER', 6042],
    [1033, 'GeForce GTX 980 Ti', 5788],
    [1253, 'GeForce GTX 1660', 5443],
    [1432, 'Radeon RX 6500 XT', 4937],
    [1641, 'GeForce RTX 3050 6 GB', 4853],
    [1310, 'Radeon RX 5500 XT', 4852],
    [1354, 'Radeon RX 5500', 4780],
    [1228, 'Radeon RX 590', 4775],
    [1303, 'GeForce GTX 1650 SUPER', 4690],
    [1489, 'Radeon RX 590 GME', 4426],
    [1130, 'Radeon RX 580', 4348],
    [1483, 'Intel Arc A380', 4206],
    [1096, 'GeForce GTX 1060 6 GB', 4204],
    [1198, 'GeForce GTX 1060 5 GB', 3909],
    [1103, 'GeForce GTX 1060 3 GB', 3864],
    [1292, 'Radeon RX 580 2048SP', 3809],
    [1478, 'Radeon RX 6400', 3577],
    [1263, 'GeForce GTX 1650', 3562],
    [1625, 'Intel Arc A310', 2846],
    [1111, 'GeForce GTX 1050 Ti', 2351],
    [1010, 'GeForce GTX 960', 2299],
    [1477, 'GeForce GTX 1630', 2101],
    [1110, 'GeForce GTX 1050', 1740],
    [1649, 'Radeon RX 6300', 1518],
    [1393, 'Intel Iris Xe DG1', 1476],
    [1138, 'GeForce GT 1030', 1087],
    [1203, 'GeForce GT 1030 (DDR4)', 638],
  ],
  laptop: [
    [1705, 'GeForce RTX 5090 Laptop GPU', 25177],
    [1706, 'GeForce RTX 5080 Laptop GPU', 22137],
    [1545, 'GeForce RTX 4090 Laptop GPU', 21354],
    [1546, 'GeForce RTX 4080 Laptop GPU', 18821],
    [1602, 'Radeon RX 7900M', 17893],
    [1711, 'GeForce RTX 5070 Ti Laptop GPU', 17477],
    [1712, 'GeForce RTX 5070 Laptop GPU', 13674],
    [1678, 'Radeon RX 7800M', 13453],
    [1433, 'GeForce RTX 3080 Ti Laptop GPU', 12853],
    [1550, 'GeForce RTX 4070 Laptop GPU', 12518],
    [1721, 'GeForce RTX 5060 Laptop GPU', 12039],
    [1372, 'GeForce RTX 3080 Laptop GPU', 11984],
    [1388, 'Radeon RX 6800M', 11506],
    [1434, 'GeForce RTX 3070 Ti Laptop GPU', 11327],
    [1638, 'Radeon RX 6850M XT', 11130],
    [1482, 'Intel Arc A770M', 10601],
    [1370, 'GeForce RTX 3070 Laptop GPU', 10476],
    [1327, 'GeForce RTX 2080 SUPER Laptop GPU', 10436],
    [1548, 'GeForce RTX 4060 Laptop GPU', 10395],
    [1594, 'Radeon RX 7700S', 10274],
    [1244, 'GeForce RTX 2080 Laptop GPU', 10047],
    [1405, 'Radeon RX 6700M', 9501],
    [1494, 'Radeon RX 6650M XT', 9244],
    [1568, 'Radeon RX 7600S', 9185],
    [1611, 'Radeon RX 7600M XT', 8831],
    [1441, 'Radeon RX 6800S', 8710],
    [1324, 'GeForce RTX 2070 SUPER Laptop GPU', 8401],
    [1368, 'GeForce RTX 3060 Laptop GPU', 8315],
    [1493, 'Radeon RX 6650M', 8269],
    [1549, 'GeForce RTX 4050 Laptop GPU', 8201],
    [1403, 'Radeon RX 6600M', 7999],
    [1442, 'Radeon RX 6700S', 7801],
    [1443, 'Radeon RX 6600S', 7651],
    [1480, 'Intel Arc A730M', 7596],
    [1243, 'GeForce RTX 2070 Laptop GPU', 7565],
    [1104, 'GeForce GTX 1080 Laptop GPU', 7096],
    [1334, 'Radeon RX 5600M', 6046],
    [1257, 'GeForce GTX 1080 Max-Q', 6044],
    [1242, 'GeForce RTX 2060 Laptop GPU', 5959],
    [1266, 'GeForce GTX 1660 Ti Laptop GPU', 5596],
    [1105, 'GeForce GTX 1070 Laptop GPU', 5535],
    [1387, 'GeForce RTX 3050 Ti Laptop GPU', 5392],
    [1481, 'Intel Arc A550M', 5299],
    [1267, 'GeForce GTX 1660 Ti Max-Q', 4971],
    [1386, 'GeForce RTX 3050 Laptop GPU', 4888],
    [1258, 'GeForce GTX 1070 Max-Q', 4884],
    [1671, 'Radeon RX 6550M', 4418],
    [1314, 'Radeon RX 5500M', 4282],
    [1543, 'GeForce RTX 2050 4 GB Laptop GPU', 3935],
    [1491, 'Radeon RX 6500M', 3808],
    [1329, 'GeForce GTX 1650 Ti Laptop GPU', 3675],
    [1252, 'GeForce GTX 1060 3 GB Laptop GPU', 3655],
    [1264, 'GeForce GTX 1650 Laptop GPU', 3442],
    [1479, 'Intel Arc A370M', 3440],
    [1259, 'GeForce GTX 1060 Max-Q', 3408],
    [1330, 'GeForce GTX 1650 Ti Max-Q', 3144],
    [1307, 'GeForce GTX 1650 Max-Q', 2931],
    [1464, 'Intel Arc A350M', 2750],
    [1260, 'GeForce GTX 1050 Max-Q', 2211],
    [1261, 'GeForce GTX 1050 Ti Max-Q', 2211],
    [1409, 'GeForce MX450 10 Gbps', 2117],
    [1114, 'GeForce GTX 1050 Laptop GPU', 2092],
  ],
}

const catalog = Object.entries(GPU_GROUPS).flatMap(([platform, models]) => models.map(([id, name, score]) => {
  const vendor = name.startsWith('Radeon') ? 'amd' : name.startsWith('Intel') ? 'intel' : 'nvidia'
  return { id, name, score, vendor, platform, search: searchKey(`${VENDORS[vendor]} ${name}`) }
}))
const scoreFormat = new Intl.NumberFormat('zh-CN')
const modelOrder = new Intl.Collator('en', { numeric: true })
const query = ref('')
const vendor = ref(DEFAULT_FILTERS.vendor)
const platform = ref(DEFAULT_FILTERS.platform)
const order = ref(DEFAULT_FILTERS.order)
const liveScores = ref({})
const refreshReport = ref(null)
const ready = ref(false)
const storageNotice = ref('')
let activeRefresh

const sortedRows = computed(() => {
  const keyword = searchKey(query.value)
  return catalog
    .filter((gpu) => (vendor.value === 'all' || gpu.vendor === vendor.value)
      && (platform.value === 'all' || gpu.platform === platform.value)
      && gpu.search.includes(keyword))
    .map((gpu) => ({
      ...gpu,
      score: liveScores.value[gpu.id] ?? gpu.score,
      live: Object.hasOwn(liveScores.value, gpu.id),
    }))
    .sort((a, b) => {
      if (order.value === 'high' && a.score !== b.score) return b.score - a.score
      if (order.value === 'low' && a.score !== b.score) return a.score - b.score
      return modelOrder.compare(a.name, b.name)
    })
})
const scale = computed(() => {
  const highest = Math.max(1, ...sortedRows.value.map(({ score }) => score))
  const steps = [250, 500, 1000, 2500, 5000, 10000, 12500, 25000, 50000]
  const step = steps.find((candidate) => candidate * 4 >= highest) ?? Math.ceil(highest / 4)
  const ticks = Array.from({ length: 5 }, (_, index) => index * step)
  return { max: step * 4, ticks }
})
const refreshStatusClass = computed(() => {
  const report = refreshReport.value
  if (!report || report.running) return ''
  if (report.failed || report.limited) return 'vp-custom-status-error'
  return report.updated === report.total ? 'vp-custom-status-success' : ''
})
const refreshMessage = computed(() => {
  const report = refreshReport.value
  if (!report) return ''
  if (report.running) return `正在查询 3DMark 官方成绩 · ${report.checked} / ${report.total}`
  const parts = [`已刷新 ${report.updated} 款`]
  if (report.empty) parts.push(`${report.empty} 款暂无有效成绩`)
  if (report.failed) parts.push(`${report.failed} 款查询失败`)
  if (report.limited) parts.push('官方接口限流，请稍后重试')
  if (report.unavailable) parts.push('官方接口暂不可用，已停止后续查询')
  if (report.failed || report.empty || report.limited) parts.push('其余分数保留原值')
  return parts.join(' · ')
})

function searchKey(value) {
  return value.toLowerCase().replace(/[\s-]+/g, '')
}

function formatScore(score) {
  return scoreFormat.format(score)
}

function percent(score) {
  return `${(score / scale.value.max) * 100}%`
}

function resetFilters() {
  query.value = ''
  vendor.value = DEFAULT_FILTERS.vendor
  platform.value = DEFAULT_FILTERS.platform
  order.value = DEFAULT_FILTERS.order
}

watch([vendor, platform, order], () => {
  if (!ready.value) return
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({
      version: SETTINGS_VERSION,
      vendor: vendor.value,
      platform: platform.value,
      order: order.value,
    }))
    storageNotice.value = ''
  } catch {
    storageNotice.value = '浏览器存储不可用，本次筛选仍可使用。'
  }
})

onMounted(() => {
  try {
    const settings = JSON.parse(localStorage.getItem(STORAGE_KEY))
    if (settings?.version === SETTINGS_VERSION) {
      if (['all', ...Object.keys(VENDORS)].includes(settings.vendor)) vendor.value = settings.vendor
      if (['desktop', 'laptop'].includes(settings.platform)) platform.value = settings.platform
      if (['high', 'low', 'name'].includes(settings.order)) order.value = settings.order
    }
  } catch {
    storageNotice.value = '无法读取已保存的筛选，已使用默认设置。'
  } finally {
    ready.value = true
  }
})

onUnmounted(() => activeRefresh?.abort())

async function refreshScores() {
  if (!ready.value || activeRefresh || !sortedRows.value.length) return
  const targets = sortedRows.value
  const controller = new AbortController()
  activeRefresh = controller
  refreshReport.value = {
    total: targets.length,
    checked: 0,
    updated: 0,
    empty: 0,
    failed: 0,
    limited: false,
    unavailable: false,
    running: true,
  }
  const report = refreshReport.value
  const updates = {}
  let nextIndex = 0
  let consecutiveFailures = 0

  async function worker() {
    while (nextIndex < targets.length && !controller.signal.aborted && !report.limited && !report.unavailable) {
      const gpu = targets[nextIndex++]
      const params = new URLSearchParams({ ...SCORE_PARAMS, gpuId: String(gpu.id) })
      const queryString = params.toString().replace(/\+/g, '%20')
      try {
        const response = await fetch(`${SCORE_ENDPOINT}?${queryString}`, {
          headers: { Accept: 'application/json' },
          signal: AbortSignal.any([controller.signal, AbortSignal.timeout(8000)]),
        })
        if (response.status === 429) report.limited = true
        if (!response.ok) throw new Error(`HTTP ${response.status}`)
        const { median } = await response.json()
        consecutiveFailures = 0
        const score = typeof median === 'number' ? Math.trunc(median) : 0
        if (Number.isSafeInteger(score) && score > 0) {
          updates[gpu.id] = score
          report.updated++
        } else {
          report.empty++
        }
      } catch {
        if (!controller.signal.aborted) {
          report.failed++
          consecutiveFailures++
          if (consecutiveFailures >= REFRESH_CONCURRENCY && !report.limited && nextIndex < targets.length) {
            report.unavailable = true
          }
        }
      } finally {
        if (!controller.signal.aborted) report.checked++
      }
    }
  }

  try {
    await Promise.all(Array.from({ length: Math.min(REFRESH_CONCURRENCY, targets.length) }, worker))
    if (!controller.signal.aborted) liveScores.value = { ...liveScores.value, ...updates }
  } finally {
    report.running = false
    activeRefresh = undefined
  }
}
</script>

<style scoped>
.timespy {
  display: grid;
  gap: 16px;
  margin-block: 1.25rem 2rem;
}

.timespy-card {
  min-width: 0;
  padding: clamp(15px, 3vw, 28px);
}

.timespy-controls {
  display: grid;
  gap: 18px;
}

.timespy-heading {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 10px 16px;
}

.timespy-heading p,
.timespy-controls > p,
.timespy-empty p {
  margin: 0;
}

.timespy-title {
  color: var(--vp-custom-text-1);
  font-size: clamp(1.45rem, 3vw, 2.05rem);
  font-weight: 760;
  line-height: 1.2;
}

.timespy-heading .timespy-muted {
  margin-top: 6px;
}

.timespy-muted {
  color: var(--vp-custom-text-2);
  font-size: 0.88rem;
  line-height: 1.45;
}

.timespy-filters,
.timespy-field {
  display: grid;
  align-items: start;
}

.timespy-filters {
  grid-template-columns: minmax(0, 1.8fr) repeat(3, minmax(0, 1fr));
  gap: 12px;
  padding-top: 16px;
  border-top: 1px solid var(--vp-c-border);
}

.timespy-field {
  min-width: 0;
  gap: 6px;
  color: var(--vp-custom-text-2);
  font-size: 0.88rem;
  font-weight: 650;
}

.timespy-field > .vp-custom-control {
  box-sizing: border-box;
  width: 100%;
  min-width: 0;
  padding: 0 10px;
  font-weight: 500;
}

.timespy-status {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 14px;
  font-size: 0.88rem;
}

.timespy-progress {
  width: min(100%, 10rem);
  height: 8px;
  accent-color: var(--vp-custom-accent);
}

.timespy-chart-title {
  color: var(--vp-custom-text-1);
  font-size: 1.2rem;
  font-weight: 730;
}

.timespy-chart-heading a {
  display: inline-flex;
  min-height: 40px;
  align-items: center;
  font-size: 0.88rem;
}

.timespy-plot {
  --timespy-columns: minmax(12rem, 1.2fr) minmax(6.5rem, 2fr) minmax(4.5rem, 0.4fr);
  margin-top: 18px;
}

.timespy-axis,
.timespy-row {
  display: grid;
  grid-template-columns: var(--timespy-columns);
  align-items: center;
  column-gap: 18px;
}

.timespy-ticks {
  position: relative;
  grid-column: 2;
  height: 28px;
  color: var(--vp-custom-text-2);
  font-size: 0.72rem;
}

.timespy-ticks span {
  position: absolute;
  top: 0;
  white-space: nowrap;
  transform: translateX(-50%);
}

.timespy-ticks span:first-child {
  transform: none;
}

.timespy-ticks span:last-child {
  transform: translateX(-100%);
}

.timespy-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.timespy-row {
  --chart-bar: var(--vp-custom-accent);
  min-height: 54px;
  padding-block: 7px;
  border-top: 1px solid var(--vp-c-border);
}

.timespy-row[data-vendor='amd'] {
  --chart-bar: var(--vp-c-red-bg);
}

.timespy-row[data-vendor='intel'] {
  --chart-bar: var(--vp-c-blue-bg, var(--vp-custom-accent));
}

.timespy-model,
.timespy-value {
  display: grid;
  gap: 2px;
  min-width: 0;
  line-height: 1.35;
}

.timespy-model-name {
  overflow-wrap: anywhere;
  font-size: 0.91rem;
  font-weight: 660;
}

.timespy-model-meta,
.timespy-live {
  color: var(--vp-custom-text-2);
  font-size: 0.74rem;
}

.timespy-vendor-dot {
  display: inline-block;
  width: 7px;
  height: 7px;
  margin-inline-end: 3px;
  border-radius: 50%;
  background: var(--chart-bar);
}

.timespy-track {
  height: 11px;
  overflow: hidden;
  border-radius: 4px;
  background: var(--vp-custom-bg-muted);
  background-image: linear-gradient(to right, transparent calc(100% - 1px), var(--vp-c-border) 0);
  background-size: 25% 100%;
}

.timespy-bar {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--chart-bar);
  transition: width 170ms ease;
}

.timespy-value {
  text-align: right;
  white-space: nowrap;
}

.timespy-value strong {
  font-size: 1rem;
  font-weight: 730;
}

.timespy-live {
  color: var(--vp-c-green-text);
}

.timespy-footer {
  margin: 12px 0 0;
  padding-top: 14px;
  border-top: 1px solid var(--vp-c-border);
}

.timespy-empty {
  display: grid;
  justify-items: center;
  gap: 12px;
  padding: 36px 10px;
  color: var(--vp-custom-text-2);
  text-align: center;
}

@media (max-width: 800px) {
  .timespy-filters {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .timespy-plot {
    --timespy-columns: minmax(9rem, 1.2fr) minmax(5rem, 1.5fr) minmax(4rem, 0.4fr);
  }
}

@media (max-width: 620px) {
  .timespy-filters {
    grid-template-columns: minmax(0, 1fr);
  }

  .timespy-heading > button {
    width: 100%;
  }

  .timespy-axis {
    display: none;
  }

  .timespy-row {
    grid-template-columns: minmax(0, 1fr) auto;
    gap: 7px 12px;
    padding-block: 9px;
  }

  .timespy-track {
    grid-column: 1 / -1;
    grid-row: 2;
    height: 8px;
  }

  .timespy-value {
    grid-column: 2;
    grid-row: 1;
  }
}

@media (prefers-reduced-motion: reduce) {
  .timespy-bar {
    transition: none;
  }
}
</style>
