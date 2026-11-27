<template>
  <view class="page">
    <view class="header">
      <text class="title">校园二手交易</text>
      <text class="subtitle">登录后即可发布闲置</text>
    </view>

    <view class="form">
      <view class="input-group">
        <text class="label">手机号</text>
        <input v-model="phone" type="number" maxlength="11" placeholder="请输入手机号" class="input" />
      </view>

      <view class="input-group">
        <text class="label">验证码</text>
        <view class="code-row">
          <input v-model="code" type="number" maxlength="6" placeholder="请输入验证码" class="input code-input" />
          <button class="code-btn" :disabled="counting" @click="sendCode">
            {{ counting ? `${countdown}s` : '获取验证码' }}
          </button>
        </view>
      </view>

      <view class="input-group">
        <text class="label">学号（用于实名认证）</text>
        <input v-model="studentId" placeholder="认证通过前无法发布商品" class="input" />
      </view>

      <button class="submit-btn" :disabled="loading" @click="handleLogin">
        {{ loading ? '登录中...' : '登录 / 注册' }}
      </button>

      <text class="tip">未注册的手机号将自动创建账号</text>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

const phone = ref('')
const code = ref('')
const studentId = ref('')
const loading = ref(false)
const counting = ref(false)
const countdown = ref(60)

function sendCode() {
  if (!phone.value || phone.value.length !== 11) {
    uni.showToast({ title: '请输入正确的手机号', icon: 'none' })
    return
  }
  counting.value = true
  countdown.value = 60
  const timer = setInterval(() => {
    countdown.value--
    if (countdown.value <= 0) {
      clearInterval(timer)
      counting.value = false
    }
  }, 1000)
  uni.showToast({ title: '验证码已发送（演示）', icon: 'none' })
}

async function handleLogin() {
  if (!phone.value || phone.value.length !== 11) {
    uni.showToast({ title: '请输入正确的手机号', icon: 'none' })
    return
  }
  if (!code.value || code.value.length < 4) {
    uni.showToast({ title: '请输入验证码', icon: 'none' })
    return
  }

  loading.value = true

  setTimeout(() => {
    const mockToken = 'mock_token_' + Date.now()
    const mockUser = {
      nickname: '用户' + phone.value.slice(-4),
      avatar: '',
      credit: 80,
      studentVerified: !!studentId.value.trim()
    }
    userStore.setLogin(mockToken, mockUser)

    if (userStore.userInfo?.studentVerified) {
      uni.showToast({ title: '认证成功', icon: 'success' })
    } else {
      uni.showToast({ title: '登录成功，请尽快完成学号认证', icon: 'none' })
    }

    setTimeout(() => {
      uni.switchTab({ url: '/pages/goods/list' })
    }, 800)

    loading.value = false
  }, 1000)
}
</script>

<style scoped>
.page { min-height: 100vh; background: #f5f5f5; padding: 40rpx; box-sizing: border-box; }
.header { margin-top: 80rpx; margin-bottom: 60rpx; }
.title { font-size: 48rpx; font-weight: 700; color: #2b7a4b; display: block; }
.subtitle { font-size: 28rpx; color: #999; margin-top: 12rpx; display: block; }
.form { background: #fff; border-radius: 20rpx; padding: 40rpx; }
.input-group { margin-bottom: 32rpx; }
.label { font-size: 28rpx; color: #333; font-weight: 600; display: block; margin-bottom: 12rpx; }
.input { width: 100%; height: 88rpx; background: #f8f8f8; border-radius: 12rpx; padding: 0 24rpx; font-size: 30rpx; box-sizing: border-box; }
.code-row { display: flex; gap: 20rpx; }
.code-input { flex: 1; }
.code-btn { width: 200rpx; height: 88rpx; line-height: 88rpx; font-size: 26rpx; background: #e8f5e9; color: #2b7a4b; border-radius: 12rpx; border: none; padding: 0; }
.code-btn[disabled] { opacity: 0.6; }
.submit-btn { width: 100%; height: 92rpx; line-height: 92rpx; background: #2b7a4b; color: #fff; border-radius: 46rpx; font-size: 32rpx; font-weight: 600; border: none; margin-top: 20rpx; }
.submit-btn[disabled] { opacity: 0.7; }
.tip { text-align: center; font-size: 24rpx; color: #bbb; display: block; margin-top: 24rpx; }
</style>
