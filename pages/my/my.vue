<template>
  <view class="page">
    <view v-if="!userStore.isLoggedIn" class="not-login">
      <text class="icon">👤</text>
      <text class="tip-text">登录后查看个人信息</text>
      <button class="login-btn" @click="goLogin">去登录</button>
    </view>

    <template v-else>
      <!-- 个人信息卡片 -->
      <view class="profile-card">
        <view class="avatar">
          <image v-if="userStore.userInfo?.avatar" :src="userStore.userInfo.avatar" class="avatar-img" />
          <text v-else class="avatar-placeholder">👤</text>
        </view>
        <view class="info">
          <text class="nickname">{{ userStore.userInfo?.nickname }}</text>
          <view class="credit-row">
            <text class="credit-label">信用分</text>
            <text class="credit-value">{{ userStore.userInfo?.credit }}</text>
          </view>
          <text v-if="userStore.userInfo?.studentVerified" class="verified">✓ 已实名认证</text>
          <text v-else class="unverified">未认证，发布功能不可用</text>
        </view>
      </view>

      <!-- 我的商品区域 -->
      <view class="section">
        <text class="section-title">我的商品</text>
        <view class="tab-row">
          <text class="tab" :class="{ active: currentTab === 'onSale' }" @click="currentTab = 'onSale'">在售</text>
          <text class="tab" :class="{ active: currentTab === 'bought' }" @click="currentTab = 'bought'">已买到</text>
          <text class="tab" :class="{ active: currentTab === 'fav' }" @click="currentTab = 'fav'">我收藏的</text>
        </view>

        <!-- 在售列表 -->
        <view v-if="currentTab === 'onSale'">
          <view v-if="saleList.length === 0" class="empty-goods">
            <text class="empty-icon">📦</text>
            <text class="empty-text">暂无在售商品</text>
          </view>
          <view v-else class="order-list">
            <view v-for="(item, index) in saleList" :key="index" class="order-item clickable" @click="goDetail(item)">
              <view class="order-img">{{ item.icon || '📦' }}</view>
              <view class="order-info">
                <text class="order-title">{{ item.title }}</text>
                <text class="order-meta">{{ item.cate }} · {{ item.condition }}</text>
              </view>
              <view class="order-price">¥{{ item.price }}</view>
            </view>
          </view>
        </view>

        <!-- 已买到列表 -->
        <view v-if="currentTab === 'bought'">
          <view v-if="boughtList.length === 0" class="empty-goods">
            <text class="empty-icon">🛒</text>
            <text class="empty-text">还没有买过东西哦</text>
          </view>
          <view v-else class="order-list">
            <view v-for="(item, index) in boughtList" :key="index" class="order-item">
              <view class="order-img">{{ item.icon || '📦' }}</view>
              <view class="order-info">
                <text class="order-title">{{ item.title }}</text>
                <text class="order-meta">购买时间: {{ item.buyTime }}</text>
              </view>
              <view class="order-price">¥{{ item.price }}</view>
            </view>
          </view>
        </view>

        <!-- 收藏列表 -->
        <view v-if="currentTab === 'fav'">
          <view v-if="favList.length === 0" class="empty-goods">
            <text class="empty-icon">❤️</text>
            <text class="empty-text">还没有收藏商品哦</text>
          </view>
          <view v-else class="order-list">
            <view v-for="(item, index) in favList" :key="index" class="order-item clickable" @click="goDetail(item)">
              <view class="order-img">{{ item.icon || '📦' }}</view>
              <view class="order-info">
                <text class="order-title">{{ item.title }}</text>
                <text class="order-meta">{{ item.cate }} · {{ item.condition }}</text>
              </view>
              <view class="order-price">¥{{ item.price }}</view>
            </view>
          </view>
        </view>

      </view>

      <button class="logout-btn" @click="handleLogout">退出登录</button>
    </template>
  </view>
</template>

<script setup>
import { ref } from 'vue'
import { onShow } from '@dcloudio/uni-app'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

const currentTab = ref('onSale')
const boughtList = ref([])
const favList = ref([])
const saleList = ref([])

// 每次进入页面时，读取缓存
onShow(() => {
  boughtList.value = uni.getStorageSync('my_orders') || []
  favList.value = uni.getStorageSync('my_favorites') || []
  saleList.value = uni.getStorageSync('my_sale_goods') || []
})

