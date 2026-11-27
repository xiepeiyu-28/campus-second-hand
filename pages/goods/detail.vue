<template>
  <view class="page" v-if="goods">
    <view class="swiper-box">
      <text class="icon">{{ cateIcon(goods.cate) }}</text>
      <!-- 右上角爱心收藏按钮 -->
      <view class="collect-btn" @click="toggleFavorite">
        <text :class="isFavorite ? 'collected' : 'un-collected'">
          {{ isFavorite ? '❤️' : '🤍' }}
        </text>
      </view>
    </view>

    <view class="info-card">
      <text class="price">¥{{ goods.price }}</text>
      <text class="title">{{ goods.title }}</text>
      <text class="meta">{{ goods.condition }} · {{ goods.campus }} · {{ goods.hot }}人看过</text>
    </view>

    <view class="seller-card">
      <view class="avatar">👤</view>
      <view class="seller-info">
        <text class="name">卖家同学</text>
        <text class="credit">信用分 95 · 已实名</text>
      </view>
    </view>

    <view class="action-bar">
      <button class="btn-cart" @click="addToCart">加入购物车</button>
      <button class="btn-chat" @click="goChat">💬 聊一聊</button>
      <button class="btn-buy" @click="buy">立即购买</button>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const goods = ref(null)
const isFavorite = ref(false)

// 接收页面时，从本地缓存中读取传过来的数据
onLoad(() => {
  const cached = uni.getStorageSync('current_goods')
  if (cached) {
    goods.value = cached
    // 检查是否已收藏
    const favorites = uni.getStorageSync('my_favorites') || []
    isFavorite.value = favorites.some(i => i.id === goods.value.id)
  } else {
    goods.value = {
      id: 1,
      title: '默认测试商品 校园闲置好物',
      price: 99,
      cate: '生活用品',
      condition: '全新',
      campus: '东校区',
      hot: 10
    }
  }
})

function cateIcon(c) {
  const map = { '图书教材': '📚', '数码电子': '💻', '生活用品': '🧴', '服饰鞋包': '👟' }
  return map[c] || '📦'
}

// 切换收藏状态
function toggleFavorite() {
  let favorites = uni.getStorageSync('my_favorites') || []

  if (isFavorite.value) {
    // 取消收藏
    favorites = favorites.filter(i => i.id !== goods.value.id)
    isFavorite.value = false
    uni.showToast({ title: '已取消收藏', icon: 'none' })
  } else {
    // 添加收藏
    favorites.push({
      ...goods.value,
      icon: cateIcon(goods.value.cate)
    })
    isFavorite.value = true
    uni.showToast({ title: '收藏成功', icon: 'success' })
  }

  uni.setStorageSync('my_favorites', favorites)
}

function addToCart() {
  const cart = uni.getStorageSync('cart') || []
  const exist = cart.find(i => i.id === goods.value.id)

  if (exist) {
    uni.showToast({ title: '已在购物车中', icon: 'none' })
    return
  }

  cart.push({
    ...goods.value,
    icon: cateIcon(goods.value.cate),
    checked: true
  })

  uni.setStorageSync('cart', cart)
  uni.showToast({ title: '已加入购物车', icon: 'success' })
}

function goChat() {
  uni.navigateTo({ url: `/pages/chat/chat?id=${goods.value.id}` })
}

function buy() {
  uni.setStorageSync('direct_buy_goods', {
    ...goods.value,
    icon: cateIcon(goods.value.cate),
    checked: true
  })
  uni.navigateTo({ url: '/pages/order/confirm?type=direct' })
}
</script>

<style scoped>
.page { min-height: 100vh; background: #f5f5f5; padding-bottom: 120rpx; }
.swiper-box { position: relative; width: 100%; height: 600rpx; background: linear-gradient(135deg, #e8f5e9, #c8e6c9); display: flex; align-items: center; justify-content: center; }
.icon { font-size: 160rpx; }

/* 收藏按钮样式 */
.collect-btn { position: absolute; top: 30rpx; right: 30rpx; width: 80rpx; height: 80rpx; background: rgba(255,255,255,0.8); border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 40rpx; box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.1); }
.collected { transform: scale(1.1); transition: all 0.2s; }
.un-collected { opacity: 0.7; }

.info-card { background: #fff; padding: 30rpx; }
.price { font-size: 48rpx; color: #e53935; font-weight: 700; display: block; }
.title { font-size: 34rpx; font-weight: 600; margin: 16rpx 0; display: block; }
.meta { font-size: 26rpx; color: #999; display: block; }
.seller-card { background: #fff; padding: 30rpx; margin-top: 20rpx; display: flex; align-items: center; gap: 20rpx; }
.avatar { width: 90rpx; height: 90rpx; background: #e8f5e9; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 40rpx; }
.seller-info { display: flex; flex-direction: column; }
.name { font-size: 30rpx; font-weight: 600; }
.credit { font-size: 24rpx; color: #2b7a4b; margin-top: 6rpx; }
.action-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; padding: 20rpx 30rpx; display: flex; gap: 20rpx; border-top: 1rpx solid #eee; }
.btn-cart { flex: 0 0 auto; padding: 0 20rpx; background: #fff; color: #e53935; border: 1rpx solid #e53935; border-radius: 40rpx; font-size: 26rpx; height: 76rpx; line-height: 76rpx; }
.btn-chat { flex: 1; background: #fff; color: #2b7a4b; border: 1rpx solid #2b7a4b; border-radius: 40rpx; font-size: 30rpx; }
.btn-buy { flex: 1; background: #2b7a4b; color: #fff; border-radius: 40rpx; font-size: 30rpx; }
</style>
