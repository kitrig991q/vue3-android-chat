<template>
  <view class="chat-page">
    <scroll-view
      id="chat-scroll"
      class="chat-scroll"
      :scroll-y="true"
      :scroll-top="scrollTopTarget"
      :scroll-with-animation="false"
      :scroll-anchoring="isAnchored"
      :style="{ overflowAnchor: isAnchored ? 'auto' : 'none' }"
      lower-threshold="100"
      @scroll="onScroll"
      @scrolltolower="onScrollToLower"
      @touchstart="onTouchStart"
      @touchend="onTouchEnd"
      @touchcancel="onTouchEnd"
    >
      <view class="messages-wrapper">
        <view
          v-for="msg in messages"
          :key="msg.id"
          class="message-item"
          :class="msg.role"
        >
          <view class="content">{{ msg.content }}</view>
        </view>
      </view>
    </scroll-view>

    <view class="toolbar">
      <input
        v-model="draft"
        class="input"
        type="text"
        maxlength="200"
        placeholder="输入消息后点发送"
        confirm-type="send"
        @confirm="sendDraft"
      />
      <view class="btn btn-light" @tap="sendDraft">发送</view>
      <view class="btn btn-primary" @tap="startMockStream">流式回复</view>
    </view>

    <view class="anchor-indicator" :class="isAnchored ? 'on' : 'off'">
      {{ isAnchored ? '跟随中' : '暂停跟随' }}
    </view>

    <view v-if="!isAnchored" class="to-bottom-btn" @tap="scrollToBottom">↓</view>
  </view>
</template>

<script setup lang="ts">
import { nextTick, onBeforeUnmount, ref } from 'vue'

type ChatRole = 'user' | 'assistant'

interface ChatMessage {
  id: number
  role: ChatRole
  content: string
}

const messages = ref<ChatMessage[]>([
  { id: 1, role: 'assistant', content: '你好，我是 AI 助手。' },
  { id: 2, role: 'assistant', content: '这个页面默认会跟随最新消息。' },
  { id: 3, role: 'assistant', content: '当你上滑查看历史时，会自动暂停跟随。' }
])

const isAnchored = ref(true)
const scrollTop = ref(0)
const scrollTopTarget = ref(0)
const draft = ref('')
let lastScrollTop = 0
let streamTimer: ReturnType<typeof setInterval> | null = null
const isTouching = ref(false)

const onScroll = (e: any) => {
  const current = e.detail?.scrollTop ?? 0

  if (isTouching.value && current > 2 && isAnchored.value) {
    isAnchored.value = false
  }

  if (current > lastScrollTop && current > 15 && isAnchored.value) {
    isAnchored.value = false
  }

  if (current <= 10 && !isAnchored.value) {
    isAnchored.value = true
  }

  lastScrollTop = current
  scrollTop.value = current
}

const onScrollToLower = () => {
  isAnchored.value = true
}

const onTouchStart = () => {
  isTouching.value = true
  if (isAnchored.value) {
    isAnchored.value = false
  }
}

const onTouchEnd = () => {
  isTouching.value = false
  if (scrollTop.value <= 10) {
    isAnchored.value = true
  }
}

const scrollToBottom = async () => {
  isAnchored.value = true
  scrollTopTarget.value = 1
  await nextTick()
  scrollTopTarget.value = 0
}

const addUserMessage = () => {
  const id = Date.now()
  messages.value.push({
    id,
    role: 'user',
    content: `用户消息 ${id.toString().slice(-4)}`
  })
}

const sendDraft = () => {
  const text = draft.value.trim()
  if (!text) {
    return
  }
  messages.value.push({
    id: Date.now(),
    role: 'user',
    content: text
  })
  draft.value = ''
}

const appendChunk = (chunkText: string) => {
  const lastIndex = messages.value.length - 1
  if (lastIndex < 0 || messages.value[lastIndex].role !== 'assistant') {
    messages.value.push({
      id: Date.now(),
      role: 'assistant',
      content: ''
    })
  }
  messages.value[messages.value.length - 1].content += chunkText
}

const stopMockStream = () => {
  if (streamTimer) {
    clearInterval(streamTimer)
    streamTimer = null
  }
}

const startMockStream = () => {
  stopMockStream()
  const chunks = ['正在分析中，', '请继续查看，', '如果你现在上滑，', '页面将暂停自动跟随。']
  let index = 0
  streamTimer = setInterval(() => {
    if (index >= chunks.length) {
      stopMockStream()
      return
    }
    appendChunk(chunks[index])
    index += 1
  }, 500)
}

onBeforeUnmount(() => {
  stopMockStream()
})
</script>

<style lang="scss">
.chat-page {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f4f6f9;
}

.chat-scroll {
  flex: 1;
  transform: rotate(180deg);
  transform-origin: center;
  overflow-anchor: auto;
}

.messages-wrapper {
  display: flex;
  flex-direction: column;
  padding: 24rpx;
}

.message-item {
  max-width: 78%;
  margin: 12rpx 0;
  border-radius: 16rpx;
  padding: 16rpx 18rpx;
  line-height: 1.55;
  transform: rotate(180deg);
  transform-origin: center;

  &.assistant {
    align-self: flex-start;
    color: #1f2937;
    background: #ffffff;
    box-shadow: 0 2rpx 14rpx rgba(0, 0, 0, 0.06);
  }

  &.user {
    align-self: flex-end;
    color: #ffffff;
    background: #2f7ef8;
  }
}

.toolbar {
  display: flex;
  gap: 16rpx;
  padding: 16rpx 24rpx 28rpx;
  background: #ffffff;
  border-top: 1rpx solid #e5e7eb;

  .btn {
    min-width: 112rpx;
    text-align: center;
    border-radius: 14rpx;
    padding: 16rpx 0;
    font-size: 28rpx;
  }

  .btn-light {
    color: #1f2937;
    background: #f3f4f6;
  }

  .btn-primary {
    color: #ffffff;
    background: #2563eb;
  }

  .input {
    flex: 1;
    min-height: 68rpx;
    padding: 0 20rpx;
    border-radius: 14rpx;
    background: #f3f4f6;
    font-size: 28rpx;
    color: #111827;
  }
}

.to-bottom-btn {
  position: fixed;
  right: 36rpx;
  bottom: 170rpx;
  width: 82rpx;
  height: 82rpx;
  border-radius: 50%;
  background: rgba(17, 24, 39, 0.72);
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 42rpx;
  z-index: 99;
}

.anchor-indicator {
  position: fixed;
  left: 24rpx;
  bottom: 182rpx;
  padding: 8rpx 14rpx;
  border-radius: 999rpx;
  font-size: 22rpx;
  z-index: 99;

  &.on {
    color: #065f46;
    background: rgba(16, 185, 129, 0.18);
  }

  &.off {
    color: #92400e;
    background: rgba(245, 158, 11, 0.2);
  }
}
</style>
