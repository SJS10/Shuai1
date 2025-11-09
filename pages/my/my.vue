<template>
	<view class="container">
	    <view class="con1">
	    	<image class="con1-edit" src="/static/微信图片_202501171722461.png" mode=""></image>
			<image class="con1-share" src="/static/微信图片_20250117172245.png" mode=""></image>
	    </view>
	<view class="con2">
		<image class="avatar" src="/static/zhs.jpg" mode=""></image>
		<view class="header">
		  <view  class="h1">
			  <view class="heartbeat">{{heartbeat.num}}</view>
			  <view class="heartbeatt">{{heartbeat.heartbeatt}}</view>
		  </view>
		  <view class="h1">
		  		  <view class="attention">{{attention.num}}</view>
		  		  <view class="attentionn">{{attention.attentionn}}</view>
		  </view>
		  <view class="h1">
		  		  <view class="fans">{{fans.num}}</view>
		  		  <view class="fanss">{{fans.fanss}}</view>
		  </view>
	    </view>
		<view class="con2-name">你的小硕</view>
		<view class="con2-v">
					<image class="con2-visit" src="/static/微信图片_20250117172246.png" mode=""></image>
					<view class="con2-visitt">访客</view>
				</view>
		<view class="con4">
			<view @click="gopage()" class="con4-item">
				<image class="con4-logo" src="/static/微信图片_20250117172804.png" mode=""></image>
				<view class="con4-name">我的资料</view>
				<image class="con4-go" src="/static/跳转.png" mode=""></image>
			</view>
			<view @click="gopage1()" class="con4-item">
				<image class="con4-logo" src="/static/微信图片_20250117172746.png" mode=""></image>
				<view class="con4-name">我的收藏</view>
				<image class="con4-go" src="/static/跳转.png" mode=""></image>
			</view>
			<view @click="gopage2()" class="con4-item">
				<image class="con4-logo" src="/static/微信图片_20250117172230.png" mode=""></image>
				<view class="con4-name">我的消息</view>
				<image class="con4-go" src="/static/跳转.png" mode=""></image>
			</view>
			<view @click="gopage3()" class="con4-item">
						<image class="con4-logo" src="/static/微信图片_202501171722462.png" mode=""></image>
						<view class="con4-name">设置</view>
						<image class="con4-go" src="/static/跳转.png" mode=""></image>
					</view>
		</view>
	</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				title: 'Hello',
				heartbeat:{
										num:"4184",
										heartbeatt:"心动"
									},
									fans:{
										num:"254",
										fanss:"粉丝"
									},
									attention:{
										num:"6",
										attentionn:"关注"
									}
			}
		},
		onLoad() {

		},
		methods: {
			gopage(){
						uni.navigateTo({
							url:"/pages/my/wo"
						})
					},
					gopage1(){
						uni.navigateTo({
							url:'/pages/my/shoucang'
						})
					},
					gopage2(){
						uni.navigateTo({
							url:"/pages/my/xiaoxi"
						})
					},
					gopage3(){
						uni.navigateTo({
							url:"/pages/my/shezhi"
						})
					}
		}
	}
</script>

<style>
	.con1
	{
		width: 100vw;
		height: 35vw;
		background-color: antiquewhite;
		display: flex;
	}
	.con1-edit
	{
		margin-left: 82vw;
		width: 30px;
		height: 30px;
	}
	.con1-share
	{
		margin-left: 3vw;
		width: 30px;
		height: 30px;
	}
	.avatar
	{
		margin-left: 5vw;
		margin-top: -2vw;
		width: 90px;
		height: 90px;
		border-radius: 50%;
	}
	.con2
	{
		background-color: whitesmoke;
		width: 100vw;
		height: 100vw;
		border-radius: 5vw 5vw 0vw 0vw;
	}
	.header
	{
		display: flex;
		text-align: center;
	}
	.heartbeat
	{
		margin-left: 40vw;
		margin-top: -16vw;
		font-weight: 700;
		font-size: 4vw;
	}
	.heartbeatt
	{
		margin-left: 40vw;
		margin-top: 1vw;
		color: gray;
	}
	.attention
	{
		margin-left: 15vw;
		margin-top: -16vw;
		font-weight: 700;
		font-size: 4vw;
	}
	.attentionn
	{
		margin-left: 15vw;
		margin-top: 1vw;
		color: gray;
	}
	.fans
	{
		margin-left: 15vw;
		margin-top: -16vw;
		font-weight: 700;
		font-size: 4vw;
	}
	.fanss
	{
		margin-left: 15vw;
		margin-top: 1vw;
		color: gray;
	}
	.con2-name
	{
		margin-left: 3vw;
		font-size: 5vw;
		font-weight: 600;
	}
	.con4
	{
		margin-top: 5vw;
	}
	.con4-item
	{
		display: flex;
			/* background: #ebb23e; */
		border-bottom: 1px solid #cccccc;
		padding: 3vw 2vw;
	}
	.con4-logo
	{
			width: 8vw;
			height: 8vw;
	}
	.con4-name
	{
			font-size: 4.5vw;
			margin-left: 2vw;
			width: 75vw;
			line-height: 8vw;
	}
	.con4-go
	{
			width: 6vw;
			height: 6vw;
			margin-top: 1vw;
	}
	.con2-v
	{
		display: flex;
	}
	.con2-name
	{
		margin-left: 10vw;
		font-size: 5vw;
		font-weight: 600;
	}
	.con2-visit
	{
		width: 5vw;
		height: 5vw;
		margin-left: 80vw;
	}
	.con2-visitt
	{
		margin-left: 2vw;
		font-size: 2vw;
	}
</style>