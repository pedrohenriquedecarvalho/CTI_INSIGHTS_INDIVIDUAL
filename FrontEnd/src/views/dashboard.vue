<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import NavSidebar from '@/components/Sidebar.vue'
import { dashboardService, mensagemDeErro } from '../Service/api'

// Caminho do dado: Python grava no banco -> Spring GET /api/dashboard -> esta tela.

const moeda = (n) => {
  if (n == null || n === '') return '—'
  const valor = Number(n)
  if (Number.isNaN(valor)) return '—'
  return valor.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
}

const numero = (n) => {
  if (n == null || n === '') return '—'
  const valor = Number(n)
  if (Number.isNaN(valor)) return '—'
  return valor.toLocaleString('pt-BR', { maximumFractionDigits: 2 })
}

// O banco guarda a data em UTC sem fuso; marcamos como UTC e mostramos no horário de Brasília.
const dataHora = (t) => {
  if (!t) return '—'
  const str = String(t).trim()
  const iso = /[zZ]|[+-]\d{2}:?\d{2}$/.test(str) ? str : str + 'Z'
  const data = new Date(iso)
  if (Number.isNaN(data.getTime())) return '—'
  return data.toLocaleString('pt-BR', { timeZone: 'America/Sao_Paulo' })
}

const lote = ref(null)
const d = ref(null)
const erro = ref('')
const carregando = ref(false)
let relogio = null
let emAndamento = false

function pararPolling() {
  if (relogio) {
    clearInterval(relogio)
    relogio = null
  }
}

async function buscar() {
  if (emAndamento) return
  emAndamento = true

  if (!lote.value && !erro.value) {
    carregando.value = true
  }
  erro.value = ''

  try {
    const resp = await dashboardService.obter()
    lote.value = resp?.lote ?? null
    d.value = resp?.estatisticas ?? null
  } catch (e) {
    lote.value = null
    d.value = null
    erro.value = mensagemDeErro(e) // 404 = ainda não existe nenhum lote
  } finally {
    carregando.value = false
    emAndamento = false
  }

  const processando = lote.value?.status === 'PROCESSANDO'
  if (processando && !relogio) {
    relogio = setInterval(buscar, 5000)
  } else if (!processando) {
    pararPolling()
  }
}

onMounted(buscar)
onBeforeUnmount(pararPolling)

// ---------- dados para a tela ----------
const segmentos = computed(() => d.value?.porSegmento ?? [])

const niveis = computed(() => {
  const cores = { A: '#6d5bf8', B: '#38bdf8', C: '#f59e0b' }
  return (d.value?.porNivel ?? []).map((n) => ({
    nome: 'Nível ' + n.nivel,
    valor: Number(n.clientes) || 0,
    cor: cores[n.nivel] || '#94a3b8',
  }))
})

const meses = computed(() => d.value?.porMes ?? [])
const consultores = computed(() => d.value?.porConsultor ?? [])
const topClientes = computed(() => d.value?.topClientes ?? [])
const insights = computed(() => d.value?.insights ?? [])

const kpis = computed(() => {
  const r = d.value?.resumo
  const a = (d.value?.porNivel ?? []).find((n) => n.nivel === 'A')?.clientes ?? 0
  const total = Number(r?.totalClientes) || 0
  const invalidas = d.value?.qualidade?.linhasInvalidas ?? 0

  return [
    {
      label: 'Clientes',
      value: numero(total),
      delta: `${numero(invalidas)} linhas descartadas`,
    },
    {
      label: 'Faturamento total',
      value: moeda(r?.faturamentoTotal),
      delta: `Média ${moeda(r?.media)}`,
    },
    {
      label: 'Consultores',
      value: numero(consultores.value.length),
      delta: 'com carteira no lote',
    },
    {
      label: 'Clientes nível A',
      value: numero(a),
      delta: total > 0 ? `${((a / total) * 100).toFixed(1).replace('.', ',')}% da base` : '—',
    },
  ]
})

// donut
const raio = 52
const circunferencia = 2 * Math.PI * raio
const totalNiveis = computed(() => niveis.value.reduce((s, n) => s + n.valor, 0))

