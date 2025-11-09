<template>
	<view class="con1">
		<view class="con1-item">
			<uni-search-bar @confirm="search" :focus="true" v-model="searchValue" @blur="blur" @focus="focus" @input="input"
				@cancel="cancel" @clear="clear" >
			</uni-search-bar>	
		</view>		
	</view>
	<view class="con7">
		<uni-popup ref="a" type="bottom" background-color="white">
			<view class="con7-1">
				<view>山东省</view>
				<view>河南省</view>
				<view>河北省</view>
			</view>
		</uni-popup>
	</view>
	<view class="con2">
		<view class="con2-item">
			<view class="con2-1">地区</view>
			<image class="con2-2" @click="go()" src="../../static/下箭头.png" mode=""></image>
		</view>
		<view class="con2-item">
			<view class="con2-1">类型</view>
			<image class="con2-2" src="../../static/下箭头.png" mode=""></image>
		</view>
		<view class="con2-item">
			<view class="con2-1">国籍</view>
			<image class="con2-2" src="../../static/下箭头.png" mode=""></image>
		</view>
		<view class="con2-item">
			<view class="con2-1">价格</view>
			<image class="con2-2" src="../../static/下箭头.png" mode=""></image>
		</view>
		<view class="con2-item">
			<view class="con2-1">年龄</view>
			<image class="con2-2" src="../../static/下箭头.png" mode=""></image>
		</view>
	</view>
	<view class="con3">
		<view class="con3-t">
			<view class="con3-1">
				<view class="con3-11">山东师范大学</view>
				<view class="con3-12">10-15k</view>
			</view>
			<view class="con3-2">
				<view class="con3-21">Java 前端 c++</view>
				<view class="con3-22">3-5年 本科</view>
			</view>
			<view class="con3-3">
				<view class="con3-31">
					<image class="con3-311" src="../../static/定位.png" mode=""></image>
					<view class="con3-312">济南市</view>
				</view>
				<view class="con3-32">
					<image class="con3-321" src="../../static/clock.png" mode=""></image>
				    <view class="con3-322">2025-01-20截止报名</view>
				</view>
			</view>
			<view class="con3-4">
				<view class="con3-41">
					<image class="con3-411" src="../../static/易.jpeg" mode=""></image>
					<view class="con3-412">高女士</view>
				</view>
				<view class="con3-42">
					已有
					<text style="font-size: 4vw;color: black;">16</text>
					人报名
				</view>
				<view class="con3-43">3小时前更新</view>
			</view>
		</view>
	</view>
	
	<view class="con4">
		<view class="con4-t">
			<view class="con4-1">
				<view class="con4-11">THY文化传媒有限公司</view>
				<view class="con4-12">10-15k</view>
			</view>
			<view class="con4-2">
				<view class="con4-21">c Java</view>
			</view>
			<view class="con4-3">
				<view class="con4-31">
					<image class="con4-311" src="../../static/定位.png" mode=""></image>
					<view class="con4-312">青岛市</view>
				</view>
				<view class="con4-32">
					<image class="con4-321" src="../../static/clock.png" mode=""></image>
				    <view class="con4-322">2025-01-20截止报名</view>
				</view>
			</view>
			<view class="con4-4">
				<view class="con4-41">
					<image class="con4-411" src="../../static/易1.jpg" mode=""></image>
					<view class="con4-412">朱女士</view>
				</view>
				<view class="con4-42">
					已有
					<text style="font-size: 4vw;color: black;">16</text>
					人报名
				</view>
				<view class="con4-43">5小时前更新</view>
			</view>
		</view>
	</view>
	<view class="con5" @click="godian()">
		<view class="con5-t">
			<view class="con5-1">
				<view class="con5-11">爵美有限公司</view>
				<view class="con5-12">7-12K</view>
			</view>
			<view class="con5-2">
				<view class="con5-21">CSS JAVA C</view>
			</view>
			<view class="con5-3">
				<view class="con5-31">
					<image class="con5-311" src="../../static/定位.png" mode=""></image>
					<view class="con5-312">济南市</view>
				</view>
				<view class="con5-32">
					<image class="con5-321" src="../../static/clock.png" mode=""></image>
				    <view class="con5-322">2025-01-20截止报名</view>
				</view>
			</view>
			<view class="con5-4">
				<view class="con5-41">
					<image class="con5-411" src="../../static/敖瑞鹏.jpg" mode=""></image>
					<view class="con5-412">刘先生</view>
				</view>
				<view class="con5-42">
					已有
					<text style="font-size: 4vw;color: black;">16</text>
					人报名
				</view>
				<view class="con5-43">7小时前更新</view>
			</view>
		</view>
	</view>
	<view class="con6">
		<view class="con6-t">
			<view class="con6-1">
				<view class="con6-11">模子无限公司</view>
				<view class="con6-12">8-15k</view>
			</view>
			<view class="con6-2">
				<view class="con6-21">Spring JS</view>
				<view class="con6-22">经验不限 本科</view>
			</view>
			<view class="con6-3">
				<view class="con6-31">
					<image class="con6-311" src="../../static/定位.png" mode=""></image>
					<view class="con6-312">济南市</view>
				</view>
				<view class="con6-32">
					<image class="con6-321" src="../../static/clock.png" mode=""></image>
				    <view class="con6-322">2025-01-20截止报名</view>
				</view>
			</view>
			<view class="con6-4">
				<view class="con6-41">
					<image class="con6-411" src="../../static/易.jpeg" mode=""></image>
					<view class="con6-412">王女士</view>
				</view>
				<view class="con6-42">
					已有
					<text style="font-size: 4vw;color: black;">16</text>
					人报名
				</view>
				<view class="con6-43">10小时前更新</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				title: 'Hello',
				a:""
			}
		},
		onLoad() {

		},
		methods: {
			godian(){
							wx.navigateTo({
								url:'/pages/center/dianji'
							});
						},
			focus(e) {
				uni.showToast({
					title: 'focus事件，输出值为：' + e.value,
					icon: 'none'
				})
		    },
			go(){
			
				this.$refs.a.open()
			},
			fz(){
				console.log(1111)
				wx.navigateTo({
					url:'/pages/index/fangzheng'
				});
			}

		}
	}
