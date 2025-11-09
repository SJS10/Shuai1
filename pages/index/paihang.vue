<template>
	<view class="con1">
		点击排行榜
	</view>
	<view class="con1-1">
		<view class="con2">
			<view class="con2-1">1.</view>
			<view class="con2-2">坤坤</view>
			<view class="con2-3">你干嘛 哎呦</view>
		</view>
		<view class="con2">
			<view class="con2-1">2.</view>
			<view class="con2-2">帅</view>
			<view class="con2-31">唱，跳，rap</view>
		</view>
		<view class="con2">
			<view class="con2-1">3.</view>
			<view class="con2-2">无名</view>
			<view class="con2-32">没</view>
		</view>
		<view class="con2">
			<view class="con2-1">4.</view>
			<view class="con2-2">没名</view>
			<view class="con2-33">无</view>
		</view>
		<view class="con3">
			<view class="con2-11">...</view>
		</view>
		<view class="con2">
			<view class="con2-1">10086.</view>
		</view>
		<view class="con3">没有更多了</view>
		<view class="">
			<image src="/static/焰灵姬3.png" class="con3-tu"></image>
		</view>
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
		text-align: center;
		font-size: 8vw;
		font-weight: 600;
	}
	.con1-1{
		background-color: beige;
		height: 60vh;
	}
	.con2{
		display: flex;
		margin-top: 3vw;
		margin-left: 3vw;
		width: 100vw;
		border: 1px solid black;
		background-color: white;
	}
	.con2-1{
		font-size: 7vw;
		color: red;
		
	}
	.con2-2{
		font-size: 5vw;
		margin-top: 1vw;
		margin-left: 7vw;
	}
	.con2-3{
		margin-top: 1.5vw;
		background-color: aqua;
		margin-left: 40vw;
		text-align: end;
	}
	.con2-31{
		margin-top: 1.5vw;
		background-color: yellow;
		margin-left: 45vw;
		text-align: end;
	}
	.con2-32,.con2-33{
		margin-top: 1.5vw;
		background-color: yellow;
		margin-left: 50vw;
		text-align: end;
	}
	.con3{
			width: 100vw;
	}
	.con2-11{
		font-size: 8vw;
		margin-left: 47vw;
	}
	.con3{
		text-align: center;
		font-size: 6vw;
	}
	.con3-tu{
		width: 40vw;
		height: 40vw;
		margin-left: 30vw;
	}
</style>