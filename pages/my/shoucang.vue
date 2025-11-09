<template>
	<view class="">
		<view v-for="(item,index) in item"  class="con1">
		<view class="con1-back">
			<view class="con1-back1"></view>
			<view class="con1-img">
				<image :src="item.con1img" mode=""></image>
			</view>
		</view>
		<view class="con1-jianjie">
			<view class="">{{item.jianjie}}</view>
			<view class="jianjie1">{{item.jianjie1}}</view>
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
						con1img:"/static/shan1.jpg",
						jianjie:"简介",
						jianjie1:"11111111111111111111111111111111111111111111"
						},
						{
						con1img:"/static/chen.jpg",
						jianjie:"简介",
						jianjie1:"11111111111111111111111111111111111111111111"
						},
						{
						con1img:"/static/kang.jpg",
						jianjie:"简介",
						jianjie1:"11111111111111111111111111111111111111111111"
						},
						{
						con1img:"/static/lv.jpg",
						jianjie:"简介",
						jianjie1:"11111111111111111111111111111111111111111111"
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
	.con1-back1{
		background-color: #42b983;
		width: 200px;
		height: 200px;
		position: absolute;
		border-radius: 30px;
	}
	.con1-back .con1-img image{
		width: 190px;
		height: 190px;
		padding: 5px;
		border-radius: 40px;
		position: relative;
	}
	.con1-jianjie{
		background-color: white;
		margin-left: 70vw;
		margin-top: -50vw;
		width: 10vw;
	}
	.con1{
		padding: 2vw;
		border-bottom: solid 10px #efefef; 
		height: 200px;
	}
	.jianjie1{
		margin-left: -10vw;
	}
</style>