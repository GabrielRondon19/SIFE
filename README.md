# SIFE – Sistema Integrado de Formulação e Escoamento

Repositório oficial do código-fonte desenvolvido para o Trabalho de Conclusão de Curso (TCC) em **Engenharia de Alimentos** pelo **Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP – Câmpus Matão)**.

**Autor:** Gabriel Rondon Alves  
**Ano:** 2026

## Sobre o Projeto

O **SIFE** é uma ferramenta computacional genérica desenvolvida em Python para auxiliar na tomada de decisão na indústria de alimentos, aplicável a diferentes matrizes líquidas e pastosas (fluidos newtonianos e não newtonianos, validado no estudo de caso com FCOJ). O sistema integra duas etapas principais:

1. **Formulação (Balanço de Massa Matricial):** resolução de sistema linear ($Ax = b$) para padronização de lotes de acordo com os alvos de sólidos solúveis (°Brix), acidez titulável (%) e restrição de participação mínima da base principal.
2. **Simulação Fluidodinâmica:** cálculo do Número de Reynolds, identificação do regime de escoamento (laminar, transição ou turbulento, incluindo fluidos não newtonianos pelo modelo de Herschel-Bulkley), cálculo de perda de carga e determinação da Altura Manométrica Total calibrada com fator de escorregamento (*wall-slip*).

## Arquivos Disponíveis

* `SIFE_Sistema_Integrado_de_Formulação_e_Escoamento.ipynb` — Notebook interativo pronto para execução no Google Colab ou Jupyter Notebook.
* `sife_sistema_integrado_de_formulação_e_escoamento.py` — Script em linguagem Python.

## Como Executar

* **Via Google Colab (recomendado):** faça o download do arquivo `.ipynb`, abra o [Google Colab](https://colab.research.google.com/), importe o notebook e execute as células sequencialmente.
* **Localmente:** execute o arquivo `.py` em um ambiente Python 3 com a biblioteca `numpy` instalada.
