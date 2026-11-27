<template>
  <HoverCard card-class="w-80" focusable>
    <span
      class="inline-flex items-center gap-1.5 whitespace-nowrap"
      :aria-label="`套餐报价：${item.pricing_label}${item.pricing_operation_label ? `，${item.pricing_operation_label}` : ''}`"
    >
      <StatusPill :label="item.pricing_label" :tone="item.pricing_tone" />
      <Icon
        v-if="item.pricing_operation_label"
        :icon="item.pricing_operation_tone === 'error' ? 'lucide:circle-alert' : 'lucide:clock-3'"
        class="h-3 w-3 shrink-0"
        :class="toneTextClasses[item.pricing_operation_tone]"
        aria-hidden="true"
      />
    </span>

    <template #content>
      <div class="space-y-2 text-xs leading-5">
        <div class="ui-status-title">套餐报价与优惠</div>
        <dl class="space-y-1">
          <div class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">计费地区</dt>
            <dd class="text-right font-medium text-foreground">{{ item.pricing_region_label }}</dd>
          </div>
          <div class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">Plus 月付</dt>
            <dd class="text-right font-medium text-foreground">{{ item.pricing_plus_label }}</dd>
          </div>
          <div class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">Plus 优惠</dt>
            <dd class="text-right font-medium" :class="toneTextClasses[item.pricing_plus_promo_tone]">
              {{ item.pricing_plus_promo_label }}
            </dd>
          </div>
          <div class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">Business 月付</dt>
            <dd class="text-right font-medium text-foreground">{{ item.pricing_business_label }}</dd>
          </div>
          <div class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">Business 促销</dt>
            <dd class="text-right font-medium" :class="toneTextClasses[item.pricing_business_promo_tone]">
              {{ item.pricing_business_promo_label }}
            </dd>
          </div>
          <div class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">查询时间</dt>
            <dd class="text-right tabular-nums text-foreground">{{ formatAccountDate(item.pricing_checked_at) }}</dd>
          </div>
        </dl>
        <dl v-if="item.pricing_operation_label || item.pricing_operation_error" class="space-y-1 border-t border-border/70 pt-2">
          <div v-if="item.pricing_operation_label" class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">最近操作</dt>
            <dd class="text-right font-medium" :class="toneTextClasses[item.pricing_operation_tone]">
              {{ item.pricing_operation_label }}
            </dd>
          </div>
          <div v-if="item.pricing_operation_at" class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">操作时间</dt>
            <dd class="text-right tabular-nums text-foreground">{{ formatAccountDate(item.pricing_operation_at) }}</dd>
          </div>
          <div v-if="item.pricing_operation_error" class="flex items-start justify-between gap-4">
            <dt class="shrink-0 text-muted-foreground">详情</dt>
            <dd class="break-words text-right text-foreground">{{ item.pricing_operation_error }}</dd>
          </div>
        </dl>
        <p class="border-t border-border/70 pt-2 text-muted-foreground">报价按账号当前出口地区查询，促销资格以实际结账页为准。</p>
      </div>
    </template>
  </HoverCard>
</template>

<script setup lang="ts">
import { Icon } from '@iconify/vue'
import { HoverCard, StatusPill } from 'nanocat-ui'

import type { Account, AccountPresentationTone } from '@/api/accounts'
import { formatAccountDate } from './viewUtils'

defineProps<{ item: Account }>()

const toneTextClasses: Record<AccountPresentationTone, string> = {
  neutral: 'text-muted-foreground',
  success: 'text-emerald-600 dark:text-emerald-400',
  warning: 'text-amber-600 dark:text-amber-400',
  error: 'text-rose-600 dark:text-rose-400',
  info: 'text-sky-600 dark:text-sky-400',
}
</script>
