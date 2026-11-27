<template>
  <div class="resource-page">
    <div class="resource-workspace">
      <aside class="technology-sidebar" aria-label="技术分类菜单">
        <nav class="discovery-links" aria-label="文章分类与标签">
          <NuxtLink to="/categories"><SiteIcon name="category" />技术分类</NuxtLink>
          <NuxtLink to="/tags"><SiteIcon name="tag" />技术标签</NuxtLink>
        </nav>
        <label class="search-box"><SiteIcon name="search" /><input v-model="technologyQuery" type="search" placeholder="搜索分类或技术标签…" aria-label="搜索分类或技术标签"></label>
        <p class="menu-hint">双击分类名称，或点击箭头展开 / 收起</p>
        <p v-if="catalog.status.value === 'pending'" class="empty-state" role="status">正在加载目录…</p>
        <div v-else-if="catalog.error.value" class="empty-state" role="alert">目录加载失败。<button @click="catalog.refresh()">重试</button></div>
        <nav v-else class="category-tree" aria-label="分类与技术标签">
          <div v-for="group in filteredGroups" :key="group.id" class="category-branch">
            <div class="category-parent" :class="{ active: activeCategory === group.id }">
              <button class="category-title" :aria-expanded="isExpanded(group.id)" :aria-controls="`category-${group.id}`" @click="focusCategory(group.id)" @dblclick="toggleCategory(group.id)">
                <SiteIcon name="category" /><span>{{ group.name }}</span>
              </button>
              <NuxtLink class="category-page-link" :to="{ path: '/categories', query: { id: group.id, name: group.name } }" :aria-label="`查看 ${group.name} 分类`" :title="`查看 ${group.name} 分类`">↗</NuxtLink>
              <span class="child-count" :title="`${group.items.length} 个技术标签`">{{ group.items.length }}</span>
              <button class="expand-button" :aria-label="`${isExpanded(group.id) ? '收起' : '展开'}${group.name}`" :aria-expanded="isExpanded(group.id)" :aria-controls="`category-${group.id}`" @click="toggleCategory(group.id)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" :class="{ expanded: isExpanded(group.id) }"><path d="m9 6 6 6-6 6" /></svg></button>
            </div>
            <div v-show="isExpanded(group.id)" :id="`category-${group.id}`" class="category-children">
              <div v-for="tag in group.items" :key="tag.id" class="category-child">
                <button :aria-current="focusedTag === tag.id ? 'true' : undefined" @click="focusTechnology(tag)"><SiteIcon name="tag" /><span>{{ tag.name }}</span><small>{{ tag.versionCount }}</small></button>
                <NuxtLink class="category-page-link" :to="{ path: '/tags', query: { id: tag.id, name: tag.name } }" :aria-label="`查看 ${tag.name} 标签`" :title="`查看 ${tag.name} 标签`">↗</NuxtLink>
              </div>
              <p v-if="!group.items.length" class="menu-hint">暂无技术标签</p>
            </div>
          </div>
          <p v-if="!filteredGroups.length" class="empty-state">没有匹配的分类或技术标签。</p>
        </nav>
      </aside>

      <main class="resource-content" aria-label="技术标签卡片">
        <header class="content-heading"><div><h1>资源导航</h1><p>按分类浏览技术标签，点击版本查看资源。</p></div><span>{{ visibleTagCount }} 个技术标签</span></header>
        <p v-if="catalog.status.value === 'pending'" class="empty-state">正在加载技术标签…</p>
        <div v-else-if="catalog.error.value" class="empty-state" role="alert">资源目录加载失败。<button @click="catalog.refresh()">重试</button></div>
        <template v-else>
          <section v-for="group in visibleGroups" :id="`technology-category-${group.id}`" :key="group.id" class="technology-section" tabindex="-1">
            <h2>{{ group.name }}<small>{{ group.items.length }} 个技术标签</small></h2>
            <div class="technology-grid">
              <article v-for="tag in group.items" :id="`technology-${tag.id}`" :key="tag.id" class="technology-card" :class="{ focused: focusedTag === tag.id }" tabindex="-1">
                <div class="card-heading">
                  <span class="tech-logo"><img v-if="tag.logoUrl && !failedLogos.has(tag.logoUrl)" :src="tag.logoUrl" :alt="`${tag.name} Logo`" @error="failedLogos.add(tag.logoUrl!)"><span v-else>{{ tag.name.slice(0, 2) }}</span></span>
                  <div><h3>{{ tag.name }}</h3><small>{{ tag.resourceCount }} 条资源 · {{ tag.versionCount }} 个版本</small></div>
                  <NuxtLink class="official-link" :to="{ path: '/tags', query: { id: tag.id, name: tag.name } }" :aria-label="`查看 ${tag.name} 标签`" :title="`查看 ${tag.name} 标签`">↗</NuxtLink>
                </div>
                <p class="tag-description">{{ tag.description || '查看此技术的官方文档、文章、代码仓库与软件资源。' }}</p>
                <div class="card-versions" aria-label="技术版本">
                  <span v-if="details.status.value === 'pending' || retryingTags.has(tag.id)" class="muted" role="status">正在加载版本…</span>
                  <template v-else-if="details.data.value?.[tag.id] && !details.data.value[tag.id]!.error">
                    <button v-for="version in details.data.value[tag.id]!.versions.filter(item => item.isGeneral)" :key="version.id" class="general-version" :disabled="version.resourceCount === 0" :title="version.resourceCount === 0 ? '无资源' : undefined" @click="openResources(tag, version.id)">{{ version.name }}</button>
                    <div class="scrollable-versions" aria-label="其他技术版本" tabindex="0">
                      <button v-for="version in details.data.value[tag.id]!.versions.filter(item => !item.isGeneral)" :key="version.id" :disabled="version.resourceCount === 0" :title="version.resourceCount === 0 ? '无资源' : undefined" @click="openResources(tag, version.id)">{{ version.name }}<small v-if="version.id === latestVersion(details.data.value[tag.id]!.versions)?.id">最新</small></button>
                    </div>
                  </template>
                  <button v-else @click="retryTagDetails(tag.id)">版本加载失败，点击重试</button>
                </div>
                <button class="view-docs" :disabled="!latestVersion(details.data.value?.[tag.id]?.versions || [])?.resourceCount" :title="latestVersion(details.data.value?.[tag.id]?.versions || [])?.resourceCount === 0 ? '无资源' : undefined" @click="openResources(tag)">查看最新版本官方文档 <span>→</span></button>
              </article>
            </div>
            <p v-if="!group.items.length" class="empty-state">此分类暂无技术标签。</p>
          </section>
          <p v-if="!visibleGroups.length" class="empty-state">暂无技术分类与标签。</p>
        </template>
      </main>
    </div>

    <Teleport to="body">
      <dialog ref="resourceDialog" class="resource-dialog" aria-labelledby="resource-dialog-title" @cancel.prevent>
        <div class="dialog-layout">
          <header class="dialog-header"><div><h2 id="resource-dialog-title">{{ selectedTag?.name }} <small>{{ selectedVersionName }}</small></h2><p>切换版本与资源类型查看内容。</p></div><button class="close-button" aria-label="关闭资源弹窗" @click="closeResources">关闭 ×</button></header>
          <div class="dialog-filters">
            <div class="version-tabs" aria-label="选择版本" tabindex="0"><button v-for="version in selectedVersions" :key="version.id" :disabled="version.resourceCount === 0" :title="version.resourceCount === 0 ? '无资源' : undefined" :aria-pressed="selectedVersion === version.id" @click="changeVersion(version.id)">{{ version.name }}</button></div>
            <nav class="kind-tabs" aria-label="资源类型"><button v-for="kind in kinds" :key="kind.value" :aria-pressed="selectedKind === kind.value" @click="selectedKind = kind.value">{{ kind.label }}</button></nav>
          </div>
          <div v-if="selectionError" class="empty-state" role="alert">{{ selectionError }}</div>
          <div v-else-if="resources.status.value === 'pending' && !resourceResult" class="empty-state" role="status">正在加载资源…</div>
          <div v-else-if="resources.error.value" class="empty-state" role="alert">资源加载失败。<button @click="resources.refresh()">重试</button></div>
          <div v-else class="dialog-body" :aria-busy="resources.status.value === 'pending'" :inert="resources.status.value === 'pending'">
            <span v-if="resources.status.value === 'pending'" class="resource-loading" role="status">正在加载资源…</span>
            <aside class="resource-list" :class="{ 'two-row-list': selectedKind === 1 || selectedKind === 2 }" aria-label="资源列表">
              <button v-for="resource in resourceResult?.items" :key="resource.id" :aria-pressed="selectedResource?.id === resource.id" @click="selectResource(resource)">
                <b>{{ resource.title }}</b>
                <span>{{ resource.description || resource.url }}</span>
              </button>
              <p v-if="!resourceResult?.items.length" class="empty-state">此版本暂无{{ kinds.find(kind => kind.value === selectedKind)?.label }}。</p>
              <nav v-if="pageCount > 1" class="pagination" aria-label="资源分页"><button :disabled="page <= 1" @click="page--">上一页</button><span>{{ page }} / {{ pageCount }}</span><button :disabled="page >= pageCount" @click="page++">下一页</button></nav>
            </aside>
            <section v-if="selectedResource" class="resource-preview" aria-label="资源内容">
              <div class="preview-heading"><div><h3>{{ selectedResource.title }}</h3></div><a :href="selectedResource.url" target="_blank" rel="noopener noreferrer">新窗口打开 ↗</a></div>
              <template v-if="selectedKind === 1 || selectedKind === 2 || selectedKind === 3"><p class="embed-hint">部分网站禁止内嵌；若内容未显示，请使用“新窗口打开”。</p><iframe :key="selectedResource.id" :src="selectedResource.url" :title="selectedResource.title" sandbox="allow-scripts allow-same-origin allow-forms allow-popups" referrerpolicy="no-referrer" /></template>
              <div v-else class="external-resource"><p>{{ selectedResource.description || '点击资源尝试下载软件。' }}</p><p role="status">{{ isDownloadLink(selectedResource.url) ? (activeResourceId === selectedResource.id ? '已尝试下载；若未开始下载，请前往新页面下载。' : '点击左侧资源可尝试直接下载；若未开始下载，请前往新页面下载。') : '此链接无法确认是直接下载地址，请前往新页面下载。' }}</p><a :href="selectedResource.url" target="_blank" rel="noopener noreferrer">前往新页面下载 ↗</a></div>
            </section>
          </div>
        </div>
      </dialog>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { isPublicSelectionId, type NavigationTag, type PublicResource, type ResourceKind, type TagVersion } from '~/composables/usePublicResources'

