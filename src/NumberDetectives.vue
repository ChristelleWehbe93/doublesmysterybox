<script setup>
  import { computed, ref } from 'vue'

  const forms = ['Base-ten blocks', 'Standard form', 'Word form', 'Expanded form']
  const small = ['zero', 'one', 'two', 'three', 'four', 'five', 'six', 'seven', 'eight', 'nine', 'ten', 'eleven', 'twelve', 'thirteen', 'fourteen', 'fifteen', 'sixteen', 'seventeen', 'eighteen', 'nineteen']
  const tens = ['', '', 'twenty', 'thirty', 'forty', 'fifty', 'sixty', 'seventy', 'eighty', 'ninety']

  const cfg = ref({ mode: 'solo', teams: 2, challenge: 'normal', rounds: 12, sound: true })
  const phase = ref('setup')
  const g = ref(null)
  const best = ref(getBest())

  function getBest() {
    try { return +localStorage.getItem('detectiveMysteryBest') || 0 } catch { return 0 }
  }

  function shuffle(a) {
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1))
      ;[a[i], a[j]] = [a[j], a[i]]
    }
    return a
  }

  function words(n) {
    const r = n % 100
    return small[Math.floor(n / 100)] + ' hundred' + (r ? ' ' + (r < 20 ? small[r] : tens[Math.floor(r / 10)] + (r % 10 ? '-' + small[r % 10] : '')) : '')
  }

  function blocks(n) {
    const h = Math.floor(n / 100), t = Math.floor(n / 10) % 10, o = n % 10
    const rect = (x, y, w, z, c) => `<rect x="${x}" y="${y}" width="${w}" height="${z}" fill="${c}" stroke="#28445c" stroke-width=".65"/>`
    let s = '<svg viewBox="0 0 390 190" class="mx-auto block h-auto w-full max-w-155" role="img" aria-label="Base-ten block diagram">'
    for (let i = 0; i < h; i++) {
      const x = 8 + (i % 3) * 53, y = 8 + Math.floor(i / 3) * 53
      s += rect(x, y, 48, 48, '#82b9f2')
      for (let j = 1; j < 10; j++) s += `<path d="M${x + j * 4.8} ${y}v48 M${x} ${y + j * 4.8}h48" stroke="#467ba9" stroke-width=".45"/>`
    }
    for (let i = 0; i < t; i++) {
      const x = 180 + (i % 5) * 15, y = 8 + Math.floor(i / 5) * 66
      for (let j = 0; j < 10; j++) s += rect(x, y + j * 4.8, 4.8, 4.8, '#75d2a0')
    }
    for (let i = 0; i < o; i++) s += rect(280 + (i % 3) * 19, 8 + Math.floor(i / 3) * 19, 4.8, 4.8, '#f6c55c')
    return s + '<g font-size="11" fill="#183153" text-anchor="middle"><text x="85" y="180">Hundreds</text><text x="215" y="180">Tens</text><text x="302" y="180">Ones</text></g></svg>'
  }

  const show = (n, f) =>
    f === 0 ? blocks(n) : f === 1 ? String(n) : f === 2 ? words(n) :
    [Math.floor(n / 100) * 100, (Math.floor(n / 10) % 10) * 10, n % 10].filter(Boolean).join(' + ')

  function beep(ok) {
    if (!cfg.value.sound) return
    try {
      const a = new (window.AudioContext || window.webkitAudioContext)(), o = a.createOscillator(), gn = a.createGain()
      o.connect(gn); gn.connect(a.destination)
      o.frequency.value = ok ? 660 : 220; gn.gain.value = .08
      o.start(); o.stop(a.currentTime + .18); o.onended = () => a.close()
    } catch { /* no audio */ }
  }

  const team = computed(() => g.value.team)
  const active = computed(() => g.value.tie ? g.value.tie.group[g.value.tie.pos] : g.value.index % g.value.scores.length)
  const target = computed(() => g.value.targets[g.value.step])
  const points = computed(() => g.value.rewards[g.value.index * (g.value.mixed ? 3 : 1) + g.value.step])
  const label = (i) => (team.value ? 'Team ' + (i + 1) : 'Your score')

  const progress = computed(() => {
    const x = g.value
    if (x.tie) return `⚡ Tie-breaker • Team ${active.value + 1} • ${x.tie.pos + 1} of ${x.tie.group.length}`
    return `Round ${x.index + 1} of ${x.total}${x.mixed ? ' • Part ' + (x.step + 1) + ' of 3' : ''}${x.team ? ' • Team ' + (active.value + 1) + '’s turn' : ''}`
  })
  const fill = computed(() => g.value.tie ? 100 : (100 * (g.value.index + g.value.step / g.value.targets.length)) / g.value.total)
  const question = computed(() => g.value.tie ? 'Choose the expanded form.' : `Look at the ${forms[g.value.source].toLowerCase()}. Choose the ${forms[target.value].toLowerCase()}.`)
  const prompt = computed(() => g.value.tie ? g.value.tie.n : show(g.value.n, g.value.source))
  const nextLabel = computed(() => g.value.tie ? 'Continue tie-breaker' : g.value.index === g.value.total - 1 && g.value.step === g.value.targets.length - 1 ? 'See results' : 'Next question →')

  const winners = computed(() => {
    const max = Math.max(...g.value.scores)
    return g.value.scores.map((s, i) => (s === max ? 'Team ' + (i + 1) : null)).filter(Boolean)
  })

  function start() {
    const c = cfg.value, isTeam = c.mode === 'team', mixed = c.challenge === 'mixed', k = isTeam ? c.teams : 1
    const total = c.rounds * k
    const deck = []
    for (let a = 0; a < 4; a++) for (let b = 0; b < 4; b++) if (a !== b) deck.push([a, b])
    const rewards = []
    let last = 0
    for (let i = 0; i < total * (mixed ? 3 : 1); i++) {
      const ch = [10, 15, 20, 25, 30, 35, 40, 45, 50].filter((v) => v !== last)
      last = ch[Math.floor(Math.random() * ch.length)]
      rewards.push(last)
    }
    g.value = {
      team: isTeam, mixed, total, rewards, deck: shuffle(deck),
      nums: shuffle(Array.from({ length: 900 }, (_, i) => i + 100)),
      scores: Array(k).fill(0), stats: forms.map(() => [0, 0]),
      index: 0, step: 0, n: 0, source: 0, targets: [], bonus: true,
      options: [], answered: false, picked: null, feedback: '', tie: null, tieCounter: 0,
    }
    phase.value = 'game'
    newRound()
  }

  function newRound() {
    const x = g.value
    x.step = 0
    x.bonus = true
    x.n = x.nums[x.index]
    if (x.index % 12 === 0) shuffle(x.deck)
    const [s, t] = x.deck[x.index % 12]
    x.source = s
    x.targets = x.mixed ? shuffle([0, 1, 2, 3].filter((v) => v !== s)) : [t]
    setupQuestion()
  }

  function setupQuestion() {
    const x = g.value, n = x.n
    const h = Math.floor(n / 100), t = Math.floor(n / 10) % 10, o = n % 10
    const pool = shuffle([...new Set([h * 100 + o * 10 + t, t * 100 + h * 10 + o, n + 10, n - 10, n + 1, n - 1, n + 100, n - 100])].filter((v) => v >= 100 && v <= 999 && v !== n))
    x.options = shuffle([n, ...pool.slice(0, 2)])
    x.answered = false
    x.picked = null
    x.feedback = ''
  }

  function answer(v) {
    const x = g.value
    if (x.answered) return
    x.answered = true
    x.picked = v
    const ok = v === x.n
    x.stats[target.value][1]++
    if (ok) { x.stats[target.value][0]++; x.scores[active.value] += points.value } else x.bonus = false
    const extra = x.mixed && x.step === 2 && x.bonus
    if (extra) x.scores[active.value] += 10
    x.feedback = ok ? `🌟 Excellent! +${points.value} points${extra ? ' +10 bonus!' : ''}` : 'Good try! The correct answer is highlighted in green.'
    beep(ok)
  }

  function next() {
    const x = g.value
    if (x.tie) return advanceTie()
    if (++x.step < x.targets.length) setupQuestion()
    else if (++x.index < x.total) newRound()
    else finish()
  }

  function quit() {
    if (g.value.tie) {
      if (confirm('Cancel this adventure and return to setup?')) { g.value.tie = null; phase.value = 'setup' }
    } else if (confirm('End this game and see your results?')) finish()
  }

  function finish() {
    const x = g.value
    if (x.team && new Set(x.scores).size !== x.scores.length) return startTie()
    x.tie = null
    if (!x.team) {
      try { localStorage.setItem('detectiveMysteryBest', Math.max(...x.scores, getBest())) } catch { /* storage unavailable */ }
      best.value = getBest()
    }
    phase.value = 'result'
  }

  function startTie() {
    const x = g.value
    const value = Math.max(...x.scores.filter((v, i) => x.scores.indexOf(v) !== i))
    x.tie = { group: x.scores.map((v, i) => (v === value ? i : -1)).filter((i) => i >= 0), pos: 0, results: [], n: 0, start: 0 }
    tieQuestion()
  }

  function tieQuestion() {
    const x = g.value, t = x.tie
    t.n = x.nums[x.total + (x.tieCounter++ % (900 - x.total))]
    x.answered = false
    x.picked = null
    x.feedback = ''
    x.options = shuffle([t.n, t.n === 999 ? t.n - 1 : t.n + 1, t.n >= 990 ? t.n - 10 : t.n + 10])
    t.start = performance.now()
  }

  function tieAnswer(v) {
    const x = g.value, t = x.tie
    if (x.answered) return
    x.answered = true
    x.picked = v
    t.results.push({ i: active.value, ok: v === t.n, elapsed: performance.now() - t.start })
    x.feedback = v === t.n ? '🌟 Correct!' : 'Good try!'
    beep(v === t.n)
  }

  function advanceTie() {
    const x = g.value, t = x.tie
    if (++t.pos < t.group.length) return tieQuestion()
    const c = t.results.filter((r) => r.ok).sort((a, b) => a.elapsed - b.elapsed)
    if (c.length) x.scores[c[0].i]++
    x.tie = null
    finish()
  }

  const correctOf = (x) => (x.tie ? x.tie.n : x.n)
  const choiceHtml = (v) => (g.value.tie ? show(v, 3) : show(v, target.value))
  const choiceClass = (v) => {
    const x = g.value
    if (!x.answered) return 'border-violet-300 bg-violet-50 hover:brightness-95'
    if (v === correctOf(x)) return 'border-green-600 bg-green-100'
    return v === x.picked ? 'border-red-500 bg-red-100' : 'border-violet-300 bg-violet-50 opacity-60'
  }

  const panel = 'my-3.5 rounded-3xl bg-white p-4 shadow-lg shadow-blue-900/10 sm:p-5.5'
  const btn = 'cursor-pointer rounded-xl bg-[#0071ce] px-3.5 py-2.5 font-bold text-white hover:brightness-95 focus-visible:outline-3 focus-visible:outline-offset-2 focus-visible:outline-amber-500 disabled:cursor-default disabled:opacity-60'
  const field = 'rounded-xl border-2 border-slate-300 bg-white px-3.5 py-2.5'
