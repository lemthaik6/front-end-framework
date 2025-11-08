<script setup> 
// c1 : option Api
// c2 : composition Api : dùng ref , reactive
import { ref , reactive } from 'vue';
  //1. Dung ref voi kieu du lieu nguyen thuy
  // Student Information
  let count = ref(0);
  let studentName = ref("Nguyen Van A");
  let studentEmail = ref("lemthai1808@gmail.com");
  let studentAge = ref(18);
  let studentIsActive = ref(true);

  // State for amount and status
  let state = reactive ({amount:0 , Name : 'abc', status: true});
  function incrementCount(){
    count.value++;
  }
  function decrementAmount(){
    state.amount--;
  }

  // Two-way data binding
  let hoten = ref('Le minh thai');

  // Event binding
  function onclickDangKy(){
    alert("ban da dang ky thanh cong");
  }
  function onBlurInput(event){
    console.log("ban vua roi khoi input" , event.target.value);
  }

  // Style binding
  const styleString = ref('color: blue; font-size: 20px;');

</script>
<template>
   <h1>Student Information</h1>
   <ul class="list-group">
      <li class="list-group-item">Name: {{ studentName }}</li>
      <li class="list-group-item">Email: {{ studentEmail }}</li>
      <li class="list-group-item">Age: {{ studentAge }}</li>
      <li class="list-group-item">Active: {{ studentIsActive ? 'dang hoc' : 'dang bao luu' }}</li>
   </ul>   

   count : {{ count }} <br/>
   <button class="btn btn-primary" @click = "incrementCount">Tang count</button> <br/>
   <!-- hien thi gia tri thuoc tinh doi tuong : {ten doi tuong } . {ten thuoc tinh} -->
   amount : {{ state.amount }} <br/>
   <button class="btn btn-warning" @click = "decrementAmount">giam amount</button> <br/>

   <h3> 2 may data binding</h3>
   <p>su dung dong bo du lieu tu code js va html</p>
   <div>
      <label class="form-label">Ho ten :</label>
      <input type="text" class="form-control" v-model="hoten" />
      <p> xin chao {{ hoten }}</p>
    </div>
    <h3>event binding</h3>
    <p>su dung de bat du kien nguoi dung tuong tac voi html</p>
    <div>
      <h6>bat su kien</h6>
      <button class="btn btn-success" @click="onclickDangKy">Click me</button>
      <h6>bat su kien blur</h6>
      <input type="text" class="form-control" @blur="onBlurInput" />
    </div> <hr>
    <h3> class binding</h3>
    <p>
      v-bind:class dung de binding các lớp css cho 1 phần tử
    </p>
    <p>
      class binding - chuỗi
    </p>
    <div v-bind:class="'active'">{{ hoten }}</div>
    <p>class binding - đối tượng</p>
    <div :class="{active: state.amount >=0}">{{ state.amount }}</div>
    <hr>
    <p>style chuoi,doi tuong,dieu kien</p>
    <div :style="styleString">this is a styled</div>
    <h3>Kết hợp class binding và style binding</h3>
    <div :class="['card', state.status ? 'active' : 'deactive']" :style="{backgroundColor: state.status ? 'yellow' : 'brown'}">Đây là div kết hợp class và style binding.</div>
</template>

<style>
  .active{
    color : red;
    font-weight : bold;
    background-color: yellow;
  }
  .deactive{
    color : gray;
    font-style : italic;
    background-color: brown;
  }
</style>