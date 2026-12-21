<script setup lang="ts">
const t = useSiteText()
const route = useRoute()
const menuOpen = ref(false)
const menuReady = ref(false)
const menuButton = ref<HTMLButtonElement | null>(null)
const menuPanel = ref<HTMLElement | null>(null)
let previousOverflow = ''

watch(menuOpen, async (open) => {
  if (open) {
    previousOverflow = document.body.style.overflow
    document.body.style.overflow = 'hidden'
    await nextTick()
    menuButton.value?.focus()
  } else {
    document.body.style.overflow = previousOverflow
  }
})

function trapMenuFocus(event: KeyboardEvent) {
  if (!menuOpen.value || event.key !== 'Tab') return
  const items = menuPanel.value?.querySelectorAll<HTMLElement>('a[href], button')
  if (!items?.length) return
  const first = items[0]!
  const last = items[items.length - 1]!
  if (event.shiftKey && document.activeElement === first) {
    event.preventDefault()
    last.focus()
  } else if (!event.shiftKey && document.activeElement === last) {
    event.preventDefault()
    first.focus()
  }
}

onBeforeUnmount(() => {
  if (menuOpen.value) document.body.style.overflow = previousOverflow
})

function closeMenu(restoreFocus = false) {
  menuOpen.value = false
  if (restoreFocus) menuButton.value?.focus()
}

watch(
  () => route.path,
  () => closeMenu(),
)

onMounted(() => {
  menuReady.value = true
  const desktop = window.matchMedia('(min-width: 48rem)')
  const onResize = (event: MediaQueryListEvent) => {
    if (event.matches) closeMenu()
  }
  desktop.addEventListener('change', onResize)
  onBeforeUnmount(() => desktop.removeEventListener('change', onResize))
})
</script>

<template>
  <header class="site-header" :class="{ 'menu-is-open': menuOpen }" @keydown.esc="closeMenu(true)">
    <div v-if="menuOpen" class="menu-backdrop" aria-hidden="true" @click="closeMenu(true)"></div>
    <div
      ref="menuPanel"
      class="container header-inner"
      :class="{ 'menu-ready': menuReady }"
      :role="menuOpen ? 'dialog' : undefined"
      :aria-modal="menuOpen ? true : undefined"
      :aria-label="menuOpen ? t('header_navegacio_principal') : undefined"
      @keydown="trapMenuFocus"
    >
      <NuxtLink
        v-if="t('header_la_circular') || t('header_dietetica_de_barri')"
        class="brand desktop-brand"
        to="/"
        :aria-label="t('header_la_circular_inici')"
        @click="closeMenu()"
      >
        <span v-if="t('header_la_circular') || t('header_dietetica_de_barri')" class="brand-mark" aria-hidden="true"></span>
        <span
          >{{ t('header_la_circular') }}<span v-if="t('header_dietetica_de_barri')" class="brand-caption"
            >{{ t('header_dietetica_de_barri') }}</span
          ></span
        >
      </NuxtLink>
      <button
        v-if="menuReady && t(menuOpen ? 'header_close_menu' : 'header_menu')"
        ref="menuButton"
        class="menu-toggle"
        type="button"
        aria-controls="main-navigation"
        :aria-expanded="menuOpen"
        :aria-label="t(menuOpen ? 'header_close_menu' : 'header_menu')"
        @click="menuOpen = !menuOpen"
      >
        <span class="brand">
          <span class="brand-mark" aria-hidden="true"></span>
          <span>{{ t('header_la_circular') }}<span v-if="t('header_dietetica_de_barri')" class="brand-caption">{{ t('header_dietetica_de_barri') }}</span></span>
        </span>
        <span
          class="menu-icon"
          :class="{ 'is-open': menuOpen }"
          aria-hidden="true"
        ></span>
      </button>
      <nav
        v-if="t('header_inici') || t('home_el_nostre_projecte') || t('products_productes')"
        id="main-navigation"
        class="site-nav"
        :class="{ 'is-open': menuOpen, 'is-ready': menuReady }"
        :aria-label="t('header_navegacio_principal')"
        @click="closeMenu()"
      >
        <ul>
          <li v-if="t('header_inici')"><NuxtLink to="/">{{ t('header_inici') }}</NuxtLink></li>
          <li v-if="t('home_el_nostre_projecte')">
            <NuxtLink to="/el-nostre-projecte">{{ t('home_el_nostre_projecte') }}</NuxtLink>
          </li>
          <li v-if="t('products_productes')"><NuxtLink to="/productes">{{ t('products_productes') }}</NuxtLink></li>
        </ul>
      </nav>
    </div>
  </header>
</template>
