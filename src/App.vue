<script setup>

  import {reactive} from 'vue';

  const estado = reactive ({
    numero1: '',
    numero2: '',
    operacao: 'adicao',
    historico: [],
  })

  const getResultado = () => {
    switch (estado.operacao) {
      case 'adicao':
        return Number(estado.numero1) + Number(estado.numero2);
      case 'subtracao': 
        return Number(estado.numero1) - Number(estado.numero2);
      case 'multiplicacao':
        return Number(estado.numero1) * Number(estado.numero2);
      case 'divisao':
        return numero2 === 0 ? 0 : Number(estado.numero1) / Number(estado.numero2);
      default:
        return 0;
  }
}

const limparCampos = () => {
  estado.numero1 = '';
  estado.numero2 = '';
}

const salvarNoHistorico = () => {
  if (estado.numero1 === '' || estado.numero2 === '') {
    alert ('Preencha todos os campos');
    return 0;
  }
  estado.historico.push({
    operacao: estado.operacao,
    numero1: estado.numero1,
    numero2: estado.numero2,
    resultado: getResultado(),
  })
}

const limparHistorico = () => {
  if (estado.historico.length > 0) {
    estado.historico = [];
  }
}
</script>

<template>
  <div class="container">
    <header class="p-5 mb-4 mt-4 text-center bg-dark rounded-3">
          <h1 class="text-white">Calculadora em Tempo Real</h1>
    </header>
      <div class="row g-3"> <div class="col-md-4">
        <input v-model="estado.numero1" type="number" class="form-control" placeholder="Número 1" required>
    </div>
    <div class="col-md-4">
        <select @change="limparCampos" v-model="estado.operacao" class="form-select"> <option value="adicao">Adição (+)</option>
            <option value="subtracao">Subtração (-)</option>
            <option value="multiplicacao">Multiplicação (*)</option>
            <option value="divisao">Divisão (/)</option>
            </select>
    </div>
    <div class="col-md-4">
        <input v-model="estado.numero2" type="number" class="form-control" placeholder="Número 2" required>
    </div>
</div>

<div class="mt-4 p-3 bg-primary text-white rounded text-center">
    <h2 class="m-0">Resultado: {{ getResultado() }}</h2>
    <button @click="salvarNoHistorico" class="btn btn-sm btn-outline-light mt-2">
      <span class="opacity-75"></span> Salvar Operação no Histórico
</button>
</div>
<div class="class-mt5">
  <div class="d-flex justify-content-between align-items-center mt-5 mb-3">
    <h4 class="m-0">Histórico de Operações</h4>
    
    <button v-if="estado.historico.length > 0" @click="limparHistorico" class="btn btn-sm btn-outline-danger">
        Limpar Tudo
    </button>
</div>
  <ul class="list-group shadow-sm">
    <li v-for="calculo in estado.historico" class="list-group-item d-flex justify-content-between align-items-center">
      <span>
                {{ calculo.numero1 }} 
                <strong>{{ { adicao: '+', subtracao: '-', multiplicacao: '*', divisao: '/' }[calculo.operacao] }}</strong> {{ calculo.numero2 }}
            </span>
            <span class="badge bg-primary rounded-pill">
                = {{ calculo.resultado }}
            </span>
    </li>
  </ul>
</div>
  </div>
</template>

<style scoped>

  .btn-outline-light {
    border-width: 1px; 
    transition: all 0.2s ease-in-out; 
}

.btn-outline-light:hover {
    color: var(--bs-primary); 
    background-color: white; 
    border-color: white;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1); 
}

.btn-outline-light span {
    margin-right: 4px; 
}

</style>