const service = usePublicResources()
const route = useRoute()
const router = useRouter()
const technologyQuery = ref('')
const expandedCategories = ref(new Set<string>())
const activeCategory = ref('')
const focusedTag = ref('')
const failedLogos = ref(new Set<string>())
const resourceDialog = ref<HTMLDialogElement>()
const dialogOpen = ref(false)
const selectedTag = ref<NavigationTag>()
const selectedVersion = ref('')
const selectedKind = ref<ResourceKind>(1)
const activeResourceId = ref('')
const selectionError = ref('')
const page = ref(1)
const pageSize = 20
const kinds = [{ value: 1, label: '官方文档' }, { value: 2, label: 'Mint文章' }, { value: 3, label: 'Git仓库' }, { value: 4, label: '软件获取' }] as const

function isDownloadLink(url: string) {
  return /\.(?:zip|7z|rar|tar|gz|bz2|xz|exe|msi|msix|appx|dmg|pkg|deb|rpm|appimage|apk|iso)$/i.test(url.split(/[?#]/, 1)[0] || '')
}
function selectResource(resource: PublicResource) {
  activeResourceId.value = resource.id
  if (selectedKind.value !== 4 || !isDownloadLink(resource.url)) return
  const link = document.createElement('a')
  link.href = resource.url
  link.download = ''
  link.target = '_blank'
  link.rel = 'noopener noreferrer'
  document.body.appendChild(link)
  link.click()
  link.remove()
}

const catalog = await useAsyncData('resource-tree-catalog', async () => {
  const [categories, tags] = await Promise.all([service.getCategories(), service.getNavigationTags({})])
  return { categories, tags }
})
const menuCollator = new Intl.Collator('zh-CN-u-co-pinyin', { sensitivity: 'base', numeric: true })
const groups = computed(() => {
  const categories = [...(catalog.data.value?.categories || [])]
  for (const tag of catalog.data.value?.tags || []) {
    if (!categories.some(category => category.id === tag.categoryId)) categories.push({ id: tag.categoryId, name: tag.categoryName || '未分类' })
  }
  return categories.map(category => ({
    ...category,
    items: (catalog.data.value?.tags || [])
      .filter(tag => tag.categoryId === category.id && Number(tag.resourceCount) > 0 && Number(tag.versionCount) > 0)
      .sort((a, b) => menuCollator.compare(a.name, b.name))
  })).filter(group => group.items.length > 0).sort((a, b) => menuCollator.compare(a.name, b.name))
})
const filteredGroups = computed(() => {
  const query = technologyQuery.value.trim().toLocaleLowerCase()
  return groups.value.map(group => ({ ...group, items: group.name.toLocaleLowerCase().includes(query) ? group.items : group.items.filter(tag => tag.name.toLocaleLowerCase().includes(query)) })).filter(group => !query || group.items.length || group.name.toLocaleLowerCase().includes(query))
})
function isExpanded(id: string) { return expandedCategories.value.has(id) }
function toggleCategory(id: string) {
  activeCategory.value = id
  if (isExpanded(id)) expandedCategories.value.delete(id)
  else expandedCategories.value.add(id)
}
watch(() => catalog.data.value, value => {
  if (value && !activeCategory.value) {
    const first = groups.value.find(group => group.items.length) || groups.value[0]
    if (first) { expandedCategories.value.add(first.id); activeCategory.value = first.id }
  }
}, { immediate: true })
const visibleGroups = computed(() => groups.value)
async function focusCategory(id: string) {
  activeCategory.value = id
  focusedTag.value = ''
  await nextTick()
  const section = document.getElementById(`technology-category-${id}`)
  section?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  section?.focus({ preventScroll: true })
}
const visibleTagCount = computed(() => visibleGroups.value.reduce((count, group) => count + group.items.length, 0))
async function focusTechnology(tag: NavigationTag) {
  focusedTag.value = tag.id
  activeCategory.value = tag.categoryId
  await nextTick()
  const card = document.getElementById(`technology-${tag.id}`)
  card?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  card?.focus({ preventScroll: true })
}
function sortVersions(items: TagVersion[]) {
  return [...items].sort((a, b) => {
    if (a.isGeneral !== b.isGeneral) return a.isGeneral ? -1 : 1
    const difference = BigInt(a.sort) - BigInt(b.sort)
    if (difference) return difference < 0n ? -1 : 1
    return BigInt(a.id) < BigInt(b.id) ? -1 : BigInt(a.id) > BigInt(b.id) ? 1 : 0
  })
}
// 版本沿用后台排序：排序号最小的非通用版本为默认版本。
function latestVersion<T extends TagVersion>(items: T[]): T | undefined { return items.find(version => !version.isGeneral) || items[0] }
type ResourceVersion = TagVersion & { resourceCount: number }
type TagDetail = { versions: ResourceVersion[]; official?: PublicResource; error?: boolean }
const retryingTags = ref(new Set<string>())
async function loadTagDetails(tagId: string): Promise<TagDetail> {
  try {
    const versions = await Promise.all(sortVersions(await service.getVersions(tagId)).map(async version => {
      const resources = await service.getResources({ tagId, tagVersionId: version.id, pageNumber: 1, pageSize: 1 })
      return { ...version, resourceCount: resources.totalCount }
    }))
    const latest = latestVersion(versions)
    let official: PublicResource | undefined
    if (latest) {
      try { official = (await service.getResources({ tagId, tagVersionId: latest.id, kind: 1, pageNumber: 1, pageSize: 1 })).items[0] }
      catch { /* 官方链接失败不影响版本菜单，弹窗可独立重试资源。 */ }
    }
    return { versions, official }
  } catch { return { versions: [], error: true } }
}
const detailKey = computed(() => JSON.stringify(['resource-card-details', catalog.data.value?.tags.map(tag => tag.id) || []]))
const details = await useAsyncData(detailKey, async () => {
  const entries = await Promise.all((catalog.data.value?.tags || []).map(async tag => [tag.id, await loadTagDetails(tag.id)] as const))
  return Object.fromEntries(entries) as Record<string, TagDetail>
})
async function retryTagDetails(tagId: string) {
  if (details.status.value === 'pending' || retryingTags.value.has(tagId)) return
  retryingTags.value.add(tagId)
  const key = detailKey.value
  try {
    const detail = await loadTagDetails(tagId)
    if (detailKey.value === key) details.data.value = { ...details.data.value, [tagId]: detail }
  } finally {
    retryingTags.value.delete(tagId)
  }
}
const selectedVersions = computed(() => selectedTag.value ? details.data.value?.[selectedTag.value.id]?.versions || [] : [])
const selectedVersionName = computed(() => selectedVersions.value.find(version => version.id === selectedVersion.value)?.name || '')
async function openResources(tag: NavigationTag, versionId?: string, syncRoute = true) {
  selectedTag.value = tag
  focusedTag.value = tag.id
  selectedKind.value = 1
  page.value = 1
  activeResourceId.value = ''
  const versions = details.data.value?.[tag.id]?.versions || []
  selectedVersion.value = versionId || latestVersion(versions)?.id || ''
  selectionError.value = details.data.value?.[tag.id]?.error ? '版本加载失败，请关闭弹窗后重试卡片版本。' : !versions.some(version => version.id === selectedVersion.value) ? '版本不存在或已停用，请重新选择版本。' : ''
  dialogOpen.value = true
  await nextTick()
  if (!resourceDialog.value?.open) resourceDialog.value?.showModal()
  if (syncRoute && !selectionError.value) await router.replace({ query: { ...route.query, tagId: tag.id, tagVersionId: selectedVersion.value, versionId: undefined } })
}
function changeVersion(id: string) {
  if (!selectedTag.value || selectedVersion.value === id) return
  selectedVersion.value = id
  selectionError.value = ''
  void router.replace({ query: { ...route.query, tagId: selectedTag.value.id, tagVersionId: id, versionId: undefined } })
}
function closeResources() {
  resourceDialog.value?.close()
  dialogOpen.value = false
  void router.replace({ query: { ...route.query, tagId: undefined, tagVersionId: undefined, versionId: undefined } })
}
watch([selectedVersion, selectedKind], () => { page.value = 1; activeResourceId.value = '' }, { flush: 'sync' })
watch(page, () => { activeResourceId.value = '' }, { flush: 'sync' })
const resourceKey = computed(() => JSON.stringify(['resource-dialog', dialogOpen.value, selectedTag.value?.id, selectedVersion.value, selectedKind.value, page.value, selectionError.value]))
const resources = await useAsyncData(resourceKey, async () => {
  const key = resourceKey.value
  if (!dialogOpen.value || !selectedTag.value || !selectedVersion.value || selectionError.value) return null
  const result = await service.getResources({ tagId: selectedTag.value.id, tagVersionId: selectedVersion.value, kind: selectedKind.value, pageNumber: page.value, pageSize })
  return { key, result }
}, { lazy: true })
const resourceResult = computed((previous: Awaited<ReturnType<typeof service.getResources>> | null | undefined) => {
  if (!dialogOpen.value) return null
  if (resources.data.value?.key === resourceKey.value) return resources.data.value.result
  return resources.status.value === 'pending' ? previous ?? null : null
})
const selectedResource = computed(() => resourceResult.value?.items.find(resource => resource.id === activeResourceId.value) || resourceResult.value?.items[0])
const pageCount = computed(() => Math.ceil((resourceResult.value?.totalCount || 0) / pageSize))
onMounted(() => {
  const id = route.query.tagId
  const versionId = route.query.tagVersionId
  if (id === undefined && versionId === undefined) return
  const tag = catalog.data.value?.tags.find(item => item.id === id)
  if (!isPublicSelectionId(id) || !tag || (versionId !== undefined && !isPublicSelectionId(versionId))) {
    selectionError.value = '标签或版本链接无效，请关闭弹窗后重新选择。'
    dialogOpen.value = true
    resourceDialog.value?.showModal()
    return
  }
  expandedCategories.value.add(tag.categoryId)
  void openResources(tag, typeof versionId === 'string' ? versionId : undefined, false)
})
useSeoMeta({ title: '资源导航 · 技术标签', description: '按技术分类、标签和版本浏览官方文档、文章、Git仓库与软件资源。' })
</script>

<style scoped>
.category-page-link{display:grid;place-items:center;flex-shrink:0;width:26px;height:30px;color:var(--mint);font-size:16px;text-decoration:none}.category-page-link:hover{background:var(--mint-soft);border-radius:5px}
.technology-section{scroll-margin-top:90px}
.card-versions button:disabled,.version-tabs button:disabled,.view-docs:disabled{opacity:.45;cursor:not-allowed}
.resource-page,.resource-dialog{--mint:#15956b;--mint-soft:rgba(62,207,154,.1);color:var(--text)}
.resource-page{max-width:1440px;margin:20px auto 48px}.resource-workspace{display:grid;grid-template-columns:260px minmax(0,1fr);gap:24px;align-items:start}
.technology-sidebar{position:sticky;top:75px;display:flex;flex-direction:column;max-height:calc(100dvh - 95px);overflow:hidden;padding:16px 12px;border:1px solid var(--border);border-radius:12px;background:var(--surface)}
.technology-sidebar> :not(.category-tree){flex-shrink:0}
.technology-sidebar .category-tree{min-height:0;overflow-y:auto;overscroll-behavior:contain;align-content:start;padding:3px}
.discovery-links{display:flex;gap:10px;padding-bottom:16px;margin-bottom:16px;border-bottom:1px dashed var(--border)}.discovery-links a{display:flex;align-items:center;justify-content:center;gap:6px;flex:1;font-size:12px;color:var(--mint)}.discovery-links svg,.search-box svg,.category-tree svg{width:16px;height:16px;flex-shrink:0}
.search-box{display:flex;gap:8px;align-items:center;padding:9px;border:1px solid var(--border);border-radius:7px;background:var(--bg)}.search-box input{width:100%;min-width:0;border:0;outline:0;background:transparent;color:var(--text);font-size:12px}.menu-hint{font-size:11px;line-height:1.8;color:var(--muted);padding:0 6px;margin:12px 0}
.category-tree{display:grid;gap:6px}.category-parent{display:flex;align-items:center;border-radius:7px;padding-right:5px}.category-parent.active{background:var(--mint-soft)}.category-title{display:flex;align-items:center;gap:8px;flex:1;min-width:0;padding:11px 8px;text-align:left;font-size:13px;font-weight:600}.category-title span{overflow-wrap:anywhere}.category-tree button{border:0;background:transparent;color:var(--text)}.child-count{font-size:11px;color:var(--muted);padding:2px 7px;border-radius:5px;background:var(--bg)}.expand-button{display:grid;place-items:center;flex-shrink:0;width:28px;height:30px;padding:0;line-height:1}.expand-button svg{display:block;width:16px;height:16px;transition:transform .15s;transform-origin:center}.expand-button .expanded{transform:rotate(90deg)}.category-children{margin:3px 8px 9px 16px;padding-left:10px;border-left:1px solid var(--border)}.category-child{display:flex;align-items:center}.category-child>button{display:flex;align-items:center;gap:8px;flex:1;min-width:0;padding:9px 8px;text-align:left;border-radius:6px;font-size:12px}.category-child>button span{overflow-wrap:anywhere}.category-children small{margin-left:auto;color:var(--muted)}.category-child>button:hover,.category-children [aria-current]{background:var(--mint-soft);color:var(--mint)}

/* 滚动条 */
.resource-content{min-width:0}.content-heading{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:0 0 26px}.content-heading h1{font-size:25px;margin:0 0 8px}.content-heading p{margin:0;color:var(--muted);font-size:13px}.content-heading>span{font-size:12px;color:var(--mint);white-space:nowrap}.technology-section{margin-bottom:28px}.technology-section h2{display:flex;gap:12px;align-items:center;font-size:16px;margin:0 0 14px}.technology-section h2 small{font-size:11px;font-weight:400;color:var(--muted)}.technology-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px}.technology-card{min-width:0;display:flex;flex-direction:column;padding:20px;border:1px solid var(--border);border-radius:12px;background:var(--surface);scroll-margin-top:90px;transition:border-color .15s,box-shadow .15s}.technology-card:hover,.technology-card.focused{border-color:var(--mint);box-shadow:0 5px 20px rgba(15,23,42,.06)}.card-heading{display:flex;gap:12px;align-items:center}.card-heading>div{min-width:0}.card-heading h3{font-size:17px;margin:0 0 5px;overflow-wrap:anywhere}.card-heading small{font-size:10px;color:var(--muted)}.tech-logo{display:grid;place-items:center;width:44px;height:44px;flex-shrink:0;border-radius:10px;background:var(--mint-soft);color:var(--mint);font-weight:700}.tech-logo img{width:32px;height:32px;object-fit:contain}.official-link{margin-left:auto;font-size:23px;color:var(--mint)}.tag-description{font-size:12px;line-height:1.8;color:var(--muted);margin:16px 0;overflow-wrap:anywhere}.card-versions{display:flex;flex-wrap:nowrap;align-items:flex-start;gap:7px;min-width:0;margin-top:auto;padding-bottom:18px}.card-versions .general-version{flex-shrink:0}.scrollable-versions{display:flex;flex:1;min-width:0;gap:7px;overflow-x:auto;overscroll-behavior-x:contain;padding-bottom:5px}.card-versions button{flex-shrink:0;white-space:nowrap}.scrollable-versions:focus-visible{outline:2px solid var(--mint);outline-offset:2px}.card-versions button,.version-tabs button{border:1px solid var(--border);border-radius:6px;background:var(--bg);color:var(--text);padding:2px 4px;font-size:11px}.card-versions button:hover:not(:disabled),.version-tabs [aria-pressed=true]:not(:disabled){border-color:var(--mint);background:var(--mint-soft);color:var(--mint)}.card-versions small{margin-left:5px;color:var(--mint);font-size:9px}.muted{font-size:12px;color:var(--muted)}.view-docs{display:flex;justify-content:space-between;gap:8px;padding:13px 0 0;border:0;border-top:1px solid var(--border);background:transparent;color:var(--mint);font-size:12px;text-align:left}

.resource-dialog,.dialog-body,.resource-list,.resource-preview,.version-tabs,.kind-tabs{overscroll-behavior:contain}
.dialog-body{position:relative}.resource-loading{position:absolute;top:8px;left:50%;transform:translateX(-50%);z-index:1;padding:6px 12px;border:1px solid var(--border);border-radius:6px;background:var(--surface);color:var(--mint);font-size:12px;white-space:nowrap}
.empty-state{padding:35px 16px;text-align:center;color:var(--muted);font-size:13px;line-height:1.8}.empty-state button{color:var(--mint);margin:5px}
.resource-dialog{width:min(1280px,calc(100vw - 48px));height:min(880px,calc(100dvh - 48px));max-width:none;max-height:none;padding:0;border:1px solid var(--border);border-radius:14px;background:var(--surface);box-shadow:0 24px 90px #0005;overflow:hidden}.resource-dialog::backdrop{background:rgba(15,23,42,.55);backdrop-filter:blur(3px)}.dialog-layout{height:100%;display:flex;flex-direction:column}.dialog-header{display:flex;justify-content:space-between;align-items:center;gap:16px;padding:20px 24px;border-bottom:1px solid var(--border)}.dialog-header h2{font-size:20px;margin:0}.dialog-header h2 small{font-size:13px;color:var(--mint);margin-left:8px}.dialog-header p{font-size:11px;color:var(--muted);margin:0px 0 2px 0}.close-button{flex-shrink:0;border:1px solid var(--border);border-radius:6px;padding:5px 12px;background:var(--bg);color:var(--text)}.dialog-filters{padding:6px 12px 0;border-bottom:1px solid var(--border)}.version-tabs,.kind-tabs{display:flex;flex-wrap:nowrap;min-width:0;overflow-x:auto;overscroll-behavior-x:contain;padding-bottom:5px}.version-tabs{gap:7px}.version-tabs button,.kind-tabs button{flex-shrink:0;white-space:nowrap}.version-tabs:focus-visible{outline:2px solid var(--mint);outline-offset:2px}.kind-tabs{gap:18px}.kind-tabs button{white-space:nowrap;border:0;border-bottom:2px solid transparent;padding:5px 0px 2px 0;background:transparent;color:var(--muted);font-size:13px}.kind-tabs [aria-pressed=true]{color:var(--mint);border-bottom-color:var(--mint)}.dialog-body{display:flex;flex:1;min-height:0}.resource-list{width:260px;flex-shrink:0;overflow:auto;padding:6px 12px 0;border-right:1px solid var(--border)}.resource-list>button{display:grid;width:100%;text-align:left;margin-bottom:6px;background:var(--bg);border:1px solid var(--border);border-radius:8px;color:var(--text)}.resource-list>button[aria-pressed=true]{border-color:var(--mint);background:var(--mint-soft)}.resource-list b{font-size:13px;overflow-wrap:anywhere}.resource-list span{font-size:11px;line-height:1.7;color:var(--muted);overflow-wrap:anywhere}.resource-preview{flex:1;min-width:0;display:flex;flex-direction:column;overflow:auto}.preview-heading{display:flex;align-items:center;justify-content:space-between;gap:16px;padding:5px 12px 0px 12px}.preview-heading h3{margin:0;font-size:15px}.preview-heading p{font-size:12px;color:var(--muted);margin:6px 0 0}.preview-heading a{white-space:nowrap;font-size:12px;color:var(--mint)}.embed-hint{font-size:11px;color:var(--muted);margin:0;padding:0 12px}.resource-preview iframe{width:100%;flex:1;min-height:300px;border:0;background:white}.external-resource{padding:30px 20px;font-size:14px;line-height:1.8;overflow-wrap:anywhere}.external-resource a{color:var(--mint)}.pagination{display:flex;justify-content:center;align-items:center;gap:8px;flex-wrap:wrap;margin:14px 0}.pagination button{font-size:11px;padding:5px}.pagination button:disabled{opacity:.4}
.resource-page :is(button,a,article):focus-visible,.resource-dialog :is(button,a):focus-visible{outline:2px solid var(--mint);outline-offset:3px}:global(html:has(.resource-dialog[open])),:global(body:has(.resource-dialog[open])){overflow:hidden;overscroll-behavior:none}:global([data-theme=dark]) :is(.resource-page,.resource-dialog){--mint:#539dfd;--mint-soft:rgba(83,157,253,.1)}
@media(max-width:1200px){.technology-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.resource-workspace{grid-template-columns:230px minmax(0,1fr);gap:18px}}
@media(max-width:760px){.resource-workspace{grid-template-columns:minmax(0,1fr)}.technology-sidebar{position:static;max-height:360px}.content-heading{align-items:flex-start}.resource-dialog{width:calc(100vw - 16px);height:calc(100dvh - 16px);border-radius:10px}.dialog-header{padding: 5px 14px 0px 14px;}.dialog-filters{padding:6px 12px 0;flex-shrink:0}.version-tabs{padding-bottom:0px;overflow-y:hidden}.dialog-body{flex-direction:column;overflow:auto}.resource-list{width:auto;max-height:180px;flex-shrink:0;border-right:0;border-bottom:1px solid var(--border)}.resource-list.two-row-list{box-sizing:border-box;max-height:129px}.resource-list.two-row-list>button{box-sizing:border-box;height:48px;align-content:center}.resource-list>button{grid-template-columns:minmax(0,1fr)}.resource-list>button>b,.resource-list>button>span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.resource-preview{overflow:visible;flex:1 0 400px}.preview-heading{padding:5px 12px 0px 12px;align-items:center}.preview-heading>div{min-width:0;flex:1}.preview-heading h3{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.preview-heading a{flex-shrink:0}.kind-tabs{gap:16px}.dialog-header p{max-width:250px}}
@media(max-width:760px){.kind-tabs{scrollbar-width:none;overflow-y:hidden}.kind-tabs::-webkit-scrollbar{display:none}.kind-tabs button{-webkit-appearance:none;appearance:none;border-radius:0;box-shadow:none;-webkit-tap-highlight-color:transparent}.kind-tabs button:focus:not(:focus-visible){outline:none}}
@media(max-width:480px){.technology-grid{grid-template-columns:minmax(0,1fr)}.technology-card{padding:16px}.content-heading>span{display:none}}
</style>