const donutSegmentos = computed(() => {
  let acumulado = 0
  return niveis.value.map((n) => {
    const fracao = totalNiveis.value > 0 ? n.valor / totalNiveis.value : 0
    const item = {
      ...n,
      comprimento: fracao * circunferencia,
      offset: -acumulado * circunferencia,
    }
    acumulado += fracao
    return item
  })
})

// linha (clientes por mês)
const pontos = computed(() => {
  const v = meses.value.map((m) => Number(m.clientes) || 0)
  if (v.length < 2) return ''
  const max = Math.max(...v)
  const min = Math.min(...v)
  const faixa = max - min || 1
  return v
    .map((y, i) => {
      const x = (i / (v.length - 1)) * 100
      const py = 100 - ((y - min) / faixa) * 100
      return `${x},${py}`
    })
    .join(' ')
})

const maiorSegmento = computed(() =>
  Math.max(1, ...segmentos.value.map((s) => Number(s.clientes) || 0))
)

const maiorConsultor = computed(() =>
  Math.max(1, ...consultores.value.map((c) => Number(c.faturamentoTotal) || 0))
)

function larguraPercentual(valor, maximo) {
  const pct = ((Number(valor) || 0) / (Number(maximo) || 1)) * 100
  return `${Math.max(0, Math.min(100, pct))}%`
}
</script>

