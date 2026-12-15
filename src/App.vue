<template>
  <h1>โปรแกรมคำนวน BMI V1.0555</h1>
  กรุณาป้อนน้ำหนัก : 
  <input type="text" v-model="weight"> <br>
  กรุณาป้อนส่วนสูง :
  <input type="text" v-model="height"> <br>
  <button @click="calculate">คำนวน</button>
  <h3>{{ bmi.toFixed(2) }}</h3>
</template>

<script setup>
import { ref } from 'vue'

const weight = ref(0)
const height = ref(0)
const bmi = ref(0)

function calculate(){
  bmi.value = weight.value / ((height.value / 100) * (height.value / 100));
  console.log(bmi.value)
}
</script>

<style scoped>

</style>