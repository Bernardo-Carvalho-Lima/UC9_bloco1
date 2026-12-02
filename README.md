# UC9 - Bloco 1 | Projeto para VS Code

Projeto com os exercícios do arquivo `UC9_Bloco1_ATIVIDADE_ALUNO.html`.

## Como executar
1. Abra esta pasta no VS Code.
2. Abra o terminal integrado.
3. (Opcional, recomendado) Crie um ambiente virtual:
   - Windows: `py -m venv .venv`
   - Ative: `.venv\\Scripts\\activate`
4. Instale as bibliotecas: `pip install -r requirements.txt`
5. Execute: `python main.py`

O programa recria as bases do enunciado com `seed=42`, realiza os joins,
verifica duplicidades, compara as amostras e salva tabelas, resumo e gráfico.

## Estrutura
- `main.py`: código completo.
- `dados/`: bases originais em CSV, geradas ao executar.
- `resultados/`: tabelas de joins, médias, gráfico e resumo, gerados ao executar.
- `TEMPLATE_MISSAO_6_ETAPAS.md`: sugestão de atualização da Missão UC9.

Os dados são sintéticos e servem apenas para a atividade.
