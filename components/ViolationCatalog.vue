<!--
  Trigger for the 17 cheating-event types recorded by the exam monitor.

  The inline trigger stays inside the "Deteksi" row on slide 6; selecting it
  opens a master-detail dialog: the 17 labels on the left, the selected
  violation's shape, detection rule and consequence on the right. Copy comes
  from web/docs/EXAM_SECURITY_CHEAT_DETECTION.md and the VIOLATION_TYPES map in
  web/src/hooks/useExamSecurity.js so labels match the monitor.
-->
<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue'

const violations = [
  {
    code: 'tab_switch',
    label: 'Perpindahan tab',
    severity: 1,
    status: 'Aktif',
    shape: 'Berpindah ke tab lain atau membuka aplikasi lain saat soal masih terbuka.',
    detect: 'visibilitychange: halaman terdeteksi tersembunyi.',
    effect: 'Layar soal ditutup sementara dan kejadian dikirim ke monitor.',
  },
  {
    code: 'window_blur',
    label: 'Kehilangan fokus',
    severity: 1,
    status: 'Aktif, kecuali SEB',
    shape: 'Jendela ujian kehilangan fokus karena murid mengklik jendela atau aplikasi lain.',
    detect: 'window.blur yang bertahan lebih dari 500 md.',
    effect: 'Tercatat dengan jeda 10 detik, agar kedip fokus tidak dihitung berulang.',
    note: 'Dipasang sebagai lapis kedua setelah perpindahan tab.',
  },
  {
    code: 'fullscreen_exit',
    label: 'Keluar fullscreen',
    severity: 1,
    status: 'Aktif',
    shape: 'Keluar dari mode layar penuh, misalnya menekan Esc.',
    detect: 'fullscreenchange yang bertahan melewati tenggang 5 detik.',
    effect: 'Layar penuh dipulihkan otomatis; setelah toleransi tiga kali, sesi dikunci.',
    note: 'Keluar sesaat lalu kembali dalam 5 detik tidak dicatat.',
  },
  {
    code: 'mouse_leave',
    label: 'Kursor keluar area',
    severity: 0.5,
    status: 'Nonaktif bawaan',
    shape: 'Mengarahkan kursor keluar dari jendela ujian.',
    detect: 'mouseleave pada halaman ujian.',
    effect: 'Tidak dicatat pada konfigurasi ujian saat ini.',
    note: 'Terlalu sensitif: kursor sering keluar saat murid membaca soal.',
  },
  {
    code: 'forbidden_key',
    label: 'Tombol terlarang',
    severity: 1,
    status: 'Aktif',
    shape: 'Menekan pintasan terlarang seperti Ctrl/Cmd+C, Ctrl+P, F12, Alt+Tab, atau pintasan tangkapan layar.',
    detect: 'keydown capture; kombinasi dikenali dan diblokir sebelum berjalan.',
    effect: 'Pintasan tidak berfungsi dan kejadian dicatat; PrintScreen memicu penutup layar.',
    note: 'Mencakup Ctrl+Shift+3/4/5 di macOS; sebagian OS menelan pintasan ini sebelum sampai ke halaman.',
  },
  {
    code: 'page_refresh',
    label: 'Refresh halaman',
    severity: 2,
    status: 'Aktif',
    shape: 'Memuat ulang halaman dengan F5, Ctrl+R, atau tombol refresh.',
    detect: 'beforeunload saat halaman dimuat ulang.',
    effect: 'Tercatat; di desktop, meninggalkan halaman lewat pagehide dapat mengunci sesi.',
    note: 'Jawaban tersimpan otomatis, jadi refresh tidak menghapus jawaban.',
  },
  {
    code: 'copy_attempt',
    label: 'Percobaan copy',
    severity: 1,
    status: 'Aktif',
    shape: 'Menyalin teks soal lewat Ctrl+C, menu, atau seleksi.',
    detect: 'copy event; aksi diblokir.',
    effect: 'Tidak ada teks yang tersalin dan kejadian dicatat.',
  },
  {
    code: 'cut_attempt',
    label: 'Percobaan cut',
    severity: 1,
    status: 'Aktif',
    shape: 'Memotong teks soal lewat Ctrl+X atau menu.',
    detect: 'cut event; aksi diblokir.',
    effect: 'Tidak ada teks yang terpotong dan kejadian dicatat.',
  },
  {
    code: 'paste_attempt',
    label: 'Percobaan paste',
    severity: 0.5,
    status: 'Aktif',
    shape: 'Menempel teks dari luar ke halaman ujian.',
    detect: 'paste event; kolom isian jawaban dikecualikan.',
    effect: 'Tempelan di luar kolom jawaban diblokir dan dicatat.',
    note: 'Paste tetap diizinkan di input, textarea, dan contentEditable untuk jawaban uraian.',
  },
  {
    code: 'right_click',
    label: 'Klik kanan',
    severity: 0.5,
    status: 'Aktif',
    shape: 'Membuka menu klik kanan pada soal.',
    detect: 'contextmenu dari mouse; menu diblokir.',
    effect: 'Menu tidak muncul dan kejadian dicatat.',
    note: 'Tekan lama di layar sentuh tidak dihitung — sering terjadi saat menekan tombol Ragu-ragu.',
  },
  {
    code: 'dev_tools',
    label: 'Developer tools',
    severity: 2,
    status: 'Aktif',
    shape: 'Membuka developer tools lewat F12 atau menu browser.',
    detect: 'Selisih tinggi jendela diperiksa tiap 1,5 detik; F12 diblokir.',
    effect: 'Tercatat di monitor.',
    note: 'Paling rawan salah deteksi karena ukuran jendela bisa berubah tanpa niat curang.',
  },
  {
    code: 'print_attempt',
    label: 'Percobaan print',
    severity: 1,
    status: 'Aktif',
    shape: 'Membuka dialog cetak lewat Ctrl+P atau menu browser.',
    detect: 'beforeprint.',
    effect: 'Tercatat di monitor setiap kali dialog cetak dibuka.',
  },
  {
    code: 'print_screen',
    label: 'Print screen',
    severity: 1,
    status: 'Aktif',
    shape: 'Menekan PrintScreen atau pintasan tangkapan layar desktop dan macOS.',
    detect: 'keydown; tombol dikenali sebelum halaman tergambar.',
    effect: 'Layar soal langsung ditutup, lalu kejadian dicatat.',
    note: 'Tombol Volume ↓ + Power di Android tidak terdeteksi dari web; kiosk SEB/FEK yang menutup celah ini.',
  },
  {
    code: 'rapid_tab_switch',
    label: 'Tab switch berulang',
    severity: 2,
    status: 'Aktif',
    shape: 'Bolak-balik tab dengan cepat, biasanya untuk mencari jawaban.',
    detect: 'Tiga perpindahan tab dalam lima detik.',
    effect: 'Tercatat sebagai kejadian berbobot tinggi bersama refresh dan DevTools.',
  },
  {
    code: 'window_resize',
    label: 'Ubah ukuran jendela',
    severity: 0.5,
    status: 'Nonaktif bawaan',
    shape: 'Mengubah ukuran jendela browser, misalnya untuk merekam layar.',
    detect: 'resize pada jendela.',
    effect: 'Tidak dicatat pada konfigurasi ujian saat ini.',
    note: 'Terlalu banyak perubahan ukuran yang bukan kecurangan.',
  },
  {
    code: 'touch_gesture',
    label: 'Gestur sentuh mencurigakan',
    severity: 1,
    status: 'Aktif di perangkat sentuh',
    shape: 'Menyentuh layar dengan tiga jari atau lebih — gestur tangkapan layar di Android dan iOS.',
    detect: 'touchstart atau touchmove dengan tiga jari atau lebih.',
    effect: 'Gestur diblokir, layar soal ditutup, lalu kejadian dicatat.',
  },
  {
    code: 'multi_window',
    label: 'Layar terbagi (split screen)',
    severity: 1,
    status: 'Aktif di mobile',
    shape: 'Membuka soal berdampingan dengan aplikasi lain (split screen Android atau Split View iPadOS).',
    detect: 'Viewport ≤ 72% layar, menyusut sampai ≤ 80% dari ukuran awal, atau pane < 300 px; bertahan 1,5 detik. Hanya mobile.',
    effect: 'Layar soal ditutup dan baru bisa dilanjutkan setelah split screen ditutup; dicatat per episode.',
    note: 'Split screen yang aktif sebelum ujian dimulai sudah ditolak di halaman pengantar.',
  },
]