function goDetail(item) {
  uni.setStorageSync('current_goods', item)
  uni.navigateTo({ url: '/pages/goods/detail' })
}

function goLogin() {
  uni.navigateTo({ url: '/pages/login/login' })
}

function handleLogout() {
  uni.showModal({
    title: '确认退出',
    content: '退出后需要重新登录',
    success: (res) => {
      if (res.confirm) {
        userStore.logout()
        uni.showToast({ title: '已退出', icon: 'success' })
        setTimeout(() => {
          uni.reLaunch({ url: '/pages/login/login' })
        }, 500)
      }
    }
  })
}
</script>

<style scoped>
.page { min-height: 100vh; background: #f5f5f5; padding: 30rpx; box-sizing: border-box; }
.not-login { display: flex; flex-direction: column; align-items: center; padding-top: 200rpx; }
.not-login .icon { font-size: 120rpx; margin-bottom: 30rpx; }
.tip-text { font-size: 30rpx; color: #999; margin-bottom: 40rpx; }
.login-btn { width: 300rpx; height: 88rpx; line-height: 88rpx; background: #2b7a4b; color: #fff; border-radius: 44rpx; font-size: 30rpx; border: none; }

.profile-card { background: #fff; border-radius: 20rpx; padding: 40rpx 30rpx; display: flex; align-items: center; gap: 30rpx; }
.avatar { width: 120rpx; height: 120rpx; border-radius: 50%; background: #e8f5e9; display: flex; align-items: center; justify-content: center; overflow: hidden; }
.avatar-img { width: 100%; height: 100%; }
.avatar-placeholder { font-size: 60rpx; }
.info { flex: 1; }
.nickname { font-size: 36rpx; font-weight: 700; display: block; margin-bottom: 12rpx; }
.credit-row { display: flex; align-items: center; gap: 12rpx; margin-bottom: 8rpx; }
.credit-label { font-size: 26rpx; color: #999; }
.credit-value { font-size: 32rpx; color: #2b7a4b; font-weight: 700; }
.verified { font-size: 24rpx; color: #2b7a4b; }
.unverified { font-size: 24rpx; color: #e53935; }

.section { background: #fff; border-radius: 20rpx; margin-top: 30rpx; padding: 30rpx; }
.section-title { font-size: 32rpx; font-weight: 700; display: block; margin-bottom: 20rpx; }
.tab-row { display: flex; gap: 30rpx; border-bottom: 1rpx solid #f0f0f0; padding-bottom: 16rpx; margin-bottom: 30rpx; }
.tab { font-size: 30rpx; color: #999; cursor: pointer; }
.tab.active { color: #2b7a4b; font-weight: 600; position: relative; }
.tab.active::after { content: ''; position: absolute; bottom: -18rpx; left: 50%; transform: translateX(-50%); width: 40rpx; height: 6rpx; background: #2b7a4b; border-radius: 4rpx; }

.empty-goods { display: flex; flex-direction: column; align-items: center; padding: 60rpx 0; }
.empty-icon { font-size: 60rpx; margin-bottom: 12rpx; }
.empty-text { font-size: 26rpx; color: #bbb; }

.order-list { display: flex; flex-direction: column; gap: 20rpx; }
.order-item { display: flex; align-items: center; background: #f9f9f9; padding: 20rpx; border-radius: 12rpx; gap: 20rpx; }
.order-item.clickable:active { background: #f0f0f0; }
.order-img { width: 80rpx; height: 80rpx; background: #e8f5e9; display: flex; align-items: center; justify-content: center; font-size: 40rpx; border-radius: 8rpx; }
.order-info { flex: 1; display: flex; flex-direction: column; }
.order-title { font-size: 28rpx; color: #333; margin-bottom: 6rpx; }
.order-meta { font-size: 22rpx; color: #999; }
.order-price { font-size: 30rpx; color: #e53935; font-weight: bold; }

.logout-btn { width: 100%; height: 88rpx; line-height: 88rpx; background: #fff; color: #e53935; border-radius: 44rpx; font-size: 30rpx; border: 1rpx solid #e53935; margin-top: 40rpx; }
</style>
