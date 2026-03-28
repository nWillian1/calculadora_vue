<script setup>
const props = defineProps(['historico', 'limparHistorico']);
</script>

<template>
    <div class="class-mt5">
        <div class="d-flex justify-content-between align-items-center mt-5 mb-3">
            <h4 class="m-0">Histórico de Operações</h4>
            <button v-if="props.historico.length > 0" @click="props.limparHistorico" class="btn btn-sm btn-outline-danger">
                Limpar Tudo
            </button>
        </div>
        <ul class="list-group shadow-sm">
            <li v-for="calculo in props.historico" class="list-group-item d-flex justify-content-between align-items-center">
                <span>
                    {{ calculo.numero1 }}
                    <strong>{{ { adicao: '+', subtracao: '-', multiplicacao: '*', divisao: '/' }[calculo.operacao] }}</strong>
                    {{ calculo.numero2 }}
                </span>
                <span class="badge bg-primary rounded-pill">
                    = {{ calculo.resultado }}
                </span>
            </li>
        </ul>
    </div>
</template>