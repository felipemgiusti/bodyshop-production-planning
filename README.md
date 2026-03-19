# Bodyshop Production Planning Optimization

Projeto em Python/Jupyter para planejamento de produção em operação de funilaria e pintura.

## Objetivo
Construir um plano de produção a partir do backlog e da capacidade disponível, respeitando restrições operacionais e buscando:
- maximizar a produção no período; ou
- maximizar a ocupação dos recursos.

## O que o projeto faz
- lê parâmetros, backlog e capacidade a partir de planilha de entrada
- transforma tempos de serviço em slots de produção
- modela restrições operacionais por etapa, grupo e linha
- executa funções de otimização para seleção e sequenciamento
- exporta resultados para arquivos de saída

## Stack
- Python
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Plotly / Matplotlib

## Estrutura sugerida
- `bodyshop_production_planning_portfolio_clean.ipynb`: notebook revisado para portfólio
- `requirements.txt`: dependências do projeto
- `inputs/`: exemplos de entrada anonimizada
- `outputs/`: resultados gerados localmente

## Observações
Este repositório não inclui a planilha original de entrada, para evitar exposição de dados internos.

## Próximos passos
- criar exemplo anonimizado de input
- adicionar gráficos-resumo dos resultados
- incluir seção final com aprendizados de negócio e técnicos
