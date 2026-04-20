<script setup>
import {ref} from 'vue'

const header = ref('WELCOME TO ECO ROUTE')
const about = ref([
"training",
"appearing",
"maarket ready good"
]) 
const name = ref("")
const gender = ref("")


</script>
<template>

<h1>{{header}}</h1>
<p v-for='item in about'>{{item}} </p>
<label>
  name
  <input type="text" placeholder="full name" v-model.trim="name"></input>
</label>
<br>
<label>
gender
<input type="radio" v-model.trim="gender" value="female" name="gender">female
<input type="radio" v-model.lazy="gender" value="male" name="gender">male
</label>
<br>
<P v-if="gender=='female'">WELCOME Mrs. {{name}}</P>




</template>

<style scoped>

</style>