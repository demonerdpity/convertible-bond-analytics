<script setup>
import { ref } from 'vue'

const props = defineProps({
  rows: {
    type: Array,
    required: true,
  },
  sortKey: {
    type: String,
    default: '',
  },
  sortDirection: {
    type: String,
    default: 'none', // 'none' | 'desc' | 'asc'
  },
})

const emit = defineEmits(['toggle-sort'])

const PURE_BOND_TOOLTIP = '按剩余票息和到期赎回价，结合信用评级参考收益率本地贴现估算。'
const CONVERSION_TOOLTIP =
  '每投入100元按当前转债价格买入后立即转股，对应的股票市值：100 ÷ 转债现价 ×（100 ÷ 转股价 × 正股价）。'
const REMAINING_SHARES_TOOLTIP =
  '按剩余未转股面值 ÷ 当前转股价计算的理论剩余可转股票数量（单位：万股），公式：剩余张数 × 100 ÷ 转股价 ÷ 10000；悬停数值可查看剩余张数与未转股比例。'
const REMAINING_SCALE_TOOLTIP =
  '当前尚未转股的可转债剩余面值余额（亿元，1张=100元面值）。'
const ISSUE_COUNT_TOOLTIP =
  '最初公开发行的可转债总张数（单位：张，1张=100元面值，按发行规模换算）；悬停数值可查看发行规模与剩余张数对比。'

const columns = [
  { key: 'bond_code', label: '债券代码', align: 'left', sticky: 'sticky-col-2', sortable: true },
  { key: 'bond_name', label: '债券简称', align: 'left', sticky: 'sticky-col-3', sortable: false },
  { key: 'bond_price', label: '转债最新价', digits: 3, sortable: true },
  { key: 'bond_change_pct', label: '转债涨跌幅', digits: 2, suffix: '%', signedColor: true, sortable: true },
  { key: 'stock_code', label: '正股代码', align: 'left', sortable: true },
  { key: 'stock_name', label: '正股简称', align: 'left', sortable: false },
  { key: 'stock_price', label: '正股最新价', digits: 2, sortable: true },
  { key: 'stock_change_pct', label: '正股涨跌幅', digits: 2, suffix: '%', signedColor: true, sortable: true },
  { key: 'conversion_price', label: '转股价', digits: 2, sortable: true },
  { key: 'conversion_value', label: '转股价值', digits: 4, sortable: true },
  { key: 'conversion_premium_pct', label: '转股溢价率', digits: 2, suffix: '%', sortable: true },
  { key: 'pure_bond_premium_pct', label: '纯债溢价率', digits: 2, suffix: '%', sortable: true },
  { key: 'put_trigger_price', label: '回售触发价', digits: 2, sortable: true },
  { key: 'call_trigger_price', label: '强赎触发价', digits: 2, sortable: true },
  { key: 'maturity_redemption_price', label: '到期赎回价', digits: 2, sortable: true },
  { key: 'pure_bond_value', label: '纯债价值', digits: 4, sortable: true, tooltip: PURE_BOND_TOOLTIP },
  {
    key: 'conversion_market_value_per_100',
    label: '每百元现价转股市值',
    digits: 4,
    sortable: true,
    highlight: true,
    tooltip: CONVERSION_TOOLTIP,
  },
  {
    key: 'remaining_convertible_shares_wan',
    label: '剩余可转股数',
    digits: 2,
    suffix: '万股',
    comma: true,
    sortable: true,
    tooltip: REMAINING_SHARES_TOOLTIP,
  },
  {
    key: 'remaining_scale_yi',
    label: '剩余规模',
    digits: 2,
    suffix: '亿',
    sortable: true,
    tooltip: REMAINING_SCALE_TOOLTIP,
  },
  {
    key: 'issue_bond_count',
    label: '最初发行张数',
    digits: 0,
    comma: true,
    suffix: '张',
    sortable: true,
    tooltip: ISSUE_COUNT_TOOLTIP,
  },
  { key: 'maturity_date', label: '转债到期日', align: 'center', sortable: true },
  { key: 'conversion_start_date', label: '开始转股日', align: 'center', sortable: true },
  { key: 'listing_date', label: '上市日期', align: 'center', sortable: true },
  { key: 'subscription_date', label: '申购日期', align: 'center', sortable: true },
]

