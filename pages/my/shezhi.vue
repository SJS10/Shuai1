<template>
	<view class="">
	<view v-for="(item,index) in item" class="con1">
		<view class="con1-con">
			{{item.con1con}}
		</view>
		<view class="con1-num">{{item.con1num}}</view>
		<view class="con1-img">
			<image :src="item.con1img" mode=""></image>
		</view>
	</view>
	</view>
</template>

<script>
	export default {
			data() {
				return {
					item:[
						{
						con1con:"绑定手机号",
						con1num:"+86 1111111",
						con1img:"/static/跳转.png"
						},
						{
						con1con:"账号与安全",
						con1num:"",
						con1img:"/static/跳转.png"
						},
						{
						con1con:"隐私设置"	,
						con1num:"",
						con1img:"/static/跳转.png"
						},
						{
						con1con:"通用设置"	,
						con1num:"",
						con1img:"/static/跳转.png"
						},
						{
						con1con:"通知设置"	,
						con1num:"",
						con1img:"/static/跳转.png"
						},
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
		border-bottom: 2px solid #d4d4d4;
		height: 10vw;
		padding-top: 5vw;
		color: black;
		margin-left: 2vw;
	}
	.con1-img image{
		width: 5vw;
		height: 5vw;
	}
	.con1-num{
		width: 70vw;
		margin-left: 30vw;
	}
	.con1-con{
		width: 80vw;
		font-weight: 600;
		
	}
</style>