const severityLabels = { 2: 'Tinggi', 1: 'Sedang', 0.5: 'Rendah' }

const isOpen = ref(false)
const activeIndex = ref(0)
const triggerRef = ref(null)
const overlayRef = ref(null)
const closeRef = ref(null)
const indexButtons = ref([])

const active = computed(() => violations[activeIndex.value])

function pad(index) {
  return String(index + 1).padStart(2, '0')
}

function show() {
  if (isOpen.value) return
  isOpen.value = true
  activeIndex.value = 0
  nextTick(() => closeRef.value?.focus())
}

function close() {
  if (!isOpen.value) return
  isOpen.value = false
  nextTick(() => triggerRef.value?.focus())
}

function select(index, { focus = false } = {}) {
  activeIndex.value = index
  if (focus) nextTick(() => indexButtons.value[index]?.focus())
}

function step(delta) {
  const next = Math.min(Math.max(activeIndex.value + delta, 0), violations.length - 1)
  if (next !== activeIndex.value) select(next, { focus: true })
}

function onOverlayKeydown(event) {
  if (!isOpen.value) return

  if (event.key === 'Escape') {
    event.preventDefault()
    close()
    return
  }

  if (event.key === 'ArrowDown' || event.key === 'ArrowRight') {
    event.preventDefault()
    step(1)
    return
  }

  if (event.key === 'ArrowUp' || event.key === 'ArrowLeft') {
    event.preventDefault()
    step(-1)
    return
  }

  if (event.key === 'Home') {
    event.preventDefault()
    select(0, { focus: true })
    return
  }

  if (event.key === 'End') {
    event.preventDefault()
    select(violations.length - 1, { focus: true })
    return
  }

  if (event.key !== 'Tab') return

  // Keep focus inside the dialog while it is open.
  const focusables = overlayRef.value?.querySelectorAll(
    'button:not([disabled]):not([tabindex="-1"])',
  )
  if (!focusables || focusables.length === 0) return

  const first = focusables[0]
  const last = focusables[focusables.length - 1]
  const current = document.activeElement

  if (event.shiftKey && (current === first || !overlayRef.value?.contains(current))) {
    event.preventDefault()
    last.focus()
  } else if (!event.shiftKey && current === last) {
    event.preventDefault()
    first.focus()
  }
}

