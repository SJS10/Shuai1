<template>
	<view >
		<view class="c1">
			<image class="c1-tu1" src="/static/帅哥2.jpg"></image>
			<image class="c1-tu1" src="/static/帅哥3.jpg"></image>
		</view>
		<view clsss="c2">
			<image class="c2-tu1" src="/static/ke.jpg"></image>
			<view class="c2-1">
			  <image class="c2-tu2" src="/static/分享.png"></image>
			  <view class="c2-t1">分享</view>
		  	  <image class="c2-tu2" :src="imgg" @click="souc()"></image>
			  <view class="c2-t1">收藏</view>
			  </view>
		</view>
		<view class="c3">
			<view class="c3-t1">帅</view>
			<view class="c3-t2">安徽·男神·NO1</view>
		</view>
		<view class="c4">
			男神介绍：
		</view>
		<view class="c5">
			  擅长唱歌跳舞。只有你想不到，没有我做不到<text style="font-weight: 600; color: blueviolet; font-size: 5vw;">选我</text>！！！
		</view>
		<view class="c6"></view>
		<view class="c7">
			<view class="c7-t1">联系总次数</view>
			<view class="c7-t2">100<text style="font-weight: 600; color: red;">w</text></view>
		</view>
		<view class="c8">点击查看排行榜</view>
		<view class="c9">
			<image class="c9-tu1" src="/static/热度.png"></image>
			<view class="c9-t1">热度:100</view>
			<view class="c9-t2">位居榜首，太棒了</view>
		</view>
		<view class="c6"></view>
		<view class="c10">
			接单类型
		</view>
		<view class="c11">
			<view class="c11-t1">T台走秀</view>
			<view class="c11-t2">礼仪</view>
			<view class="c11-t3">短视频</view>
		</view>
		<view class="c12">
		   <view class="c12-t1">衣服拍摄</view>
		   <view class="c12-t2">有money</view>
		   <view class="c12-t3">有很多money</view>
	    </view>
	</view>
	<view class="c13" @click="call()">
		<image src="/static/电话.png" class="c13-tu"></image>
		<view class="c13-1">call me</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				imgg:"/static/收藏 (1).png",
				phone:"123456677",
				title: 'Hello'
			}
		},
		onLoad() {
	
		},
		methods: {
			souc(){
				this.imgg="/static/收藏 (2).png"
			},
			call(){
				wx.makePhoneCall({
					phoneNumber:this.phone
				})
			}
		}
	}
</script>

<style>
	.c1{
		display: flex;
	}
	.c1-tu1{
		width: 50vw;
		height: 50vw;
		padding-top: 2vw;
	}
	.c2-1{
		display: flex;
		margin-left: 70vw;
		margin-top: -10vw;
	}
	.c2-tu2{
		width: 5vw;
		height: 5vw;
	}
	.c2-tu1{
		width: 15vw;
		height: 15vw;
		border-radius: 25vw;
	}
	.c3{
		display: flex;
		margin-top: 5vw;
	}
	.c3-t1{
		margin-left: 2vw;
		font-size: 4vw;
		font-weight: 800;
	}
	.c3-t2{
		margin-left: 55vw;
	}
	.c4{
		font-weight: 600;
		margin-top: 3vw;
	}
	.c5{
		margin-top: 1vw;
	}
	.c6{
		height: 3vw;
		background-color: #ccc;
		margin-top: 2vw;
	}
	.c7{
		display: flex;
	
	}
	.c7-t1{
		margin-left: 2vw;
		margin-top: 2vw;
	}
	.c7-tu1{
		width: 5vw;
		height: 5vw;
		margin-left: 20vw;
	}
	.c7-t2{
		/* margin-left: 63vw; */
		margin-left: 61vw;
		text-align: end;
		font-size: 5vw;
		margin-top: 2vw;
	}
	.c8{
		margin-left: 69vw;
		margin-top: 1vw;
		color: #ccc;
	}
	.c9{
		display: flex;
		margin-top: 2vw;
	}
	.c9-t1{
		margin-left: 2vw;
		color:#cc0099;
	}
	.c9-tu1{
		width: 5vw;
		height: 5vw;
		margin-top: 1vw;
	}
	.c9-t2{
		margin-left: 41vw
	}
	.c10{
		font-weight: 600;
		margin-top: 3vw;
	}
	.c11{
		display: flex;
		margin-top: 3vw;
	}
	.c11-t1{
		margin-left: 1vw;
	}
	.c11-t2{
	    margin-left: 20vw;
	}
	.c11-t3{
		margin-left: 35vw;
	}
	.c12{
		display: flex;
		margin-top: 3vw;
	}
	.c12-t1{
		margin-left: 1vw;
	}
	.c12-t2{
	    margin-left: 14vw;
	}
	.c12-t3{
		margin-left: 20vw;
	}
	.c13{
		margin-top: 4vw;
	}
	.c13-tu{
		width: 10vw;
		height: 10vw;
	}
</style>