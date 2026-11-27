<template>
  <view class="page">
    <!-- 空状态 -->
    <view v-if="cartList.length === 0" class="empty">
      <text class="empty-icon">🛒</text>
      <text class="empty-text">购物车还是空的，快去逛逛吧</text>
      <button class="go-shop-btn" @click="goHome">去首页</button>
    </view>

    <!-- 购物车列表 -->
    <view v-else class="cart-list">
      <view v-for="(item, index) in cartList" :key="index" class="cart-item">
        <view class="checkbox" @click="toggleCheck(index)">
          <text v-if="item.checked" class="checked-icon">✔️</text>
          <text v-else class="uncheck-icon">⭕</text>
        </view>
        <view class="img-box">
          <text class="img-icon">{{ item.icon || '📦' }}</text>
        </view>
        <view class="info">
          <text class="title">{{ item.title }}</text>
          <text class="price">¥{{ item.price }}</text>
          <view class="action-row">
            <text class="remove-btn" @click="removeItem(index)">删除</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 悬浮底部结算栏 -->
    <view class="bottom-bar" v-if="cartList.length > 0">
      <view class="check-all" @click="toggleAll">
        <text v-if="isAllChecked" class="checked-icon">✔️</text>
        <text v-else class="uncheck-icon">⭕</text>
        <text class="all-text">全选</text>
      </view>
      <view class="total-info">
        <text>合计：</text>
        <text class="total-price">¥{{ totalPrice }}</text>
      </view>
      <button class="checkout-btn" :disabled="checkedCount === 0" @click="checkout">
        结算({{ checkedCount }})
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue'
import { onShow } from '@dcloudio/uni-app'

const cartList = ref([])

onShow(() => {
  const data = uni.getStorageSync('cart') || []
  cartList.value = data.map(item => ({ ...item, checked: item.checked !== undefined ? item.checked : true }))
  saveToStorage()
})

function saveToStorage() {
  uni.setStorageSync('cart', cartList.value)
}

function toggleCheck(index) {
  cartList.value[index].checked = !cartList.value[index].checked
  saveToStorage()
}

const checkedCount = computed(() => cartList.value.filter(i => i.checked).length)
const isAllChecked = computed(() => cartList.value.length > 0 && checkedCount.value === cartList.value.length)
const totalPrice = computed(() => {
  return cartList.value.filter(i => i.checked).reduce((sum, i) => sum + Number(i.price), 0).toFixed(2)
})

function toggleAll() {
  const target = !isAllChecked.value
  cartList.value.forEach(i => i.checked = target)
  saveToStorage()
}

function removeItem(index) {
  uni.showModal({
    title: '提示',
    content: '确定要移出购物车吗？',
    success: (res) => {
      if (res.confirm) {
        cartList.value.splice(index, 1)
        saveToStorage()
      }
    }
  })
}

// 点击结算：直接跳转到确认订单页
function checkout() {
  if (checkedCount.value === 0) return
  // 把购物车里选中的商品提取出来存入缓存，供确认页读取
  const buyItems = cartList.value.filter(i => i.checked)
  uni.setStorageSync('cart_checkout_items', buyItems)

  uni.navigateTo({ url: '/pages/order/confirm' })
}

function goHome() {
  uni.switchTab({ url: '/pages/goods/list' })
}
</script>

<style scoped>
/* 关键：底部留出 200rpx 的空间，保证列表不被挡住 */
.page { min-height: 100vh; background: #f5f5f5; padding-bottom: 200rpx; }

.empty { display: flex; flex-direction: column; align-items: center; padding-top: 200rpx; }
.empty-icon { font-size: 120rpx; margin-bottom: 20rpx; }
.empty-text { font-size: 28rpx; color: #999; margin-bottom: 40rpx; }
.go-shop-btn { width: 240rpx; height: 80rpx; line-height: 80rpx; background: #2b7a4b; color: #fff; border-radius: 40rpx; font-size: 28rpx; border: none; }

.cart-list { padding: 20rpx; }
.cart-item { background: #fff; border-radius: 16rpx; padding: 20rpx; display: flex; align-items: center; gap: 20rpx; margin-bottom: 20rpx; }
.checkbox { font-size: 36rpx; width: 60rpx; text-align: center; display: flex; align-items: center; justify-content: center; }
.checked-icon { color: #2b7a4b; font-size: 32rpx; }
.uncheck-icon { color: #ccc; font-size: 32rpx; }
.img-box { width: 120rpx; height: 120rpx; background: #e8f5e9; border-radius: 12rpx; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
.img-icon { font-size: 50rpx; }
.info { flex: 1; display: flex; flex-direction: column; justify-content: space-between; height: 120rpx; }
.title { font-size: 28rpx; font-weight: 500; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.price { font-size: 32rpx; color: #e53935; font-weight: 700; }
.action-row { display: flex; justify-content: flex-end; }
.remove-btn { font-size: 24rpx; color: #999; text-decoration: underline; }

/* 悬浮固定底栏 */
.bottom-bar {
  position: fixed;
  bottom: 50px; /* 抬高 50px，避开浏览器的底部原生 TabBar */
  left: 0;
  right: 0;
  height: 110rpx;
  background: #fff;
  display: flex;
  align-items: center;
  padding: 0 30rpx;
  border-top: 1rpx solid #eee;
  z-index: 99;
  box-shadow: 0 -2rpx 10rpx rgba(0,0,0,0.05);
}
.check-all { font-size: 30rpx; width: 140rpx; display: flex; align-items: center; gap: 10rpx; }
.all-text { font-size: 26rpx; color: #333; }
.total-info { flex: 1; text-align: right; font-size: 28rpx; margin-right: 20rpx; }
.total-price { font-size: 36rpx; color: #e53935; font-weight: 700; }
.checkout-btn { width: 200rpx; height: 76rpx; line-height: 76rpx; background: #2b7a4b; color: #fff; border-radius: 38rpx; font-size: 28rpx; border: none; }
.checkout-btn[disabled] { background: #ccc; color: #fff; }
</style>
