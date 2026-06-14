<template>
  <canvas ref="canvasRef" class="w-full h-full bg-black cursor-crosshair"
    @click="onClick" @wheel.prevent="onWheel" />
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { useSkyStore } from '../store/sky'

const store = useSkyStore()
const canvasRef = ref<HTMLCanvasElement | null>(null)
let animId = 0

function draw() {
  const canvas = canvasRef.value
  if (!canvas) { animId = requestAnimationFrame(draw); return }
  const ctx = canvas.getContext('2d')!
  const w = canvas.width = canvas.offsetWidth * 2
  const h = canvas.height = canvas.offsetHeight * 2
  const cx = w / 2, cy = h / 2
  const scale = Math.min(w, h) * store.zoom

  // background
  ctx.fillStyle = '#000814'
  ctx.fillRect(0, 0, w, h)

  // random background stars
  const rng = (seed: number) => { let s = seed; return () => { s = (s * 16807) % 2147483647; return s / 2147483647 } }
  const r = rng(42)
  for (let i = 0; i < 300; i++) {
    ctx.fillStyle = `rgba(255,255,255,${r() * 0.4})`
    ctx.beginPath()
    ctx.arc(r() * w, r() * h, r() * 1.5, 0, Math.PI * 2)
    ctx.fill()
  }

  // grid
  if (store.showGrid) {
    ctx.strokeStyle = 'rgba(100,100,200,0.15)'
    ctx.lineWidth = 1
    for (let dec = -60; dec <= 60; dec += 30) {
      ctx.beginPath()
      for (let ra = 0; ra <= 24; ra += 0.5) {
        const [x, y] = store.projectStar(ra, dec, cx, cy, scale)
        if (x < -500) continue
        ra === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y)
      }
      ctx.stroke()
    }
    for (let ra = 0; ra < 24; ra += 2) {
      ctx.beginPath()
      for (let dec = -90; dec <= 90; dec += 5) {
        const [x, y] = store.projectStar(ra, dec, cx, cy, scale)
        if (x < -500) continue
        dec === -90 ? ctx.moveTo(x, y) : ctx.lineTo(x, y)
      }
      ctx.stroke()
    }

    // grid tick labels
    ctx.fillStyle = 'rgba(180,180,255,0.8)'
    ctx.font = `${11 * store.zoom}px system-ui`
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'

    // equatorial coordinate ticks: RA labels (0h, 6h, 12h, 18h) at dec=0
    const raTicks = [0, 6, 12, 18]
    for (const ra of raTicks) {
      const [x, y] = store.projectStar(ra, 0, cx, cy, scale)
      if (x > 0 && x < w && y > 0 && y < h) {
        const label = `${ra}h`
        ctx.font = `${11 * store.zoom}px system-ui`
        const metrics = ctx.measureText(label)
        const labelW = metrics.width + 8 * store.zoom
        const labelH = 16 * store.zoom
        const labelX = x - labelW / 2
        const labelY = y - 16 * store.zoom
        ctx.fillStyle = 'rgba(0,5,20,0.7)'
        ctx.fillRect(labelX, labelY, labelW, labelH)
        ctx.fillStyle = 'rgba(150,150,255,0.95)'
        ctx.fillText(label, x, y - 8 * store.zoom)
      }
    }

    // equatorial coordinate ticks: Dec labels (-60°, -30°, 0°, +30°, +60°) at ra=0
    const decTicks = [-60, -30, 0, 30, 60]
    for (const dec of decTicks) {
      const [x, y] = store.projectStar(0, dec, cx, cy, scale)
      if (x > 0 && x < w && y > 0 && y < h) {
        const sign = dec > 0 ? '+' : ''
        const label = `${sign}${dec}°`
        ctx.font = `${11 * store.zoom}px system-ui`
        const metrics = ctx.measureText(label)
        const labelW = metrics.width + 8 * store.zoom
        const labelH = 16 * store.zoom
        const labelX = x + 10 * store.zoom
        const labelY = y - labelH / 2
        ctx.fillStyle = 'rgba(0,5,20,0.7)'
        ctx.fillRect(labelX, labelY, labelW, labelH)
        ctx.fillStyle = 'rgba(150,150,255,0.95)'
        ctx.fillText(label, x + 14 * store.zoom, y)
      }
    }

    // horizontal coordinate ticks: altitude circles (30°, 60°) - 0° is horizon drawn separately
    ctx.strokeStyle = 'rgba(0,200,100,0.15)'
    ctx.lineWidth = 1
    const altCircles = [30, 60]
    for (const alt of altCircles) {
      ctx.beginPath()
      const altRad = alt * Math.PI / 180
      const r = (Math.PI / 2 - altRad) * scale * 0.45
      ctx.arc(cx + store.panX, cy + store.panY, r, 0, Math.PI * 2)
      ctx.stroke()
    }

    // altitude labels (30°, 60°) on north direction
    const altLabels = [30, 60]
    for (const alt of altLabels) {
      const altRad = alt * Math.PI / 180
      const r = (Math.PI / 2 - altRad) * scale * 0.45
      const x = cx + store.panX
      const y = cy + store.panY - r
      const label = `${alt}°`
      ctx.font = `${11 * store.zoom}px system-ui`
      const metrics = ctx.measureText(label)
      const labelW = metrics.width + 8 * store.zoom
      const labelH = 16 * store.zoom
      const labelX = x - labelW / 2
      const labelY = y - 18 * store.zoom
      ctx.fillStyle = 'rgba(0,20,10,0.7)'
      ctx.fillRect(labelX, labelY, labelW, labelH)
      ctx.fillStyle = 'rgba(100,220,150,0.95)'
      ctx.fillText(label, x, y - 10 * store.zoom)
    }

    // horizon azimuth ticks
    const azLabels = [
      { az: 0, label: '北' },
      { az: 45, label: '东北' },
      { az: 90, label: '东' },
      { az: 135, label: '东南' },
      { az: 180, label: '南' },
      { az: 225, label: '西南' },
      { az: 270, label: '西' },
      { az: 315, label: '西北' }
    ]
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    const horizonR = (Math.PI / 2) * scale * 0.45
    for (const { az, label } of azLabels) {
      const azRad = az * Math.PI / 180
      const x = cx + store.panX + (horizonR + 15 * store.zoom) * Math.sin(azRad)
      const y = cy + store.panY - (horizonR + 15 * store.zoom) * Math.cos(azRad)
      ctx.font = `bold ${12 * store.zoom}px system-ui`
      const metrics = ctx.measureText(label)
      const labelW = metrics.width + 10 * store.zoom
      const labelH = 20 * store.zoom
      const labelX = x - labelW / 2
      const labelY = y - labelH / 2
      ctx.fillStyle = 'rgba(0,20,10,0.75)'
      ctx.beginPath()
      ctx.roundRect(labelX, labelY, labelW, labelH, 4 * store.zoom)
      ctx.fill()
      ctx.fillStyle = 'rgba(100,220,150,0.95)'
      ctx.fillText(label, x, y)

      // small tick mark
      const x1 = cx + store.panX + (horizonR - 5 * store.zoom) * Math.sin(azRad)
      const y1 = cy + store.panY - (horizonR - 5 * store.zoom) * Math.cos(azRad)
      const x2 = cx + store.panX + (horizonR + 5 * store.zoom) * Math.sin(azRad)
      const y2 = cy + store.panY - (horizonR + 5 * store.zoom) * Math.cos(azRad)
      ctx.strokeStyle = 'rgba(100,220,150,0.6)'
      ctx.lineWidth = 2
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()
    }
  }

  // constellation lines
  if (store.showConstLines) {
    ctx.strokeStyle = 'rgba(100,180,255,0.4)'
    ctx.lineWidth = 1.5
    for (const c of store.CONSTELLATIONS) {
      for (const [i, j] of c.lines) {
        const s1 = store.STARS[i], s2 = store.STARS[j]
        const [x1, y1] = store.projectStar(s1.ra, s1.dec, cx, cy, scale)
        const [x2, y2] = store.projectStar(s2.ra, s2.dec, cx, cy, scale)
        if (x1 < -500 || x2 < -500) continue
        ctx.beginPath()
        ctx.moveTo(x1, y1)
        ctx.lineTo(x2, y2)
        ctx.stroke()
      }
    }
  }

  // stars
  for (const star of store.STARS) {
    const [x, y] = store.projectStar(star.ra, star.dec, cx, cy, scale)
    if (x < -500 || x > w + 500 || y < -500 || y > h + 500) continue
    const radius = store.starRadius(star.mag)
    const color = store.spectralColor(star.spectral)

    // glow
    const gradient = ctx.createRadialGradient(x, y, 0, x, y, radius * 3)
    gradient.addColorStop(0, color)
    gradient.addColorStop(1, 'transparent')
    ctx.fillStyle = gradient
    ctx.beginPath()
    ctx.arc(x, y, radius * 3, 0, Math.PI * 2)
    ctx.fill()

    // core
    ctx.fillStyle = color
    ctx.beginPath()
    ctx.arc(x, y, radius, 0, Math.PI * 2)
    ctx.fill()

    // label
    if (store.showLabels && star.mag < 2.5) {
      ctx.fillStyle = 'rgba(200,200,255,0.7)'
      ctx.font = `${10 * store.zoom}px system-ui`
      ctx.fillText(star.name, x + radius + 4, y + 4)
    }
  }

  // horizon
  ctx.strokeStyle = 'rgba(0,200,100,0.3)'
  ctx.lineWidth = 2
  ctx.beginPath()
  for (let az = 0; az <= 360; az += 5) {
    const azRad = az * Math.PI / 180
    const r = (Math.PI / 2) * scale * 0.45
    const x = cx + store.panX + r * Math.sin(azRad)
    const y = cy + store.panY - r * Math.cos(azRad)
    az === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y)
  }
  ctx.closePath()
  ctx.stroke()

  // constellation labels
  if (store.showLabels) {
    ctx.fillStyle = 'rgba(100,180,255,0.8)'
    ctx.font = `bold ${12 * store.zoom}px system-ui`
    for (const c of store.CONSTELLATIONS) {
      const midStar = store.STARS[c.stars[0]]
      const [x, y] = store.projectStar(midStar.ra, midStar.dec, cx, cy, scale)
      if (x < -500) continue
      ctx.fillText(c.nameCn, x - 20, y - 15 * store.zoom)
    }
  }

  animId = requestAnimationFrame(draw)
}

function onClick(e: MouseEvent) {
  const canvas = canvasRef.value!
  const rect = canvas.getBoundingClientRect()
  const x = (e.clientX - rect.left) * 2
  const y = (e.clientY - rect.top) * 2
  const cx = canvas.width / 2, cy = canvas.height / 2
  const scale = Math.min(canvas.width, canvas.height) * store.zoom
  store.selectStar(x, y, cx, cy, scale)
}

function onWheel(e: WheelEvent) {
  store.zoom = Math.max(0.3, Math.min(3, store.zoom + (e.deltaY > 0 ? -0.1 : 0.1)))
}

onMounted(() => draw())
onUnmounted(() => cancelAnimationFrame(animId))
</script>
