<!--
  -   Copyright (C) 2025 huangdihd
  -
  -   This program is free software: you can redistribute it and/or modify
  -   it under the terms of the GNU General Public License as published by
  -   the Free Software Foundation, either version 3 of the License, or
  -   (at your option) any later version.
  -
  -   This program is distributed in the hope that it will be useful,
  -   but WITHOUT ANY WARRANTY; without even the implied warranty of
  -   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  -   GNU General Public License for more details.
  -
  -   You should have received a copy of the GNU General Public License
  -   along with this program.  If not, see <https://www.gnu.org/licenses/>.
  -->

<script setup lang="ts">

import { getPerformance } from "~~/api/performance";
import PageHeader from "~~/composables/PageHeader.vue";
import { getBots } from "~~/api/bot";
import { useConfig } from "~~/composables/useConfig";


const TotalBotCount = ref(0)
const AvailableBotCount = ref(0)
const JoinedBotCount = ref(0)

const cpuUsage = ref(0)
const memoryUsage = ref(0)

const config = useConfig()

const botStats = computed(() => [
  { label: '已进入游戏', value: JoinedBotCount.value },
  { label: '可用', value: AvailableBotCount.value },
  { label: '总数', value: TotalBotCount.value }
])

function usageColor(value: number) {
  if (value >= 90) return 'error'
  if (value >= 70) return 'warning'
  return 'primary'
}

async function refreshBotCount() {
  const bots = await getBots()
  TotalBotCount.value = bots.length
  AvailableBotCount.value = 0
  JoinedBotCount.value = 0
  for (const bot of bots) {
    if (bot.available) {
      AvailableBotCount.value++
    }
    if (bot.server === 'Game') {
      JoinedBotCount.value++
    }
  }
}

async function refreshPerformance() {
  const performance = await getPerformance()
  cpuUsage.value = performance.cpu
  memoryUsage.value = performance.memory
}


let botsTimerId: number | undefined


onMounted(() => {
  refreshBotCount()
  refreshPerformance()
  botsTimerId = window.setInterval(() => {
    refreshBotCount()
    refreshPerformance()
  }, config.value.bots_fetch_interval)
});

onUnmounted(() => {
  if (botsTimerId !== undefined) {
    clearInterval(botsTimerId)
    botsTimerId = undefined
  }
})


</script>

<template>
  <div class="flex flex-col gap-5 p-6 lg:p-8">
    <PageHeader title="首页" subtitle="机器人与主机运行概览" />
    <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
      <UCard>
        <template #header>
          <h3 class="font-semibold text-highlighted">机器人在线状态</h3>
        </template>
        <div class="flex select-none items-center justify-around gap-4 py-2">
          <div v-for="stat in botStats" :key="stat.label" class="flex flex-col items-center gap-1">
            <span class="text-4xl font-bold tabular-nums text-highlighted">{{ stat.value }}</span>
            <span class="text-xs text-muted">{{ stat.label }}</span>
          </div>
        </div>
      </UCard>
      <UCard>
        <template #header>
          <h3 class="font-semibold text-highlighted">面板所在主机性能</h3>
        </template>
        <div class="flex select-none flex-col gap-5 py-1">
          <div class="flex items-center gap-4">
            <span class="w-10 shrink-0 text-sm text-muted">CPU</span>
            <UProgress :model-value="cpuUsage" :max="100" :color="usageColor(cpuUsage)" size="lg" />
            <span class="w-16 shrink-0 text-right text-sm font-medium tabular-nums">{{ cpuUsage.toFixed(1) }}%</span>
          </div>
          <div class="flex items-center gap-4">
            <span class="w-10 shrink-0 text-sm text-muted">内存</span>
            <UProgress :model-value="memoryUsage" :max="100" :color="usageColor(memoryUsage)" size="lg" />
            <span class="w-16 shrink-0 text-right text-sm font-medium tabular-nums">{{ memoryUsage.toFixed(1) }}%</span>
          </div>
        </div>
      </UCard>
    </div>
  </div>
</template>
