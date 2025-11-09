<template>
	<view class="">
		<view class="con1">
			<view class="con1-name">头像</view>
			<view class="con1-imag">
				<image src="/static/zhs.jpg"></image>
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		<view class="con1">
			<view class="con1-name">名字</view>
			<view style="padding-left:2vw;padding-top: 3vw;width: 8vw;" class="">
				BoBo
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		<view class="con1">
			<view class="con1-name">拍一拍</view>
			<view style="width: 10vw;" class="">
				
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		<view class="con1">
			<view style="width: 78vw;line-height: 3vw;padding-top: 3vw;font-weight: 600;" class="con1-name1">社交平台号</view>
			<view style="padding-left:2vw;padding-top: 3vw;width: 10vw;" class="a1">
				12345
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		<view class="con1">
			<view class="con1-name">名片</view>
			<view style="width: 10vw;" class="">
				
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		<view class="con1">
			<view class="con1-name">更多信息</view>
			<view style="width: 10vw;" class="">
				
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		<view class="con1">
			<view class="con1-name">我的地址</view>
			<view style="width: 10vw;" class="">
				
			</view>
			<view class="con1-imag2">
				<image src="/static/跳转.png" mode=""></image>
			</view>
		</view>
		
		
		<view class=""></view>
		<view class=""></view>
		<view class=""></view>
		<view class=""></view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				title: 'Hello'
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
		border-bottom: 2px solid #d4d4d4;
		margin-left: 1vw;
	}
	.con1 .con1-imag image{
		width: 10vw;
		height: 10vw;
		border-radius: 10vw;
	}
	.con1-imag2 image{
		width: 3vw;
		height: 3vw;
		margin-top: 4vw;
		padding-bottom: 2vw;
		 padding-left: 2vw; 
	}
	.con1-name{
		width: 80vw;
		line-height: 3vw;
		padding-top: 3vw;
		font-weight: 600;
	}
	.a1{
		padding-top: 3vw;
		
	}
</style>
