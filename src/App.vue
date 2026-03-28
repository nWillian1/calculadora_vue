<script setup>

  import {reactive} from 'vue';
  import Cabecalho from './components/Cabecalho.vue';
  import Formulario from './components/Formulario.vue';
  import Resultado from './components/Resultado.vue';
  import Historico from './components/Historico.vue';


  const estado = reactive ({
    numero1: '',
    numero2: '',
    operacao: 'adicao',
    historico: [],
  })

  const getResultado = () => {
    const { operacao, numero1, numero2 } = estado;
    if (!numero1 || !numero2) return 0;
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

    <Cabecalho />

    <Formulario :numero1="estado.numero1" 
      :numero2="estado.numero2" 
      :operacao="estado.operacao" 
      :alterar-numero1="e => estado.numero1 = e.target.value"
      :alterar-numero2="e => estado.numero2 = e.target.value"
      :alterar-operacao="e => estado.operacao = e.target.value"
      :limpar-campos="limparCampos"
    />

    <Resultado :resultado="getResultado()" 
        :salvar-no-historico="salvarNoHistorico"
      />

    <Historico :historico="estado.historico" 
      :limpar-historico="limparHistorico"
    />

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
