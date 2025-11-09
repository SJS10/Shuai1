<template>
	<view class="">
	<view v-for="(item,index) in item" class="con1">
		<view class="con1-touxiao">
			<image :src="item.touxiang" mode=""></image>
		</view>
		<view class="con1-text">
			<view class="name">{{item.name}}</view>
			<view class="">{{item.xiaoxi}}</view>
			
		</view>
		<view class="con1-time">{{item.time}}</view>
		<!-- <image src="" mode=""></image> -->
	</view>
	</view>
</template>

<script>
	export default {
			data() {
				return {
					item:[{
						touxiang:"/static/微信图片_202501171518511.jpg",
						name:"神秘人",
						xiaoxi:"新年快乐",
						time:"今天"
					},
					{
						touxiang:"/static/微信图片_20250117151849.jpg",
						name:"灰太狼",
						xiaoxi:"新年快乐",
						time:"1天前"
					},
					{
						touxiang:"/static/微信图片_20250117151853.jpg",
						name:"懒羊羊",
						xiaoxi:"新年快乐",
						time:"1天前"
					},
					{
						touxiang:"/static/微信图片_20250117151851.jpg",
						name:"TOM",
						xiaoxi:"新年快乐",
						time:"2天前"
					},
					{
						touxiang:"/static/微信图片_20250117151854.jpg",
						name:"喜羊羊",
						xiaoxi:"新年快乐",
						time:"3天前"
					},
					{
						touxiang:"/static/微信图片_20250117151855.jpg",
						name:"哈哈",
						xiaoxi:"新年快乐",
						time:"4天前"
					},
					{
						touxiang:"/static/微信图片_20250117151853.jpg",
						name:"懒羊羊2",
						xiaoxi:"新年快乐",
						time:"5天前"
					}
					]
				}
			},
			onLoad() {
	
			},
			methods: {
	
			}
		}
	
</script>

<style>
	.con1{
		display: flex;
		padding: 2vw;
		border-bottom: 2px solid #d4d4d4;
			}
	.con1 .con1-touxiao image{
		width: 10vw;
		height: 10vw;
		border-radius: 10vw;
	}
	.con1 .con1-text{
		width: 70vw;
		padding-left: 2vw;
	}
	.name{
		font-weight: 600;
	}
</style>