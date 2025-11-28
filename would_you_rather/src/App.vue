<script setup>
import WouldYouRather from './components/WouldYouRather.vue'
import { ref } from 'vue'

//this stores the question we want to show
const wyrQuestion=ref('Live in a house shaped like a traingle or a house shaped like a circle') 
//these store the two possible answers
const wyrAnswer1=ref('Triangle house')
const wyrAnswer2=ref('Circle house')

//this will store the user's answer once they made a choice 
const userSelection=ref('')
//this function runs when the child component emits an answer
function updateUserSelection(userChoice){
  userSelection.value=`Thanks! you chose ${userChoice}`
}

</script>

<template>
  <div id="app-component">
  <!--we pass the question and answers to the child component -->

  <h1>Would You Rather?</h1>
  
  <WouldYouRather 
  v-bind:question="wyrQuestion"
  v-bind:answer1="wyrAnswer1"
  v-bind:answer2="wyrAnswer2"
  v-on:answer-selected="updateUserSelection"
  />
  <!--show the user's choice -->
  {{ userSelection }}
  </div>
</template>

<style scoped>
#app-component{

/* font-size: 3em;*/
  background-color: aqua;
  padding: 40px;
}
p{
  font-family: 'Courier New', Courier, monospace;
}
</style>