function onWindowKeydown(event) {
  if (event.key === 'Escape' && isOpen.value) close()
}

onMounted(() => window.addEventListener('keydown', onWindowKeydown))
onBeforeUnmount(() => window.removeEventListener('keydown', onWindowKeydown))
</script>

<template>
  <div class="vc-sentence">
    <button
      ref="triggerRef"
      type="button"
      class="vc-trigger"
      aria-haspopup="dialog"
      :aria-expanded="isOpen"
      @click.stop.prevent="show"
      @keydown.enter.stop.prevent="show"
      @keydown.space.stop.prevent="show"
    >
      17 jenis kejadian
      <span class="i-lucide-arrow-up-right vc-trigger-icon" aria-hidden="true" />
    </button> tercatat dan tampil di monitor.

    <Transition name="vc-fade">
      <div
        v-if="isOpen"
        ref="overlayRef"
        class="vc-overlay"
        role="presentation"
        @click.self="close"
        @keydown.stop="onOverlayKeydown"
      >
        <section
          class="vc-dialog"
          role="dialog"
          aria-modal="true"
          aria-labelledby="vc-dialog-title"
        >
          <header class="vc-dialog-head">
            <div>
              <h2 id="vc-dialog-title" class="vc-dialog-title">17 Jenis Kecurangan</h2>
              <p class="vc-dialog-sub">Kejadian yang tercatat dan tampil di monitor ujian.</p>
            </div>
            <button
              ref="closeRef"
              type="button"
              class="vc-icon-button"
              aria-label="Tutup daftar kecurangan"
              @click="close"
            >
              <span class="i-lucide-x" aria-hidden="true" />
            </button>
          </header>

          <div class="vc-dialog-main">
            <nav class="vc-index" aria-label="Daftar jenis kecurangan">
              <button
                v-for="(item, index) in violations"
                :key="item.code"
                :ref="(el) => (indexButtons[index] = el)"
                type="button"
                class="vc-index-item"
                :class="{ 'is-active': index === activeIndex }"
                :tabindex="index === activeIndex ? 0 : -1"
                :aria-current="index === activeIndex ? 'true' : undefined"
                @click="select(index)"
              >
                <span class="vc-index-num" aria-hidden="true">{{ pad(index) }}</span>
                <span class="vc-index-label">{{ item.label }}</span>
              </button>
            </nav>

            <div class="vc-detail" aria-live="polite">
              <p class="vc-detail-meta">
                <span class="vc-severity">
                  <span
                    class="vc-severity-dot"
                    :data-severity="active.severity"
                    aria-hidden="true"
                  />
                  {{ severityLabels[active.severity] }}
                </span>
                <span class="vc-code">{{ active.code }}</span>
                <span class="vc-status">{{ active.status }}</span>
              </p>

              <h3 class="vc-detail-title">{{ active.label }}</h3>
              <p class="vc-shape">{{ active.shape }}</p>

              <dl class="vc-facts">
                <div class="vc-fact">
                  <dt>Cara terdeteksi</dt>
                  <dd>{{ active.detect }}</dd>
                </div>
                <div class="vc-fact">
                  <dt>Akibat tercatat</dt>
                  <dd>{{ active.effect }}</dd>
                </div>
              </dl>

              <p v-if="active.note" class="vc-note">
                <strong>Catatan.</strong> {{ active.note }}
              </p>
            </div>
          </div>
        </section>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