</script>

<style>
	.con7-1{
		
	}
	.con1{
		height: 10vw;
		background-color: #F4F4F4;
	}
	.con1-item{
		
	}
	.con2{
		height: 10vw;
		background-color:#F4F4F4;
	}
	.con2-item{
		display: flex;
		margin-top: 3vw;
	}
	.con2{
		display: flex;
		justify-content:space-around;
		height: 10vw;
	}
	.con2-2{
		width: 3vw;
		height: 3vw;
		margin-top: 1vw;
		margin-left: 3vw;
	}
	.con2-1{
		font-size: 4vw;
		font-weight: 600;
	}
	.con3{
		height: 35vw;
		background-color:#F4F4F4 ;
		padding: 2vw 3vw ;
	}
	.con3-t{
		background-color: white;
		width: 94vw;
		height: 46vw;
	}
	.con3-1{
		display: flex;
		justify-content: space-around;
	}
	.con3-11{
		font-size: 4.5vw;
		font-weight: 600;
		margin-left: -2vw;
		margin-top: 4vw;
	}
	.con3-12{
		margin-top: 5vw;
		color: #76D4D6;
	}
	.con3-2{
		display: flex;
		margin-top: 1vw;
	}
	.con3-21{
		margin-left: 5vw;
		color: darkorange;
		font-size: 2vw;
	}
	.con3-22{
		margin-left: 2vw;
		color: deepskyblue;
		font-size: 2vw;
	}
	.con3-3{
		display: flex;
		margin-top: 3.5vw;
		margin-left: 3vw;
	}
	.con3-31{
		display: flex;
	}
	.con3-32{
		display: flex;
	}
	.con3-311{
		width: 4.5vw;
		height: 4.5vw;
	}
	.con3-312{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con3-321{
		width: 4.5vw;
		height: 4.5vw;
		margin-left: 4vw;
	}
	.con3-322{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con3-4{
		display: flex;
		justify-content: space-around;
		margin-top: 3.5vw;
		border-top: #b6b8bc;
	}
	.con3-41{
		display: flex;
	}
	.con3-411{
		width: 8vw;
		height: 8vw;
		border-radius: 25vw;
	}
	.con3-412{
		margin-left:2vw ;
	}
	.con3-42{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con3-43{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con4{
		height: 35vw;
		background-color:#F4F4F4 ;
		padding: 2vw 3vw ;
	}
	.con4-t{
		background-color: white;
		width: 94vw;
		height: 46vw;
	}
	.con4-1{
		display: flex;
		justify-content: space-around;
	}
	.con4-11{
		font-size: 4.5vw;
		font-weight: 600;
		margin-left: 0vw;
		margin-top: 4vw;
		width: 65vw;
	}
	.con4-12{
		margin-top: 5vw;
		color: #76D4D6;
	}
	.con4-2{
		display: flex;
		margin-top: 1vw;
	}
	.con4-21{
		margin-left: 5vw;
		color: darkorange;
		font-size: 2vw;
	}
	.con4-22{
		margin-left: 2vw;
		color: deepskyblue;
		font-size: 2vw;
	}
	.con4-3{
		display: flex;
		margin-top: 3.5vw;
		margin-left: 3vw;
	}
	.con4-31{
		display: flex;
	}
	.con4-32{
		display: flex;
	}
	.con4-311{
		width: 4.5vw;
		height: 4.5vw;
	}
	.con4-312{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con4-321{
		width: 4.5vw;
		height: 4.5vw;
		margin-left: 4vw;
	}
	.con4-322{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con4-4{
		display: flex;
		justify-content: space-around;
		margin-top: 3.5vw;
	}
	.con4-41{
		display: flex;
	}
	.con4-411{
		width: 8vw;
		height: 8vw;
		border-radius: 25vw;
	}
	.con4-412{
		margin-left:2vw ;
	}
	.con4-42{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con4-43{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con5{
		height: 35vw;
		background-color:#F4F4F4 ;
		padding: 2vw 3vw ;
	}
	.con5-t{
		background-color: white;
		width: 94vw;
		height: 46vw;
	}
	.con5-1{
		display: flex;
		justify-content: space-around;
	}
	.con5-11{
		font-size: 4.5vw;
		font-weight: 600;
		margin-left: -1vw;
		width: 63vw;
		margin-top: 4vw;
	}
	.con5-12{
		margin-top: 5vw;
		color: #76D4D6;
	}
	.con5-2{
		display: flex;
		margin-top: 1vw;
	}
	.con5-21{
		margin-left: 5vw;
		color: darkorange;
		font-size: 2vw;
	}
	.con5-22{
		margin-left: 2vw;
		color: deepskyblue;
		font-size: 2vw;
	}
	.con5-3{
		display: flex;
		margin-top: 3.5vw;
		margin-left: 3vw;
	}
	.con5-31{
		display: flex;
	}
	.con5-32{
		display: flex;
	}
	.con5-311{
		width: 4.5vw;
		height: 4.5vw;
	}
	.con5-312{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con5-321{
		width: 4.5vw;
		height: 4.5vw;
		margin-left: 4vw;
	}
	.con5-322{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con5-4{
		display: flex;
		justify-content: space-around;
		margin-top: 3.5vw;
	}
	.con5-41{
		display: flex;
	}
	.con5-411{
		width: 8vw;
		height: 8vw;
		border-radius: 25vw;
	}
	.con5-412{
		margin-left:2vw ;
	}
	.con5-42{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con5-43{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con6{
		height: 35vw;
		background-color:#F4F4F4 ;
		padding: 2vw 3vw ;
	}
	.con6-t{
		background-color: white;
		width: 94vw;
		height: 46vw;
	}
	.con6-1{
		display: flex;
		justify-content: space-around;
	}
	.con6-11{
		font-size: 4.5vw;
		font-weight: 600;
		margin-left: -1vw;
		margin-top: 4vw;
		width: 60vw;
	}
	.con6-12{
		margin-top: 5vw;
		color: #76D4D6;
	}
	.con6-2{
		display: flex;
		margin-top: 1vw;
	}
	.con6-21{
		margin-left: 5vw;
		color: darkorange;
		font-size: 2vw;
	}
	.con6-22{
		margin-left: 2vw;
		color: deepskyblue;
		font-size: 2vw;
	}
	.con6-3{
		display: flex;
		margin-top: 3.5vw;
		margin-left: 3vw;
	}
	.con6-31{
		display: flex;
	}
	.con6-32{
		display: flex;
	}
	.con6-311{
		width: 4.5vw;
		height: 4.5vw;
	}
	.con6-312{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con6-321{
		width: 4.5vw;
		height: 4.5vw;
		margin-left: 4vw;
	}
	.con6-322{
		font-size: 3vw;
		color: #b6b8bc;
	}
	.con6-4{
		display: flex;
		justify-content: space-around;
		margin-top: 3.5vw;
	}
	.con6-41{
		display: flex;
	}
	.con6-411{
		width: 8vw;
		height: 8vw;
		border-radius: 25vw;
	}
	.con6-412{
		margin-left:2vw ;
	}
	.con6-42{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}
	.con6-43{
		font-size: 3.5vw;
		margin-top: 1vw;
		color: #b6b8bc;
	}

</style>
