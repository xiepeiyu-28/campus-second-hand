<template>
  <view class="page">
    <!-- 聊天消息列表 -->
    <scroll-view scroll-y class="chat-messages" :scroll-into-view="scrollToId">
      <view class="time-tip">校园二手交易提醒：线下交易请注意安全</view>

      <view
        v-for="(msg, index) in messages"
        :key="index"
        :id="'msg-' + index"
        class="msg-row"
        :class="msg.side === 'right' ? 'right' : 'left'"
      >
        <view class="avatar">{{ msg.side === 'right' ? '👤' : '🏪' }}</view>
        <view class="msg-content">
          <view class="msg-bubble">{{ msg.text }}</view>
        </view>
      </view>
    </scroll-view>

    <!-- 底部输入栏 -->
    <view class="chat-input-bar">
      <input
        class="input"
        v-model="inputText"
        placeholder="输入消息..."
        confirm-type="send"
        @confirm="sendMsg"
      />
      <button class="send-btn" :disabled="!inputText.trim()" @click="sendMsg">发送</button>
    </view>
  </view>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const inputText = ref('')
const messages = ref([])
const scrollToId = ref('')
const goodsId = ref(null)

onLoad((options) => {
  goodsId.value = options.id

  // 模拟从本地读取历史聊天记录（实际项目中这里应该请求后端接口）
  const history = uni.getStorageSync('chat_history_' + goodsId.value)
  if (history) {
    messages.value = history
  } else {
    // 默认第一条打招呼
    messages.value = [
      { side: 'left', text: '你好，这件商品还在的，感兴趣可以聊聊哦～' }
    ]
  }
  scrollToBottom()
})

// 滚动到底部
function scrollToBottom() {
  nextTick(() => {
    if (messages.value.length > 0) {
      scrollToId.value = 'msg-' + (messages.value.length - 1)
    }
  })
}

// 发送消息
function sendMsg() {
  const text = inputText.value.trim()
  if (!text) return

  // 1. 先把自己发的消息推入列表
  messages.value.push({ side: 'right', text })
  inputText.value = ''
  scrollToBottom()

  // 2. 模拟卖家自动回复（延迟 1 秒）
  setTimeout(() => {
    let replyText = '好的，收到！'
    if (text.includes('便宜') || text.includes('少点') || text.includes('包邮')) {
      replyText = '这已经是骨折价啦，同学自提的话可以给你抹个零～'
    } else if (text.includes('在吗') || text.includes('你好')) {
      replyText = '在的，随时可以面交！'
    } else if (text.includes('哪里') || text.includes('面交')) {
      replyText = '东校区图书馆门口可以面交，你什么时候方便？'
    }

    messages.value.push({ side: 'left', text: replyText })
    scrollToBottom()
    saveHistory()
  }, 1000)
}

// 保存聊天记录
function saveHistory() {
  uni.setStorageSync('chat_history_' + goodsId.value, messages.value)
}
</script>

<style scoped>
.page { display: flex; flex-direction: column; height: 100vh; background: #f5f5f5; }
.chat-messages { flex: 1; padding: 30rpx; overflow-y: auto; padding-bottom: 120rpx; }

.time-tip { text-align: center; font-size: 22rpx; color: #999; margin-bottom: 40rpx; }

.msg-row { display: flex; margin-bottom: 40rpx; align-items: flex-start; }
.msg-row.right { flex-direction: row-reverse; }

.avatar { width: 80rpx; height: 80rpx; border-radius: 50%; background: #fff; display: flex; align-items: center; justify-content: center; font-size: 40rpx; flex-shrink: 0; box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.05); }
.msg-row.left .avatar { margin-right: 20rpx; }
.msg-row.right .avatar { margin-left: 20rpx; }

.msg-content { max-width: 70%; }
.msg-bubble { padding: 20rpx 24rpx; border-radius: 16rpx; font-size: 28rpx; line-height: 1.5; word-break: break-all; }
.msg-row.left .msg-bubble { background: #fff; color: #333; border-top-left-radius: 4rpx; }
.msg-row.right .msg-bubble { background: #2b7a4b; color: #fff; border-top-right-radius: 4rpx; }

.chat-input-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; display: flex; align-items: center; padding: 20rpx 30rpx; border-top: 1rpx solid #eee; z-index: 99; }
.input { flex: 1; height: 76rpx; background: #f5f5f5; border-radius: 38rpx; padding: 0 30rpx; font-size: 28rpx; margin-right: 20rpx; }
.send-btn { width: 130rpx; height: 76rpx; line-height: 76rpx; background: #2b7a4b; color: #fff; border-radius: 38rpx; font-size: 28rpx; border: none; padding: 0; }
.send-btn[disabled] { background: #ccc; }
</style>
