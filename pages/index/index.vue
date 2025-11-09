<template>

	<view class="con2">
		<view class="con2-1">
			<!-- <view class="con2-1-1">地址：</view> -->
			<view class="con2-1-2">
				<uni-data-select
			      v-model="value"
			      :localdata="range"
			      @change="change"
			    ></uni-data-select>
			</view>
		</view>
		<view class="con2-2">
			<view class="con2-2-0">搜索：</view>
			<view class="con2-2-1"><input type="text" placeholder="输入名字搜索"/></view>
			<view class="con2-2-2">
				<image src="/static/搜索.png" class="con2-2tu"></image>
			</view>
		</view>
	</view>
	<view class="con3">
		<swiper :indicator-dots="true" 
				:autoplay="true" 
				:interval="3000" 
				:duration="1000">
				<!-- 轮播图 -->
					<swiper-item>
						<image :src="imgs[0]" mode=""></image>
					</swiper-item>
					<swiper-item>
						<image :src="imgs[1]" mode=""></image>
					</swiper-item>
					<swiper-item>
						<image :src="imgs[2]" mode=""></image>
					</swiper-item>
				</swiper>
	</view>
	<view class="con4">
		<view class="con4-1" @click="mote()">
			<image src="/static/形状 3.png" class="con4-tu"></image>
			<view class="con4-2">找模特</view>
		</view>
		<view class="con4-1" @click="gopai()">
			<image src="/static/排行榜_排名.png" class="con4-tu"></image>
			<view class="con4-2">排行榜</view>
		</view>
		<view class="con4-1">
			<image src="/static/个人中心.png" class="con4-tu"></image>
			<view class="con4-2">个人中心</view>
		</view>
	</view>
	<view class="con5">
		<view class="">
			<image src="/static/相机.png" class="con5-tu"></image>
		</view>
		<view class="con5-1">特别推荐</view>
	</view>
	<view class="con6">
		<view class="con6-1">
			<image :src="tu1.imgs" class="con6-1-tu"></image>
			<view class="con6-2">
				<view class="con6-1-1">
					<view class="">{{tu1.name}}{{tu1.teshe}}</view>
				</view>
				<view class="con6-1-2">
					<view class="con6-1-21">
						<image src="/static/地图.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">{{tu1.dizhi}}</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/收藏.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">收藏</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/分享.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">分享</view>
					</view>
				</view>
			</view>
		</view>
		<view class="con6-3" @click="gome()">
			<view class="">
				<image :src="tu2.imgs" class="con6-3tu"></image>
			</view>
			<view class="con6-2">
				<view class="con6-1-1">
					<view class="">{{tu2.name}}{{tu2.teshe}}</view>
				</view>
				<view class="con6-1-2">
					<view class="con6-1-21">
						<image src="/static/地图.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">{{tu2.dizhi}}</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/收藏.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">收藏</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/分享.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">分享</view>
					</view>
				</view>
			</view>
		</view>
	</view>
	<view class="con6">
		<view class="con6-1">
			<image :src="tu3.imgs" class="con6-1-tu"></image>
			<view class="con6-2">
				<view class="con6-1-1">
					<view class="">{{tu1.name}}{{tu1.teshe}}</view>
				</view>
				<view class="con6-1-2">
					<view class="con6-1-21">
						<image src="/static/地图.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">{{tu1.dizhi}}</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/收藏.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">收藏</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/分享.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">分享</view>
					</view>
				</view>
			</view>
		</view>
		<view class="con6-3">
			<view class="">
				<image :src="tu4.imgs" class="con6-3tu"></image>
			</view>
			<view class="con6-2">
				<view class="con6-1-1">
					<view class="">{{tu2.name}}{{tu2.teshe}}</view>
				</view>
				<view class="con6-1-2">
					<view class="con6-1-21">
						<image src="/static/地图.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">{{tu2.dizhi}}</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/收藏.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">收藏</view>
					</view>
					<view class="con6-1-21">
						<image src="/static/分享.png" class="con6-1-tu1"></image>
						<view class="con6-1-p">分享</view>
					</view>
				</view>
			</view>
		</view>
	</view>
	<view class="con8">
		<view class="con8-1">
			<image src="/static/kun.jpg" class="con8-tu"></image>
		</view>
		<view class="con8-2">
			<view class="con8-2-1">上古时期真正的神</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				tu1:{
					imgs:"/static/帅哥2.jpg",
					name:'神秘眼镜男',
					teshe:'【学士 摩托】',
					dizhi:'安徽',
				},
				tu2:{
					imgs:"/static/帅哥3.jpg",
					name:'帅',
					teshe:'【学生 帅】',
					dizhi:'山东',
				},
				tu3:{
					imgs:"/static/帅哥4.jpg",
					name:'帅',
					teshe:'【学生 帅】',
					dizhi:'山东',
				},
				tu4:{
					imgs:"/static/帅哥5.jpg",
					name:'帅',
					teshe:'【学生 帅】',
					dizhi:'山东',
				},
				imgs:["/static/lun1.jpg","/static/s2.jpg","/static/kun.jpg"],
				value: 1,
				    range: [
				        { value: 0, text: "安徽" },
				        { value: 1, text: "山东" },
				        { value: 2, text: "北京" },
						{ value: 3, text: "上海" },
						{ value: 4, text: "山西" },
						{ value: 5, text: "西藏" },
						{ value: 6, text: "广东" },
				    ],
				title: 'Hello'
			}
		},
		onLoad() {

		},
		methods: {
			change(e) {
			      console.log("e:", e);
			    },
			gopai(){
				wx.navigateTo({
					url:'/pages/index/paihang'
				});
			},
			gome(){
				wx.navigateTo({
					url:'/pages/index/me'
				});
			},
			mote(){
				wx.navigateTo({
					url:'/pages/index/mote'
				});
			}
		}
	}
