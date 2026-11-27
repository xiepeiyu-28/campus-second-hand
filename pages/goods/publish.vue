<template>
  <view class="page">
    <view class="form-group">
      <text class="label">商品图片（最多9张）</text>
      <view class="image-upload">
        <view class="img-slot filled" v-for="(img, i) in imgList" :key="i">
          🖼️
          <text class="remove" @click="removeImg(i)">×</text>
        </view>
        <view class="img-slot" v-if="imgList.length < 9" @click="addImg">+</view>
      </view>
    </view>

    <view class="form-group">
      <text class="label">标题 *</text>
      <input v-model="title" placeholder="例如：高等数学教材 第七版" class="input" />
    </view>

    <view class="form-group">
      <text class="label">价格 *</text>
      <input v-model="price" type="digit" placeholder="0.00" class="input" />
    </view>

    <view class="form-group">
      <text class="label">分类</text>
      <picker :range="categories" @change="onCateChange">
        <view class="picker-box">{{ currentCate }}</view>
      </picker>
    </view>

    <button class="submit-btn" @click="submit">发布</button>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const imgList = ref([])
const title = ref('')
const price = ref('')
const categories = ['图书教材', '数码电子', '生活用品', '服饰鞋包', '运动器材', '美妆个护', '乐器', '其他']
const currentCate = ref('图书教材')

function addImg() {
  if (imgList.value.length >= 9) {
    uni.showToast({ title: '最多上传9张图片', icon: 'none' })
    return
  }
  imgList.value.push(Date.now())
}

function removeImg(i) {
  imgList.value.splice(i, 1)
}

function onCateChange(e) {
  currentCate.value = categories[e.detail.value]
}

function cateIcon(c) {
  const map = { '图书教材': '📚', '数码电子': '💻', '生活用品': '🧴', '服饰鞋包': '👟', '运动器材': '🏀', '美妆个护': '💄', '乐器': '🎸', '其他': '📦' }
  return map[c] || '📦'
}

function submit() {
  if (!title.value.trim()) {
    uni.showToast({ title: '请填写商品标题', icon: 'none' })
    return
  }
  if (!price.value || Number(price.value) <= 0) {
    uni.showToast({ title: '请填写有效价格', icon: 'none' })
    return
  }

  const newGoods = {
    id: Date.now(),
    title: title.value,
    price: Number(price.value),
    cate: currentCate.value,
    condition: '全新',
    campus: '东校区',
    hot: 0,
    time: Date.now(),
    icon: cateIcon(currentCate.value)
  }

  // 1. 存入“我的在售”列表
  const mySale = uni.getStorageSync('my_sale_goods') || []
  uni.setStorageSync('my_sale_goods', [newGoods, ...mySale])

  // 2. 存入“首页全部商品”列表
  const allGoods = uni.getStorageSync('all_mock_goods') || []
  uni.setStorageSync('all_mock_goods', [newGoods, ...allGoods])

  uni.showToast({ title: '发布成功！', icon: 'success' })
  setTimeout(() => {
    uni.navigateBack()
  }, 1000)
}
</script>

<style scoped>
.page { min-height: 100vh; background: #f5f5f5; padding-bottom: 40rpx; }
.form-group { background: #fff; padding: 30rpx; margin-bottom: 20rpx; }
.label { font-size: 30rpx; font-weight: 600; display: block; margin-bottom: 20rpx; }
.input { width: 100%; height: 80rpx; background: #f8f8f8; border-radius: 10rpx; padding: 0 20rpx; font-size: 30rpx; box-sizing: border-box; }
.image-upload { display: flex; flex-wrap: wrap; gap: 16rpx; }
.img-slot { width: 140rpx; height: 140rpx; background: #f8f8f8; border: 1rpx dashed #ccc; border-radius: 10rpx; display: flex; align-items: center; justify-content: center; font-size: 40rpx; position: relative; }
.img-slot.filled { background: #e8f5e9; border: none; }
.remove { position: absolute; top: -10rpx; right: -10rpx; width: 36rpx; height: 36rpx; background: #e53935; color: #fff; border-radius: 50%; font-size: 24rpx; display: flex; align-items: center; justify-content: center; }
.picker-box { width: 100%; height: 80rpx; line-height: 80rpx; background: #f8f8f8; border-radius: 10rpx; padding: 0 20rpx; font-size: 30rpx; box-sizing: border-box; }
.submit-btn { margin: 40rpx 30rpx; background: #2b7a4b; color: #fff; border-radius: 44rpx; font-size: 32rpx; height: 88rpx; line-height: 88rpx; }
</style>
