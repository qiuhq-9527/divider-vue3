<template>
  <div ref="dividerRef" :class="['divider', `divider-${direction}`]" :style="{
    '--divider-line-color': currentLineColor,
    '--divider-hover-color': currentHighlightColor,
    '--divider-container-width': containerWidthRem + 'rem',
    '--divider-line-width': lineWidthRem + 'rem',
    '--divider-hover-line-width': hoverLineWidthRem + 'rem'
  }" @mousedown="handleMouseDown"></div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

interface StyleConfig {
  color?: string
  highlightColor?: string
  containerWidth?: number
  lineWidth?: number
  hoverLineWidth?: number
}

interface ResizeEndEvent {
  direction: string
  prevPercent: number
  nextPercent: number
}

const props = withDefaults(defineProps<{
  /** Drag direction: 'x' for horizontal, 'y' for vertical */
  direction?: 'x' | 'y'
  /** Minimum size in rem units */
  minSize?: number
  /** Style configuration object */
  style?: StyleConfig
}>(), {
  direction: 'x',
  minSize: 10,
  style: () => ({})
})

const emit = defineEmits<{
  resizeEnd: [event: ResizeEndEvent]
}>()

const isResizing = ref(false)
const dividerRef = ref<HTMLDivElement | null>(null)

/** Default style configuration */
const defaultStyle: Required<StyleConfig> = {
  color: '#9ca3af',
  highlightColor: '#60a5fa',
  containerWidth: 0.625,
  lineWidth: 0.125,
  hoverLineWidth: 0.2
}

/** Merged style configuration */
const styleConfig = computed(() => ({
  ...defaultStyle,
  ...props.style
}))

const currentLineColor = computed(() => styleConfig.value.color)
const currentHighlightColor = computed(() => styleConfig.value.highlightColor)
const containerWidthRem = computed(() => styleConfig.value.containerWidth)
const lineWidthRem = computed(() => styleConfig.value.lineWidth)
const hoverLineWidthRem = computed(() => styleConfig.value.hoverLineWidth)

/** Get previous sibling element */
const getPrevElement = (): Element | null => {
  return dividerRef.value?.previousElementSibling ?? null
}

/** Get next sibling element */
const getNextElement = (): Element | null => {
  return dividerRef.value?.nextElementSibling ?? null
}

/** Get parent container element */
const getContainerElement = (): Element | null => {
  return dividerRef.value?.parentElement ?? null
}

/** Handle mouse down event to start resizing */
const handleMouseDown = (e: MouseEvent): void => {
  e.preventDefault()
  isResizing.value = true

  const startPos = props.direction === 'x' ? e.clientX : e.clientY

  const prevEl = getPrevElement() as HTMLElement | null
  const nextEl = getNextElement() as HTMLElement | null
  const containerEl = getContainerElement() as HTMLElement | null

  if (!prevEl || !nextEl || !containerEl) {
    console.warn('Divider: Unable to find adjacent elements')
    return
  }

  const isHorizontal = props.direction === 'x'
  const startPrevSize = isHorizontal ? prevEl.offsetWidth : prevEl.offsetHeight
  const startNextSize = isHorizontal ? nextEl.offsetWidth : nextEl.offsetHeight
  const totalSize = isHorizontal ? containerEl.offsetWidth : containerEl.offsetHeight

  const minSizeInPixels = props.minSize! * 16

  let lastPrevPercent = (startPrevSize / totalSize) * 100
  let lastNextPercent = (startNextSize / totalSize) * 100
  let isAtLimit = false

  const handleMouseMove = (moveEvent: MouseEvent): void => {
    const delta = (isHorizontal ? moveEvent.clientX : moveEvent.clientY) - startPos

    const newPrevSize = startPrevSize + delta
    const newNextSize = startNextSize - delta

    const hitMinLimit = newPrevSize < minSizeInPixels || newNextSize < minSizeInPixels

    if (hitMinLimit) {
      if (isAtLimit) return
      isAtLimit = true
    } else {
      isAtLimit = false
    }

    const prevPercent = (newPrevSize / totalSize) * 100
    const nextPercent = (newNextSize / totalSize) * 100

    const prevChanged = Math.abs(prevPercent - lastPrevPercent) > 0.01
    const nextChanged = Math.abs(nextPercent - lastNextPercent) > 0.01

    if (!prevChanged && !nextChanged) return

    prevEl.style.flexBasis = prevPercent + '%'
    nextEl.style.flexBasis = nextPercent + '%'

    lastPrevPercent = prevPercent
    lastNextPercent = nextPercent
  }

  const handleMouseUp = (): void => {
    isResizing.value = false
    window.removeEventListener('mousemove', handleMouseMove)
    window.removeEventListener('mouseup', handleMouseUp)

    const finalPrevPercent = (prevEl.offsetWidth / totalSize) * 100
    const finalNextPercent = (nextEl.offsetWidth / totalSize) * 100

    emit('resizeEnd', {
      direction: props.direction!,
      prevPercent: finalPrevPercent,
      nextPercent: finalNextPercent
    })
  }

  window.addEventListener('mousemove', handleMouseMove)
  window.addEventListener('mouseup', handleMouseUp)
}

</script>

<style scoped>
.divider {
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 100;
  background-color: transparent;
  user-select: none;
}

.divider-x {
  width: var(--divider-container-width);
  height: 100%;
  cursor: col-resize;
  flex-shrink: 0;
}

.divider-x::before {
  content: '';
  width: var(--divider-line-width);
  height: 20px;
  background-color: var(--divider-line-color);
  border-radius: 1px;
  transition: all 0.2s ease;
}

.divider-x:hover::before {
  background-color: var(--divider-hover-color);
  width: var(--divider-hover-line-width);
  height: 100%;
}

.divider-y {
  width: 100%;
  height: var(--divider-container-width);
  cursor: row-resize;
  flex-shrink: 0;
}

.divider-y::before {
  content: '';
  width: 20px;
  height: var(--divider-line-width);
  background-color: var(--divider-line-color);
  border-radius: 1px;
  transition: all 0.2s ease;
}

.divider-y:hover::before {
  background-color: var(--divider-hover-color);
  width: 100%;
  height: var(--divider-hover-line-width);
}
</style>