/* ------------------------------------------------------------- trigger -- */

.vc-sentence {
  min-width: 0;
}

.vc-trigger {
  display: inline-flex;
  align-items: center;
  gap: 0.1rem;
  margin: 0;
  padding: 0.05em 0.28em;
  border: 0;
  border-radius: 3px;
  background: var(--brand-tint);
  color: var(--brand);
  font: inherit;
  font-weight: 600;
  line-height: inherit;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-decoration-color: rgba(194, 65, 12, 0.35);
  text-underline-offset: 3px;
  cursor: pointer;
  transition: background-color 120ms ease-out, text-decoration-color 120ms ease-out;
}

.vc-trigger:hover {
  background: #f8e2d6;
  text-decoration-color: var(--brand);
}

.vc-trigger:active {
  background: #f3d3c1;
}

.vc-trigger:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

.vc-trigger-icon {
  font-size: 13px;
  transform: translate(-1px, 1px);
  transition: transform 160ms cubic-bezier(0.16, 1, 0.3, 1);
}

.vc-trigger:hover .vc-trigger-icon,
.vc-trigger:focus-visible .vc-trigger-icon {
  transform: translate(0, 0);
}

/* -------------------------------------------------------------- dialog -- */

.vc-overlay {
  position: fixed;
  inset: 0;
  z-index: 30;
  display: grid;
  place-items: center;
  padding: 1.5rem 2rem;
  background: rgba(28, 26, 23, 0.44);
}

.vc-dialog {
  width: 100%;
  max-width: 760px;
  max-height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: var(--canvas);
  border: 1px solid var(--line);
  border-radius: 6px;
  box-shadow:
    0 24px 48px -24px rgba(28, 26, 23, 0.5),
    0 2px 6px rgba(28, 26, 23, 0.08);
}

.vc-dialog-head {
  flex: none;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1.5rem;
  padding: 1.1rem 1.4rem 1rem 1.6rem;
  border-bottom: 1px solid var(--line-soft);
}

.vc-dialog-title {
  margin: 0;
  font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
  font-size: 1.375rem;
  font-weight: 700;
  line-height: 1.18;
  letter-spacing: -0.022em;
  color: var(--ink);
}

.vc-dialog-sub {
  margin: 0.25rem 0 0;
  font-size: 0.8125rem;
  line-height: 1.45;
  color: var(--muted);
}

.vc-icon-button {
  flex: none;
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  margin-top: -0.15rem;
  border: 1px solid transparent;
  border-radius: 4px;
  background: transparent;
  color: var(--muted);
  font-size: 17px;
  cursor: pointer;
  transition: background-color 120ms ease-out, color 120ms ease-out;
}

.vc-icon-button:hover {
  background: var(--shell);
  color: var(--ink);
}

.vc-icon-button:active {
  background: var(--line-soft);
}

.vc-icon-button:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 1px;
}

.vc-dialog-main {
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: 244px 1fr;
}

/* ---------------------------------------------------------------- index -- */

.vc-index {
  min-height: 0;
  overflow-y: auto;
  padding: 0.35rem 0.4rem 0.5rem;
  border-right: 1px solid var(--line-soft);
  background: var(--shell);
}