const tooltipState = ref({
  visible: false,
  text: '',
  left: 0,
  top: 0,
})

function showTooltip(event, text) {
  const rect = event.currentTarget.getBoundingClientRect()
  const maxWidth = 320
  const left = Math.min(Math.max(8, rect.left), window.innerWidth - maxWidth - 12)
  const top = rect.bottom + 8
  tooltipState.value = {
    visible: true,
    text,
    left,
    top,
  }
}

function hideTooltip() {
  tooltipState.value.visible = false
}

function handleHeaderClick(col) {
  if (!col.sortable) return
  emit('toggle-sort', col.key)
}

function withComma(numStr) {
  const [intPart, decPart] = numStr.split('.')
  const grouped = intPart.replace(/\B(?=(\d{3})+(?!\d))/g, ',')
  return decPart !== undefined ? `${grouped}.${decPart}` : grouped
}

function formatCell(row, col) {
  const val = row[col.key]
  if (val === null || val === undefined || val === '') return '--'
  if (typeof val === 'number') {
    let fixed = col.digits != null ? val.toFixed(col.digits) : String(val)
    if (col.comma) fixed = withComma(fixed)
    return col.suffix ? `${fixed}${col.suffix}` : fixed
  }
  return String(val)
}

function valueClass(row, col) {
  const classes = []
  if (col.align === 'left') classes.push('align-left')
  if (col.align === 'center') classes.push('align-center')
  if (col.sticky) classes.push(col.sticky)

  const val = row[col.key]
  if (val === null || val === undefined || val === '') {
    classes.push('val-muted')
    return classes
  }

  if (col.key === 'conversion_market_value_per_100') {
    classes.push(val >= 100 ? 'col-discount' : 'col-highlight')
    return classes
  }

  if (col.signedColor && typeof val === 'number') {
    if (val > 0) classes.push('val-up')
    else if (val < 0) classes.push('val-down')
  }
  return classes
}

function earlyRedemptionTooltip(row) {
  const parts = ['已公告提前强赎']
  if (row.early_redemption_date) {
    parts.push(`强赎日：${row.early_redemption_date}`)
  }
  if (row.early_redemption_record_date) {
    parts.push(`强赎登记日(最后转股日)：${row.early_redemption_record_date}`)
  }
  if (row.early_redemption_price != null) {
    parts.push(`强赎价：${Number(row.early_redemption_price).toFixed(2)}元`)
  }
  return parts.join('；')
}

function remainingDetailTooltip(row) {
  const parts = []
  if (row.remaining_bond_count != null) {
    const count = Number(row.remaining_bond_count).toLocaleString('en-US')
    parts.push(`剩余未转股：${count} 张`)
  }
  if (row.remaining_scale_yi != null) {
    parts.push(`剩余规模：${Number(row.remaining_scale_yi).toFixed(2)} 亿元`)
  }
  if (row.remaining_ratio_pct != null) {
    parts.push(`未转股比例：${Number(row.remaining_ratio_pct).toFixed(2)}%`)
  }
  return parts.join('｜')
}

function issueCountTooltip(row) {
  const parts = []
  if (row.issue_scale_yi != null) {
    parts.push(`最初发行规模：${Number(row.issue_scale_yi).toFixed(2)} 亿元`)
  }
  if (row.remaining_bond_count != null) {
    const count = Number(row.remaining_bond_count).toLocaleString('en-US')
    let remainingText = `剩余未转股：${count} 张`
    if (row.remaining_ratio_pct != null) {
      remainingText += `（${Number(row.remaining_ratio_pct).toFixed(2)}%）`
    }
    parts.push(remainingText)
  }
  return parts.join('｜')
}

