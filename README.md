# Cálculo de Orçamento para Festas

Página web que monta o orçamento de uma festa a partir do número de convidados, dos salgados e das bebidas escolhidos.

## Funcionalidades

- Dados do cliente, data, duração e endereço do evento
- Escolha do tipo de festa
- Seleção de salgados (fritos, folhados e assados) e de bebidas, com quantidades
- Sugestão automática de **18 salgados** e **1 garrafa de 2 L** por pessoa
- Cálculo do valor total conforme os itens são alterados
- Página de resultado com o resumo do orçamento

## Tecnologias

- HTML5, CSS3 e JavaScript
- `localStorage`, para levar os dados até a página de resultado

## Como executar

Não precisa de instalação:

```bash
git clone https://github.com/gus7avoh/budget_calculation.git
cd budget_calculation
```

Abra o arquivo `index.html` no navegador.

## Estrutura

| Arquivo | Responsabilidade |
| --- | --- |
| `index.html` | Formulário do orçamento |
| `resultado.html` | Resumo do orçamento |
| `Js_Interface.js` | Navegação entre as etapas |
| `Js_Functions.js` | Seleção de itens, preços e cálculos |
| `Js_Resultado.js` | Preenchimento da página de resultado |
| `Js_Frete.js` | Reservado para o cálculo de frete, ainda não implementado |

Os preços ficam nas listas `salgadosValor` e `bebidasValor`, em `Js_Functions.js`.

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
