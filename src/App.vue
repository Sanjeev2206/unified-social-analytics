<script setup>
import { ref } from 'vue'

const active = ref('Overview')
const period = ref('Last 30 days')
const sections = ['Overview', 'YouTube', 'Instagram', 'Reports', 'Settings']
const metrics = [
  { label: 'Total audience', value: '128.4K', change: '+8.2%', note: 'across both platforms' },
  { label: 'Total views', value: '2.84M', change: '+12.6%', note: 'in the selected period' },
  { label: 'Engagement rate', value: '5.8%', change: '+0.7%', note: 'average engagement' },
  { label: 'New followers', value: '6,240', change: '+9.4%', note: 'combined growth' }
]
const bars = [34, 48, 41, 62, 54, 72, 60, 82, 68, 90, 76, 96]
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <a class="brand" href="#" @click.prevent="active = 'Overview'">
        <span class="brand-mark">u</span>
        <span>unify<span class="brand-light">social</span></span>
      </a>
      <div class="workspace-label">WORKSPACE</div>
      <div class="workspace"><span class="workspace-avatar">SS</span><span><b>Creator workspace</b><small>Free demo</small></span><span class="chevron">⌄</span></div>
      <div class="nav-label">MENU</div>
      <nav>
        <button v-for="item in sections" :key="item" :class="{ selected: active === item }" @click="active = item">
          <span class="nav-icon">{{ ({Overview:'◫', YouTube:'▶', Instagram:'◎', Reports:'▤', Settings:'⚙'})[item] }}</span>{{ item }}
          <span v-if="item === 'Overview'" class="nav-dot"></span>
        </button>
      </nav>
      <div class="sidebar-bottom">
        <div class="help-card"><div class="help-icon">✦</div><b>Make sense of your growth</b><p>Your channels, brought together in one place.</p></div>
        <div class="profile"><div class="profile-avatar">SS</div><span><b>Sanjeev Singh</b><small>Demo account</small></span><span class="more">···</span></div>
      </div>
    </aside>

    <main class="main">
      <header class="topbar"><div class="breadcrumb">Workspace <span>/</span> <b>{{ active }}</b></div><div class="top-actions"><span class="demo-pill"><i></i> Demo data</span><button class="avatar-button">SS</button></div></header>
      <section class="content">
        <div class="heading-row"><div><div class="eyebrow">YOUR SOCIAL OVERVIEW</div><h1>{{ active === 'Overview' ? 'Good morning, Sanjeev' : active + ' overview' }} <span>✦</span></h1><p class="subheading">Here’s how your social channels are performing.</p></div><select v-model="period" aria-label="Select date range"><option>Last 7 days</option><option>Last 30 days</option><option>Last 90 days</option></select></div>

        <div class="notice"><span class="notice-icon">i</span><span><b>You're viewing sample data.</b> Connect your social accounts later to see your own analytics.</span><button @click="active = 'Settings'">Learn more ↗</button></div>

        <div class="section-heading"><div><h2>Performance snapshot</h2><p>A combined view of your connected channels.</p></div><span class="period-label">↗ {{ period }}</span></div>
        <div class="metrics-grid"><article class="metric-card" v-for="(metric, i) in metrics" :key="metric.label"><div class="metric-top"><span>{{ metric.label }}</span><span class="metric-symbol">{{ ['◉','▥','◌','↗'][i] }}</span></div><div class="metric-value">{{ metric.value }}</div><div class="metric-foot"><span class="positive">↗ {{ metric.change }}</span><span>{{ metric.note }}</span></div></article></div>

        <div class="lower-grid">
          <section class="panel chart-panel"><div class="panel-heading"><div><h2>Audience growth</h2><p>Combined followers and subscribers</p></div><span class="legend"><i></i> Total audience</span></div><div class="chart"><div class="y-labels"><span>140K</span><span>105K</span><span>70K</span><span>35K</span><span>0</span></div><div class="chart-area"><div class="grid-lines"><i v-for="n in 5" :key="n"></i></div><div class="bar-row"><div v-for="(bar, i) in bars" :key="i" class="bar-wrap"><div class="bar" :style="{height: bar + '%'}"></div></div></div><div class="x-labels"><span>Week 1</span><span>Week 2</span><span>Week 3</span><span>Week 4</span></div></div></div></section>
          <section class="panel channels-panel"><div class="panel-heading"><div><h2>Your channels</h2><p>Platform performance at a glance</p></div><button class="text-button" @click="active = 'Settings'">Connect +</button></div><div class="channel-row"><div class="platform-icon youtube">▶</div><div class="channel-info"><b>YouTube</b><small>Sample channel · 82.1K subscribers</small></div><span class="channel-growth">+6.4%</span></div><div class="channel-row"><div class="platform-icon instagram">◎</div><div class="channel-info"><b>Instagram</b><small>Sample profile · 46.3K followers</small></div><span class="channel-growth">+10.1%</span></div><div class="connect-note">Account connections will be added in a later development step.</div></section>
        </div>
        <footer>Unified Social Analytics <span>•</span> Early preview · Sample figures only</footer>
      </section>
    </main>
  </div>
</template>