.vc-index-item {
  width: 100%;
  display: grid;
  grid-template-columns: 1.5rem 1fr;
  column-gap: 0.5rem;
  align-items: center;
  min-height: 23px;
  margin: 0;
  padding: 0.15rem 0.5rem;
  border: 0;
  border-radius: 3px;
  background: transparent;
  color: var(--muted);
  font: inherit;
  font-size: 0.8125rem;
  font-weight: 500;
  line-height: 1.25;
  text-align: left;
  cursor: pointer;
  transition: background-color 120ms ease-out, color 120ms ease-out;
}

.vc-index-item:hover {
  background: #f1ede5;
  color: var(--ink);
}

.vc-index-item:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: -2px;
}

.vc-index-item.is-active {
  background: var(--brand-tint);
  color: var(--brand);
}

.vc-index-num {
  font-size: 0.625rem;
  font-weight: 500;
  line-height: 1;
  color: var(--soft);
  font-variant-numeric: tabular-nums;
}

.vc-index-item.is-active .vc-index-num {
  color: var(--brand);
}

.vc-index-label {
  min-width: 0;
}

/* --------------------------------------------------------------- detail -- */

.vc-detail {
  min-height: 0;
  overflow-y: auto;
  padding: 1rem 1.5rem 1.25rem;
}

.vc-detail-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem 0.7rem;
  margin: 0;
  font-size: 0.6875rem;
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--soft);
}

.vc-severity {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: var(--ink);
}

.vc-severity-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--soft);
}

.vc-severity-dot[data-severity='2'] {
  background: var(--brand);
}

.vc-severity-dot[data-severity='1'] {
  background: #a16207;
}

.vc-severity-dot[data-severity='0.5'] {
  background: #8a8378;
}

.vc-code {
  font-family: ui-monospace, 'SFMono-Regular', 'Cascadia Mono', monospace;
  font-size: 0.6875rem;
  font-weight: 400;
  letter-spacing: 0;
  text-transform: none;
  padding: 0.1rem 0.3rem;
  border: 1px solid var(--line-soft);
  border-radius: 3px;
  background: var(--canvas);
  color: var(--muted);
}

.vc-status {
  font-weight: 500;
  letter-spacing: 0.04em;
  color: var(--soft);
}

.vc-detail-title {
  margin: 0.5rem 0 0;
  font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
  font-size: 1.3125rem;
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
  color: var(--ink);
}

.vc-shape {
  margin: 0.55rem 0 0;
  max-width: 52ch;
  font-size: 0.875rem;
  line-height: 1.55;
  color: var(--ink);
}

.vc-facts {
  margin: 1rem 0 0;
  padding-top: 0.9rem;
  border-top: 1px solid var(--line-soft);
}

.vc-fact + .vc-fact {
  margin-top: 0.75rem;
}

.vc-fact dt {
  margin: 0;
  font-size: 0.625rem;
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--soft);
}

.vc-fact dd {
  margin: 0.2rem 0 0;
  font-size: 0.8125rem;
  line-height: 1.5;
  color: var(--muted);
}

.vc-note {
  margin: 0.9rem 0 0;
  padding-top: 0.75rem;
  border-top: 1px solid var(--line-soft);
  font-size: 0.78125rem;
  line-height: 1.5;
  color: var(--soft);
}

.vc-note strong {
  font-weight: 600;
  color: var(--muted);
}

/* -------------------------------------------------------------- motion -- */

.vc-fade-enter-active,
.vc-fade-leave-active {
  transition: opacity 140ms ease-out;
}

.vc-fade-enter-active .vc-dialog,
.vc-fade-leave-active .vc-dialog {
  transition: transform 180ms cubic-bezier(0.16, 1, 0.3, 1);
}

.vc-fade-enter-from,
.vc-fade-leave-to {
  opacity: 0;
}

.vc-fade-enter-from .vc-dialog,
.vc-fade-leave-to .vc-dialog {
  transform: translateY(6px);
}

@media (prefers-reduced-motion: reduce) {
  .vc-fade-enter-active,
  .vc-fade-leave-active,
  .vc-fade-enter-active .vc-dialog,
  .vc-fade-leave-active .vc-dialog,
  .vc-trigger,
  .vc-trigger-icon,
  .vc-index-item {
    transition: none;
  }
}
</style>
