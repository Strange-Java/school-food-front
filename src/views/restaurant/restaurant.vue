<template>
  <div class="restaurant">
    <top></top>
    <div class="food1">
        <div class="food2">
            <div class="food3">
                <div style="width:50px">名称:</div>
                <el-input v-model="search.name" placeholder="请输入餐厅名称"></el-input>
            </div>
            <el-button icon="el-icon-search" style="margin-left:10px;font-family:'黑体'" type="primary" @click="toSearch">搜索</el-button>
        </div>
    </div>
    <div class="index10 restaurant1">
      <div class="index11 restaurant2">
        <div class="restaurant4">
          <el-empty v-if="tableData.length <= 0" style="font-family:'黑体';width:100%" description="暂无数据"></el-empty>
          <div v-if="tableData.length > 0" class="index14 restaurant3" v-for="(item,index) in tableData" @click="toInfo(item.id)">
            <div class="index16">
              <img :src="item.image.split(',')[0]">
              <div class="index19">
                {{index + 1}}
              </div>
            </div>
            <div class="index20">
              <div class="index21">
                <div class="index22">{{item.name}}</div>
                <div class="index23">餐厅地址:{{item.address}}</div>
                <div class="index24">营业时间:{{item.open}}</div>
              </div>
            </div>
          </div>
        </div>
        <el-pagination
          background
          layout="prev, pager, next"
          :page-size="search.pageSize"
          :current-page="search.pageNumber"
          @current-change="handleCurrentChange"
          :total="total">
        </el-pagination>
      </div>
    </div>
    <bottom></bottom>
  </div>
</template>

<script>
  import {getFoodRestaurantPage} from '../../api/api'
  import top from '@/components/top'
  import bottom from '@/components/bottom'
  export default {
    data() {
      return{
        search: {
            name: "",
            school: "",
            pageNumber: 1,
            pageSize:9
        },
        total: 0,
        tableData: []
      }
    },
    components: {
        top,
        bottom,
    },
    methods: {
      toSearch() {
        this.search.pageNumber = 1
        this.getFoodRestaurantPage()
      },
      toInfo(id) {
        this.$router.push("/restaurantInfo?id=" + id)
      },
      handleCurrentChange(val) {
        this.search.pageNumber = val
        this.getFoodRestaurantPage()
      },
      getFoodRestaurantPage() {
        getFoodRestaurantPage(this.search).then(res => {
          if (res.code == 1000) {
            this.tableData = res.data.records
            this.total = res.data.total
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
      var user = JSON.parse(window.localStorage.getItem("user_info"))
      this.search.school = user.school
      this.getFoodRestaurantPage()
    }
 }
</script>

<style scoped>
@import url('../../assets/css/restaurant.css');
@import url('../../assets/css/food.css');
@import url('../../assets/css/index.css');
.food3>>>.el-input__inner {
  -webkit-appearance: none;
  background-color: #EEF0F3;
  background-image: none;
  border-radius: 4px;
  border: 0;
  width: 100%;
  font-family: '黑体';
}
</style>