</script>

<style>
	.con1{
		margin-left: 2vw;
		margin-top: 3vw;
	}
	.con2{
		margin-top: 4vw;
	}
	.con2-1-1{
		color: red;
	}
	.con2-1-2{
		font-size: 6vw;
	}
	.con2-2{
		display: flex;
	}
	.con2-2-0{
		font-size: 4vw;
		margin-top: 1vw;
	}
	.con2-2-1{
		margin-top: 1vw;
		border: 1px solid black;
		width: 60vw;
		height: 5vw;
	}
	.con2-2-2{
		margin-left: 2vw;
	}
	.con2-2tu{
		margin-top: 1vw;
		
		width: 5vw;
		height: 5vw;
	}
	.con4{
		display: flex;
		justify-content: space-around;
		margin-top: 5vw;
	}
	.con4-tu{
		width: 14vw;
		height: 14vw;
	}
	.con4-2{
		text-align: center;
	}
	.con5{
		display: flex;
		margin-top: 8vw;
		margin-left: 2vw;
	}
	.con5-1{
		margin-top: 1vw;
		margin-left: 2vw;
		font-weight: 800;
	}
	.con5-tu{
		width: 8vw;
		height: 8vw;
	}
	.con6{
		margin-top: 2vw;
		margin-left: 1.5vw;
		display: flex;
	}
	.con6-2{
		background-color: #FFFACD;
		width: 47vw;
	}
	.con6-1-tu{
		width: 45vw;
		border-radius: 4vw;
	}
	.con6-1-tu1{
		width: 4vw;
		height: 4vw;
	}
	.con6-1-p{
		font-size: 3vw;
	}
	.con6-1-2{
		display: flex;
		justify-content: space-around;
		width: 40vw;
		margin-top: 3vw;
	}
	.con6-1-21{
		display: flex;
	}
	.con6-3tu{
		width: 45vw;
		border-radius: 3vw;
	}
	.con6-3{
		margin-left: 3vw;
	}
	.con8-tu{
		margin-top: 5vw;
		margin-left: 10vw;
		border-radius: 3vw;
	}
	.con8-2-1{
		text-align: center;
		font-size: 6vw;
	}
</style>
