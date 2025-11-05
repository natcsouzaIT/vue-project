<script setup>
import { ref, computed } from 'vue'

const num1 = ref(0)
const num2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  switch (operacao.value) {
    case '+':
      return num1.value + num2.value
    case '-':
      return num1.value - num2.value
    case '*':
      return num1.value * num2.value
    case '/':
      return num1.value / num2.value
  }
})
</script>

<template>
  <div class="container mt-5">
    <h2 class="text-center mb-4">Calculadora Aritmética</h2>

    <div class="mb-3">
      <input type="number" class="form-control" v-model.number="num1" placeholder="Número 1" />
    </div>

    <div class="mb-3">
      <input type="number" class="form-control" v-model.number="num2" placeholder="Número 2" />
    </div>

    <div class="mb-3">
      <select class="form-select" v-model="operacao">
        <option value="+">Somar (+)</option>
        <option value="-">Subtrair (-)</option>
        <option value="*">Multiplicar (*)</option>
        <option value="/">Dividir (/)</option>
      </select>
    </div>

    <div class="alert alert-primary text-center">
      Resultado: {{ resultado }}
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 400px;
}

input, select {
  font-size: 1.1rem;
}

h2 {
  font-weight: 600;
}

.alert {
  font-size: 1.2rem;
}
</style>