</script>

<template>
  <section :class="panel">
    <h1 class="text-center text-[clamp(28px,5vw,42px)] font-bold">🕵️ Number Detectives</h1>
    <p class="mb-5 mt-1 text-center text-slate-500">One number, four different ways! • Grade 2 Math</p>

    <div v-if="phase === 'setup'" class="flex flex-col items-center gap-3">
      <label class="font-bold">
        Game mode
        <select v-model="cfg.mode" :class="[field, 'ml-2']">
          <option value="solo">⭐ Solo Quest</option>
          <option value="team">🔵🟢 Team Battle</option>
        </select>
      </label>
      <label v-if="cfg.mode === 'team'" class="font-bold">
        Number of teams
        <select v-model.number="cfg.teams" :class="[field, 'ml-2']">
          <option>2</option><option>3</option><option>4</option>
        </select>
      </label>
      <label class="font-bold">
        Challenge
        <select v-model="cfg.challenge" :class="[field, 'ml-2']">
          <option value="normal">All four forms</option>
          <option value="mixed">Mixed – find all three other forms</option>
        </select>
      </label>
      <label class="font-bold">
        Rounds
        <select v-model.number="cfg.rounds" :class="[field, 'ml-2']">
          <option>12</option><option>24</option><option>36</option>
        </select>
      </label>
      <label class="font-bold"><input v-model="cfg.sound" type="checkbox" class="mr-2" />Sound effects</label>
      <p class="text-sm text-slate-500">🎁 Mystery points: 10–50 • Mixed challenge bonus: +10</p>
      <button :class="btn" @click="start">Start adventure!</button>
      <p class="text-sm text-slate-500">Solo high score: {{ best }}</p>
    </div>

    <div v-else-if="phase === 'game'" class="flex flex-wrap justify-center gap-2.5">
      <div
        v-for="(s, i) in g.scores"
        :key="i"
        class="min-w-35 flex-1 rounded-2xl bg-violet-100 p-3.5 text-center font-bold text-violet-800"
        :class="{ 'outline-3 outline-amber-500': i === active }"
      >
        {{ label(i) }}<strong class="block text-4xl">{{ s }}</strong>
      </div>
    </div>
  </section>

  <section v-if="phase === 'game'" :class="panel">
    <div class="text-center text-slate-500">{{ progress }}</div>
    <div class="mb-4 mt-2 h-2.5 overflow-hidden rounded-lg bg-slate-200">
      <div class="h-full bg-emerald-500 transition-all" :style="{ width: fill + '%' }"></div>
    </div>
    <div v-if="g.tie" class="mx-auto mb-3 w-fit rounded-full bg-amber-100 px-4 py-2 font-extrabold text-amber-800">🏆 Fastest correct answer earns 1 bonus point</div>
    <div v-else class="mx-auto mb-3 w-fit rounded-full bg-amber-100 px-4 py-2 font-extrabold text-amber-800">🎁 Worth {{ points }} points!</div>

    <h2 class="text-center text-xl font-bold">{{ question }}</h2>
    <div class="my-5 overflow-hidden rounded-2xl border-2 border-dashed border-indigo-200 bg-slate-50 p-4 text-center text-[clamp(25px,5vw,48px)] font-extrabold wrap-anywhere" v-html="prompt"></div>

    <div class="grid grid-cols-[repeat(auto-fit,minmax(200px,1fr))] gap-3" role="group" aria-label="Answer choices">
      <button
        v-for="v in g.options"
        :key="v"
        :disabled="g.answered"
        :class="['min-h-21 cursor-pointer rounded-xl border-2 px-2 py-4 text-[clamp(20px,4vw,26px)] font-bold text-slate-800 disabled:cursor-default', choiceClass(v)]"
        @click="g.tie ? tieAnswer(v) : answer(v)"
        v-html="choiceHtml(v)"
      ></button>
    </div>

    <div class="m-4 min-h-8 text-center text-2xl font-extrabold" aria-live="polite">{{ g.feedback }}</div>
    <div class="flex flex-col items-center gap-3">
      <button v-if="g.answered" :class="btn" @click="next">{{ nextLabel }}</button>
      <button class="cursor-pointer rounded-xl bg-slate-200 px-3.5 py-2.5 font-bold text-slate-700" @click="quit">End game</button>
    </div>
  </section>

  <section v-else-if="phase === 'result'" :class="panel">
    <div class="text-center text-2xl font-extrabold">
      {{ g.team ? '🏆 ' + winners.join(' & ') + (winners.length > 1 ? ' tie!' : ' wins!') : '🎉 Adventure complete!' }}
    </div>
    <p class="mt-2 text-center font-bold">{{ g.scores.map((s, i) => label(i) + ': ' + s).join(' | ') }}</p>
    <h3 class="mb-2 mt-5 text-lg font-bold">Learning report</h3>
    <table class="w-full border-collapse text-left">
      <thead><tr><th class="p-2">Form tested</th><th class="p-2">Correct</th><th class="p-2">Accuracy</th></tr></thead>
      <tbody>
        <tr v-for="([c, t], i) in g.stats" :key="i" class="border-t border-slate-200">
          <td class="p-2">{{ forms[i] }}</td>
          <td class="p-2">{{ c }} / {{ t }}</td>
          <td class="p-2">{{ t ? Math.round((c / t) * 100) + '%' : 'Not tested' }}</td>
        </tr>
      </tbody>
    </table>
    <p class="my-3 text-center text-sm text-slate-500">The report measures recognition of each answer form, not written production.</p>
    <div class="flex justify-center"><button :class="btn" @click="phase = 'setup'">Play again</button></div>
  </section>
</template>