function bondUrl(row) {
  const prefix = row.bond_market === 1 ? 'sh' : 'sz'
  return `https://quote.eastmoney.com/bond/${prefix}${row.bond_code}.html`
}

function stockUrl(row) {
  if (!row.stock_code) return ''
  const prefix = row.stock_market === 1 ? 'sh' : 'sz'
  return `https://quote.eastmoney.com/${prefix}${row.stock_code}.html`
}
</script>

<template>
  <div class="table-scroll">
    <table class="cb-table">
      <thead>
        <tr>
          <th class="align-center sticky-col-1">序号</th>
          <th
            v-for="col in columns"
            :key="col.key"
            :class="[
              col.align === 'left' ? 'align-left' : col.align === 'center' ? 'align-center' : '',
              col.sticky || '',
              col.sortable ? 'sortable' : '',
              col.highlight ? 'col-highlight' : '',
            ]"
            @click="handleHeaderClick(col)"
          >
            <span>{{ col.label }}</span>
            <span
              v-if="col.tooltip"
              class="help-icon"
              @mouseenter="showTooltip($event, col.tooltip)"
              @mouseleave="hideTooltip"
              @click.stop
            >
              ⓘ
            </span>
            <span
              v-if="col.sortable"
              class="sort-arrow"
              :class="{ inactive: sortKey !== col.key || sortDirection === 'none' }"
            >
              <template v-if="sortKey === col.key && sortDirection === 'asc'">↑</template>
              <template v-else-if="sortKey === col.key && sortDirection === 'desc'">↓</template>
              <template v-else>⇅</template>
            </span>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(row, index) in rows" :key="row.bond_code">
          <td class="align-center sticky-col-1 val-muted">{{ index + 1 }}</td>
          <td v-for="col in columns" :key="col.key" :class="valueClass(row, col)">
            <template v-if="col.key === 'bond_name'">
              <a :href="bondUrl(row)" target="_blank" rel="noopener noreferrer">
                {{ row.bond_name }}
              </a>
              <span
                v-if="row.is_early_redemption"
                class="redeem-badge"
                @mouseenter="showTooltip($event, earlyRedemptionTooltip(row))"
                @mouseleave="hideTooltip"
              >
                强赎
              </span>
            </template>
            <a
              v-else-if="col.key === 'stock_name' && row.stock_code"
              :href="stockUrl(row)"
              target="_blank"
              rel="noopener noreferrer"
            >
              {{ row.stock_name || '--' }}
            </a>
            <template
              v-else-if="col.key === 'remaining_convertible_shares_wan' && row.remaining_bond_count != null"
            >
              <span
                class="cell-tip"
                @mouseenter="showTooltip($event, remainingDetailTooltip(row))"
                @mouseleave="hideTooltip"
              >
                {{ formatCell(row, col) }}
              </span>
            </template>
            <template v-else-if="col.key === 'issue_bond_count' && row.issue_bond_count != null">
              <span
                class="cell-tip"
                @mouseenter="showTooltip($event, issueCountTooltip(row))"
                @mouseleave="hideTooltip"
              >
                {{ formatCell(row, col) }}
              </span>
            </template>
            <template v-else-if="col.key === 'maturity_date' && row.is_early_redemption">
              <span>{{ formatCell(row, col) }}</span>
              <span
                class="redeem-badge"
                @mouseenter="showTooltip($event, earlyRedemptionTooltip(row))"
                @mouseleave="hideTooltip"
              >
                强赎
              </span>
            </template>
            <template v-else>
              {{ formatCell(row, col) }}
            </template>
          </td>
        </tr>
      </tbody>
    </table>
  </div>

  <div
    v-if="tooltipState.visible"
    class="floating-tooltip"
    :style="{ left: `${tooltipState.left}px`, top: `${tooltipState.top}px` }"
  >
    {{ tooltipState.text }}
  </div>
</template>
