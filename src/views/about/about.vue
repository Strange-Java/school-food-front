<template>
  <div class="about">
    <top></top>
    <div class="about1">
        <div class="about2">
            <img src="../../assets/image/logo.png">
            <div style="margin-top:20px;font-size:20px">{{remark.title}}</div>
            <div style="margin-top:20px">作者:{{remark.author}}</div>
            <div style="margin-top:20px">邮箱:{{remark.email}}</div>
            <div style="margin-top:20px">联系电话:{{remark.tel}}</div>
            <div style="margin-top:20px;width:600px;text-align: center;">简介:{{remark.introduce}}
            </div>
        </div>
    </div>
    <bottom></bottom>
  </div>
</template>

<script>
  import {getFoodRemarkByOne} from '../../api/api'
  import top from '@/components/top'
  import bottom from '@/components/bottom'
  export default {
    data() {
      return{
        remark: {}
      }
    },
    components: {
        top,
        bottom,
    },
    methods: {
      getFoodRemarkByOne() {
        getFoodRemarkByOne().then(res => {
          if (res.code == 1000) {
            this.remark = res.data
          }
        })
      }
    },
    created() {
     
    },
    mounted() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      });
      this.getFoodRemarkByOne()
    }
 }
</script>

<style scoped>
@import url('../../assets/css/about.css');
</style>