<template>
  <div class="min-h-screen overflow-x-clip bg-[#070a17] text-slate-100 md:flex">
    <NavSidebar />

    <div class="min-w-0 flex-1 pt-16 md:pt-0">
      <div class="mx-auto w-full max-w-7xl px-4 py-6 sm:px-6 sm:py-8 lg:px-8">
        <header class="mb-6">
          <h1 class="text-2xl font-bold tracking-tight text-white sm:text-3xl">Dashboard</h1>
          <p v-if="lote" class="mt-1.5 flex flex-wrap items-center gap-x-2 gap-y-1 text-xs text-slate-400 sm:text-sm">
            <span class="break-all">
              Arquivo <strong class="font-semibold text-slate-200">{{ lote.arquivoNome }}</strong>
            </span>
            <span aria-hidden="true">·</span>
            <span>enviado em {{ dataHora(lote.enviadoEm) }}</span>
            <span aria-hidden="true">·</span>
            <span class="rounded-full bg-indigo-500/15 px-2 py-0.5 text-xs font-medium text-indigo-300">
              {{ lote.status }}
            </span>
          </p>
        </header>

        <p v-if="carregando && !lote && !erro" class="text-sm text-slate-400">
          Carregando...
        </p>

        <!-- Sem dados ainda / erro -->
        <section
          v-if="erro"
          role="alert"
          class="rounded-2xl border border-amber-500/20 bg-amber-500/5 p-5 sm:p-6"
        >
          <p class="text-sm font-semibold text-amber-300">{{ erro }}</p>
          <RouterLink
            to="/upload"
            class="mt-3 inline-flex items-center text-sm font-medium text-indigo-400 hover:text-indigo-300"
          >
            Ir para o upload
          </RouterLink>
        </section>

        <p v-else-if="lote && lote.status === 'PROCESSANDO'" class="text-sm text-slate-400">
          O Python ainda está processando a planilha. Esta tela atualiza sozinha a cada 5 segundos.
        </p>

        <p v-else-if="lote && lote.status === 'ERRO'" class="text-sm text-red-300" role="alert">
          O processamento falhou: {{ lote.mensagem || 'erro não especificado' }}
        </p>

        <p
          v-else-if="lote && lote.status === 'CONCLUIDO' && !d"
          class="text-sm text-slate-400"
        >
          O lote foi concluído, mas não há estatísticas disponíveis para exibição.
        </p>

        <template v-if="d">
          <!-- KPIs -->
          <section class="grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">
            <article
              v-for="kpi in kpis"
              :key="kpi.label"
              class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-5"
            >
              <p class="text-xs font-medium text-slate-400 sm:text-sm">{{ kpi.label }}</p>
              <p class="mt-2 break-words text-xl font-bold text-white sm:text-2xl">{{ kpi.value }}</p>
              <p class="mt-2 text-xs font-medium text-indigo-400">{{ kpi.delta }}</p>
            </article>
          </section>

          <!-- Evolução + níveis -->
          <section class="mt-6 grid grid-cols-1 gap-4 lg:grid-cols-[2fr_1fr]">
            <article class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-6">
              <h2 class="text-base font-bold text-white sm:text-lg">Contratações por mês</h2>
              <p class="mt-0.5 text-xs text-slate-400">Clientes que contrataram em cada mês</p>

              <svg
                v-if="pontos"
                viewBox="0 0 100 100"
                preserveAspectRatio="none"
                class="mt-6 h-40 w-full sm:h-48"
              >
                <polyline
                  :points="pontos"
                  fill="none"
                  stroke="#6d5bf8"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  vector-effect="non-scaling-stroke"
                />
              </svg>
              <p v-else class="mt-6 text-sm text-slate-500">
                Dados insuficientes para o gráfico (é preciso mais de um mês).
              </p>

              <div class="mt-3 flex justify-between gap-2 overflow-x-auto pb-1 text-xs text-slate-500">
                <span v-for="m in meses" :key="m.mes" class="shrink-0">{{ m.mes }}</span>
              </div>
            </article>

            <article class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-6">
              <h2 class="text-base font-bold text-white sm:text-lg">Distribuição por nível</h2>

              <div class="mt-4 flex justify-center">
                <svg viewBox="0 0 120 120" class="h-32 w-32 -rotate-90 sm:h-36 sm:w-36">
                  <circle
                    v-if="totalNiveis === 0"
                    cx="60"
                    cy="60"
                    :r="raio"
                    fill="none"
                    stroke="#1e293b"
                    stroke-width="14"
                  />
                  <circle
                    v-for="seg in donutSegmentos"
                    :key="seg.nome"
                    cx="60"
                    cy="60"
                    :r="raio"
                    fill="none"
                    :stroke="seg.cor"
                    stroke-width="14"
                    :stroke-dasharray="`${seg.comprimento} ${circunferencia}`"
                    :stroke-dashoffset="seg.offset"
                  />
                </svg>
              </div>

              <ul class="mt-4 space-y-2.5">
                <li
                  v-for="n in niveis"
                  :key="n.nome"
                  class="flex items-center justify-between gap-2 text-sm"
                >
                  <span class="flex min-w-0 items-center gap-2 text-slate-300">
                    <span
                      class="h-2.5 w-2.5 shrink-0 rounded-full"
                      :style="{ backgroundColor: n.cor }"
                    ></span>
                    <span class="truncate">{{ n.nome }}</span>
                  </span>
                  <span class="shrink-0 font-semibold text-white">{{ numero(n.valor) }}</span>
                </li>
              </ul>
            </article>
          </section>

          <!-- Segmentos + consultores -->
          <section class="mt-6 grid grid-cols-1 gap-4 lg:grid-cols-2">
            <article class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-6">
              <h2 class="text-base font-bold text-white sm:text-lg">Clientes por segmento</h2>
              <div class="mt-5 space-y-4">
                <div v-for="s in segmentos" :key="s.segmento" class="min-w-0">
                  <div class="mb-1.5 flex flex-wrap items-baseline justify-between gap-x-2 gap-y-0.5 text-xs text-slate-400">
                    <span class="break-words font-medium text-slate-300">{{ s.segmento }}</span>
                    <span class="shrink-0">
                      {{ numero(s.clientes) }} ({{ numero(s.percentual) }}%)
                    </span>
                  </div>
                  <div class="h-2.5 w-full overflow-hidden rounded-full bg-[#070a17]">
                    <div
                      class="h-full rounded-full bg-indigo-400 transition-all duration-300"
                      :style="{ width: larguraPercentual(s.clientes, maiorSegmento) }"
                    ></div>
                  </div>
                </div>
              </div>
            </article>

            <article class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-6">
              <h2 class="text-base font-bold text-white sm:text-lg">Faturamento por consultor</h2>
              <div class="mt-5 space-y-4">
                <div v-for="c in consultores" :key="c.consultor" class="min-w-0">
                  <div class="mb-1.5 flex flex-wrap items-baseline justify-between gap-x-2 gap-y-0.5 text-xs text-slate-400">
                    <span class="break-words font-medium text-slate-300">
                      {{ c.consultor }} · {{ numero(c.clientes) }} clientes
                    </span>
                    <span class="shrink-0 font-semibold text-slate-200">
                      {{ moeda(c.faturamentoTotal) }}
                    </span>
                  </div>
                  <div class="h-2.5 w-full overflow-hidden rounded-full bg-[#070a17]">
                    <div
                      class="h-full rounded-full bg-sky-400 transition-all duration-300"
                      :style="{ width: larguraPercentual(c.faturamentoTotal, maiorConsultor) }"
                    ></div>
                  </div>
                </div>
              </div>
            </article>
          </section>

          <!-- Tabela de segmentos -->
          <section class="mt-6 overflow-hidden rounded-2xl border border-indigo-500/10 bg-[#0e1226]">
            <header class="border-b border-indigo-500/10 px-4 py-4 sm:px-6">
              <h2 class="text-base font-bold text-white sm:text-lg">Resumo por segmento</h2>
            </header>
            <div class="overflow-x-auto">
              <table class="min-w-full divide-y divide-indigo-500/10 text-left text-xs sm:text-sm">
                <thead class="bg-[#070a17] text-slate-300">
                  <tr>
                    <th scope="col" class="whitespace-nowrap px-4 py-3 font-semibold sm:px-6">Segmento</th>
                    <th scope="col" class="whitespace-nowrap px-4 py-3 font-semibold sm:px-6">Clientes</th>
                    <th scope="col" class="whitespace-nowrap px-4 py-3 font-semibold sm:px-6">% da base</th>
                    <th scope="col" class="whitespace-nowrap px-4 py-3 font-semibold sm:px-6">Faturamento médio</th>
                    <th scope="col" class="whitespace-nowrap px-4 py-3 font-semibold sm:px-6">Mediana</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-indigo-500/10">
                  <tr v-for="s in segmentos" :key="s.segmento" class="hover:bg-white/[0.02]">
                    <td class="whitespace-nowrap px-4 py-3 font-semibold text-white sm:px-6">{{ s.segmento }}</td>
                    <td class="whitespace-nowrap px-4 py-3 text-slate-300 sm:px-6">{{ numero(s.clientes) }}</td>
                    <td class="whitespace-nowrap px-4 py-3 font-medium text-indigo-400 sm:px-6">
                      {{ numero(s.percentual) }}%
                    </td>
                    <td class="whitespace-nowrap px-4 py-3 text-slate-300 sm:px-6">{{ moeda(s.media) }}</td>
                    <td class="whitespace-nowrap px-4 py-3 text-slate-300 sm:px-6">{{ moeda(s.mediana) }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>

          <!-- Maiores clientes + insights -->...
          <section class="mt-6 grid grid-cols-1 gap-4 lg:grid-cols-2">
            <article class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-6">
              <h2 class="text-base font-bold text-white sm:text-lg">Maiores clientes</h2>
              <ul class="mt-4 divide-y divide-indigo-500/10 text-sm">
                <li
                  v-for="c in topClientes"
                  :key="c.codigo"
                  class="flex flex-col gap-1 py-2.5 first:pt-0 last:pb-0 sm:flex-row sm:items-center sm:justify-between sm:gap-3"
                >
                  <span class="min-w-0 break-words text-slate-300">
                    {{ c.nome }} <span class="text-xs text-slate-500">({{ c.codigo }})</span>
                  </span>
                  <span class="shrink-0 font-semibold text-white">{{ moeda(c.faturamento) }}</span>
                </li>
              </ul>
            </article>

            <article
              v-if="insights.length"
              class="min-w-0 rounded-2xl border border-indigo-500/10 bg-[#0e1226] p-4 sm:p-6"
            >
              <h2 class="text-base font-bold text-white sm:text-lg">Insights</h2>
              <ul class="mt-4 list-disc space-y-2.5 pl-5 text-sm text-slate-300">
                <li v-for="(frase, i) in insights" :key="i" class="break-words">{{ frase }}</li>
              </ul>
            </article>
          </section>
        </template>
      </div>
    </div>
  </div>
</template>