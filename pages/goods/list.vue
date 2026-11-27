<template>
  <view class="page">
    <view class="publish-bar">
      <text class="publish-btn" @click="goPublish">+ 发布闲置</text>
    </view>

    <scroll-view scroll-x class="cate-scroll">
      <view class="cate-row">
        <text
          v-for="c in categories"
          :key="c"
          class="cate-item"
          :class="{ active: currentCate === c }"
          @click="switchCate(c)"
        >{{ c }}</text>
      </view>
    </scroll-view>

    <view class="sort-row">
      <text class="sort-item" :class="{ active: sortBy === 'new' }" @click="switchSort('new')">最新</text>
      <text class="sort-item" :class="{ active: sortBy === 'hot' }" @click="switchSort('hot')">最热</text>
    </view>

    <view class="goods-grid">
      <view v-for="item in displayList" :key="item.id" class="goods-card" @click="goDetail(item.id)">
        <view class="img-box">
          <text class="img-icon">{{ cateIcon(item.cate) }}</text>
        </view>
        <view class="info">
          <text class="title">{{ item.title }}</text>
          <text class="price">¥{{ item.price }}</text>
          <text class="meta">{{ item.condition }} · {{ item.campus }}</text>
        </view>
      </view>
    </view>

    <view v-if="displayList.length === 0" class="empty">
      <text>暂无商品</text>
    </view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue'
import { onPullDownRefresh, onReachBottom, onShow } from '@dcloudio/uni-app'

const categories = ['全部', '图书教材', '数码电子', '生活用品', '服饰鞋包', '运动器材', '美妆个护', '乐器', '其他']
const currentCate = ref('全部')
const sortBy = ref('new')
const page = ref(1)
const pageSize = 20

const allGoods = ref([])

function loadMockData(p) {
  const list = []
  const cates = ['图书教材', '数码电子', '生活用品', '服饰鞋包']
  for (let i = 0; i < pageSize; i++) {
    const idx = (p - 1) * pageSize + i
    list.push({
      id: idx + 1,
      title: `测试商品 ${idx + 1} 校园闲置好物`,
      price: Math.floor(Math.random() * 200) + 10,
      cate: cates[idx % 4],
      condition: ['全新', '几乎全新', '轻微使用痕迹'][idx % 3],
      campus: '东校区',
      hot: Math.floor(Math.random() * 100),
      time: Date.now() - idx * 3600000
    })
  }
  return list
}

function loadData(reset = false) {
  if (reset) {
    page.value = 1;
    allGoods.value = []
  }

  let newData = []
  let myPublish = []

  if (page.value === 1) {
    newData = loadMockData(page.value)
    myPublish = uni.getStorageSync('all_mock_goods') || [] // 合并已发布商品
  }

  allGoods.value = [...myPublish, ...allGoods.value, ...newData]
}

// 每次回到首页时重新加载数据
onShow(() => {
  loadData(true)
})

function switchCate(c) { currentCate.value = c }
function switchSort(s) { sortBy.value = s }

const displayList = computed(() => {
  let list = [...allGoods.value]
  if (currentCate.value !== '全部') {
    list = list.filter(g => g.cate === currentCate.value)
  }
  list.sort((a, b) => sortBy.value === 'new' ? b.time - a.time : b.hot - a.hot)
  return list
})

function cateIcon(c) {
  const map = { '图书教材': '📚', '数码电子': '💻', '生活用品': '🧴', '服饰鞋包': '👟', '运动器材': '🏀', '美妆个护': '💄', '乐器': '🎸', '其他': '📦' }
  return map[c] || '📦'
}

function goDetail(id) {
  const current = allGoods.value.find(item => item.id === id)
  if (current) {
    uni.setStorageSync('current_goods', current)
    uni.navigateTo({ url: '/pages/goods/detail' })
  }
}

function goPublish() {
  uni.navigateTo({ url: '/pages/goods/publish' })
}

onPullDownRefresh(() => {
  loadData(true)
  setTimeout(() => uni.stopPullDownRefresh(), 500)
})

onReachBottom(() => {
  page.value++
  loadData(false)
})
</script>

<style scoped>
.page { min-height: 100vh; background: #f5f5f5; padding-bottom: 40rpx; }
.publish-bar { background: #fff; padding: 20rpx 30rpx; display: flex; justify-content: flex-end; border-bottom: 1rpx solid #eee; }
.publish-btn { background: #2b7a4b; color: #fff; padding: 10rpx 30rpx; border-radius: 30rpx; font-size: 26rpx; }

.cate-scroll { white-space: nowrap; background: #fff; padding: 20rpx 0; }
.cate-row { display: inline-flex; padding: 0 20rpx; gap: 16rpx; }
.cate-item { padding: 10rpx 28rpx; background: #f2f2f2; border-radius: 30rpx; font-size: 26rpx; color: #666; }
.cate-item.active { background: #2b7a4b; color: #fff; }

.sort-row { display: flex; gap: 40rpx; background: #fff; padding: 20rpx 30rpx; border-bottom: 1rpx solid #eee; }
.sort-item { font-size: 28rpx; color: #999; }
.sort-item.active { color: #2b7a4b; font-weight: 600; }

.goods-grid { display: flex; flex-wrap: wrap; padding: 20rpx; gap: 20rpx; }
.goods-card { width: calc(50% - 10rpx); background: #fff; border-radius: 16rpx; overflow: hidden; }
.img-box { width: 100%; height: 320rpx; background: linear-gradient(135deg, #e8f5e9, #c8e6c9); display: flex; align-items: center; justify-content: center; }
.img-icon { font-size: 80rpx; }
.info { padding: 16rpx; }
.title { font-size: 26rpx; line-height: 1.4; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.price { font-size: 32rpx; color: #e53935; font-weight: 700; display: block; margin-top: 8rpx; }
.meta { font-size: 22rpx; color: #999; display: block; margin-top: 6rpx; }

.empty { text-align: center; padding: 100rpx 0; color: #bbb; font-size: 28rpx; }
</style>
