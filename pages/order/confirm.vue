<template>
  <view class="page">
    <view v-if="orderItems.length > 0">
      <!-- 商品列表 -->
      <view class="goods-list">
        <view v-for="(item, index) in orderItems" :key="index" class="goods-item">
          <view class="img-box">{{ item.icon || '📦' }}</view>
          <view class="info">
            <text class="title">{{ item.title }}</text>
            <text class="price">¥{{ item.price }}</text>
          </view>
        </view>
      </view>

      <!-- 支付金额栏 -->
      <view class="total-bar">
        <text>需支付：</text>
        <text class="total-price">¥{{ totalPrice }}</text>
      </view>

      <!-- 底部按钮 -->
      <view class="bottom-btn-bar">
        <button class="pay-btn" @click="pay">确认支付</button>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const orderItems = ref([])

// 页面加载时，判断是从“购物车”来的还是“详情页”直接来的
onLoad((options) => {
  if (options.type === 'direct') {
    // 详情页直接购买
    const goods = uni.getStorageSync('direct_buy_goods')
    if (goods) {
      orderItems.value = [goods]
    }
  } else {
    // 购物车结算
    const cart = uni.getStorageSync('cart') || []
    orderItems.value = cart.filter(i => i.checked)
  }
})

const totalPrice = computed(() => {
  return orderItems.value.reduce((sum, i) => sum + Number(i.price), 0).toFixed(2)
})

function pay() {
  uni.showLoading({ title: '支付中...', mask: true })

  setTimeout(() => {
    uni.hideLoading()

    // 1. 将商品存入“我的”订单记录
    const myOrders = uni.getStorageSync('my_orders') || []
    const newOrders = orderItems.value.map(item => ({
      ...item,
      buyTime: new Date().toLocaleString(),
      status: '已购买'
    }))
    uni.setStorageSync('my_orders', [...myOrders, ...newOrders])

    // 2. 如果是购物车过来的，需要清空购物车里对应的商品
    const cart = uni.getStorageSync('cart') || []
    const remainingCart = cart.filter(i => !i.checked)
    uni.setStorageSync('cart', remainingCart)

    // 3. 清理直接购买缓存
    uni.removeStorageSync('direct_buy_goods')

    // 4. 提示并返回首页
    uni.showToast({ title: '支付成功', icon: 'success' })
    setTimeout(() => {
      uni.switchTab({ url: '/pages/goods/list' })
    }, 1500)

  }, 1500)
}
</script>

<style scoped>
.page { min-height: 100vh; background: #f5f5f5; padding-bottom: 150rpx; }
.goods-list { padding: 30rpx; background: #fff; }
.goods-item { display: flex; align-items: center; gap: 20rpx; margin-bottom: 20rpx; }
.img-box { width: 100rpx; height: 100rpx; background: #e8f5e9; border-radius: 10rpx; display: flex; align-items: center; justify-content: center; font-size: 40rpx; }
.info { flex: 1; display: flex; flex-direction: column; }
.title { font-size: 28rpx; margin-bottom: 10rpx; }
.price { font-size: 32rpx; color: #e53935; font-weight: 700; }

.total-bar { position: fixed; bottom: 50px; left: 0; right: 0; background: #fff; padding: 20rpx 30rpx; text-align: right; border-top: 1rpx solid #eee; font-size: 28rpx; }
.total-price { font-size: 36rpx; color: #e53935; font-weight: 700; }

.bottom-btn-bar { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; height: 110rpx; display: flex; align-items: center; padding: 0 30rpx; }
.pay-btn { width: 100%; height: 80rpx; line-height: 80rpx; background: #2b7a4b; color: #fff; border-radius: 40rpx; font-size: 32rpx; font-weight: 600; border: none; }
</style>
