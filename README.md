# Power BI + IA: Do Zero ao Dashboard Inteligente

Repositório de apoio do curso **Power BI + IA: Do Zero ao Dashboard Inteligente**

Aqui estão os **datasets**, as **fórmulas DAX**, os **scripts Power Query (M)**, os **elementos visuais** (temas e fundos) e as **notas de aula** usados nos projetos práticos. O curso é 100% prático: cada projeto parte de uma base real e termina com um dashboard pronto.

🎓 **Acesse o curso completo:** [Power BI + IA: Do Zero ao Dashboard Inteligente na TR1BUS](https://tr1bus.com/produto/tecnologia-da-informacao-ti/curso-de-power-bi-ia-do-zero-ao-dashboard-inteligente)

---

## 📁 Estrutura do repositório

```
Power_BI_IA_Do_Zero_Ao_Dashboard_Inteligente/
├── DAX/                 → medidas DAX usadas nas aulas (uma fórmula por arquivo)
├── Datasets/            → bases de dados de cada projeto prático
│   ├── Projeto_1_Star_Wars/
│   ├── Projeto_2_Censo_Educacao_Superior/
│   ├── Projeto_3_PIX/
│   └── Projeto_4_IMDB/
├── Elementos Visuais/   → temas (.json) e imagens de fundo para os relatórios
├── Notas de Aula/       → slides do curso com as fórmulas
├── Power-Query-M/       → scripts M de tratamento de dados (um script por arquivo)
└── README.md
```

---

## 🚀 Projetos práticos

| # | Projeto | Dados | Formato | O que se pratica |
|---|---------|-------|---------|------------------|
| 1 | **Star Wars** | 16 tabelas do universo Star Wars: personagens, espécies, planetas, naves, veículos, armas, filmes, citações etc. | `.parquet` + `.csv` | Importação de pasta do GitHub, consolidação de tabelas, tradução de rótulos e conteúdo, tipos de dados, agrupamentos, medidas de contagem e tema personalizado |
| 2 | **Censo da Educação Superior** | Microdados do INEP, 2020 a 2024, com dicionário de dados | `.parquet` + `.xlsx` | Grandes volumes, decodificação de variáveis com dicionário, calendário anual, variação YoY |
| 3 | **Estatísticas do PIX** | API pública do Banco Central (Plataforma Olinda) | API JSON (sem arquivo estático) | Conexão Web/API, função parametrizada, consolidação de vários meses, calendário, top N |
| 4 | **IMDb** | Filmes com notas do IMDb, TMDb e OMDb | `.json` | JSON aninhado, mesclagem de consultas, médias ponderadas, formatação condicional e metas |

> O Projeto 3 não tem arquivos de dados no repositório: os dados vêm direto da API do Banco Central na hora da construção. Veja as instruções em [`Datasets/Projeto_3_PIX`](Datasets/Projeto_3_PIX).

---

## 🧮 Fórmulas DAX

A pasta [`DAX`](DAX) reúne as medidas usadas ao longo do curso, organizadas por tema:

- **Agregações e KPIs:** `Total_Vendas_Soma`, `Qtde_Pedidos_Contagem`, `Ticket_Medio`, `Percentual_Do_Total`
- **Inteligência de tempo:** `Vendas_YTD`, `Vendas_Ano_Anterior`, `Variacao_YoY`, `Calculo_YoY_MoM`, `Qtde_Matriculados_2010_2024_YoY`
- **Ranking e classificação:** `Rank_Vendedor`, `Classificacao_Cliente_Switch`
- **Projeto Censo:** `Cálculo do N° IES Por Ano`, `Mascara_Fluxo_Matriculas_Acumuladas`
- **Projeto PIX:** `Cálculo_MN_Top_Volume_PIX`, `Cálculo_Ticket_Médio_Transações`
- **Projeto IMDb:** `Filme_Maior_Bilheteria`, `Filme_Maior_Nota`, `Filme_Maior_Orcamento`, `Metascore_*` (máximo, médio, mínimo, meta e cor), `Nota_Média_OMDb`, `Nota_Média_Ponderada_IMDB`

## 🔧 Scripts Power Query (M)

A pasta [`Power-Query-M`](Power-Query-M) traz os scripts de tratamento. Para usar, copie o conteúdo e cole em **Página Inicial › Editor Avançado**:

- **Fundamentos:** `Alterar_Tipo_Dado`, `Renomear_Coluna`, `Remover_Colunas`, `Filtrar_Linhas`, `Coluna_Condicional`, `Agrupar_Somar`, `Mesclar_Consultas_Procv`
- **Calendários:** `Gerar_Calendario_Completo`, `Gerar_Calendario_Censup_Anual`, `Gerar_Calendário_PIX`
- **Fontes externas:** `Importar_Pasta_GitHub_Star_Wars`, `Dim_Municipio_API_IBGE`
- **Projetos:** `Traducao_Rotulos_Fato_Personagens_SW`, `Filmes_OMDb_Tratado`, `Nota_Media_OMDb`, `Organizar_Gêneros_Filmes_Col_Extra`

---

## 🎨 Elementos visuais

A pasta [`Elementos Visuais`](Elementos%20Visuais) tem o tema e os fundos do projeto Star Wars:

- `tema_star_wars_powerbi.json`: paleta preta e amarela. Importe em **Exibir › Temas › Procurar temas**.
- `FUNDO_SW.jpg`: fundo da capa.
- `Fundo_estrelado_sem_titulo.png`: fundo das páginas de análise (1920×1080).

Os outros projetos trazem tema e fundos dentro da própria pasta em `Datasets/`, como `tema_INEP_PowerBI.json` e `Tema_IMDb_PowerBI.json`.

---

## ▶️ Como usar

1. **Baixar tudo:** clique em **Code › Download ZIP**.
2. **Baixar um arquivo:** abra o arquivo e clique em **Download raw file**.
3. **Conectar direto do GitHub, sem baixar:** use o script [`Importar_Pasta_GitHub_Star_Wars`](Power-Query-M/Importar_Pasta_GitHub_Star_Wars) como modelo.
4. No Power BI Desktop, vá em **Obter Dados** e escolha o formato (Parquet, CSV, JSON ou Web).
5. Siga as transformações da aula com as fórmulas das pastas `DAX` e `Power-Query-M`.

**Requisitos:** Power BI Desktop atualizado (o conector Parquet é nativo nas versões recentes).

---

## 📚 Fontes dos dados

- **Censo da Educação Superior:** microdados públicos do INEP.
- **Estatísticas do PIX:** dados abertos do Banco Central do Brasil (Plataforma Olinda).
- **IMDb:** dados coletados das APIs/bases IMDb, TMDb e OMDb.
- **Star Wars:** base de exemplo montada para fins educacionais.

> Star Wars e os elementos relacionados são marcas da Lucasfilm Ltd. IMDb, Rotten Tomatoes, PIX e INEP pertencem a seus respectivos titulares. As marcas e logos aparecem aqui apenas para fins didáticos, sem relação comercial.

---

## 👤 Autor

**Prof. George Lucas Máximo Ferreira**. Economista, cientista de dados e educador.
Proativa Educação Corporativa · Maringá/PR

- Curso na TR1BUS: [Power BI + IA: Do Zero ao Dashboard Inteligente](https://tr1bus.com/produto/tecnologia-da-informacao-ti/curso-de-power-bi-ia-do-zero-ao-dashboard-inteligente)
- Instagram: [@proativa.educacao](https://www.instagram.com/proativa.educacao/)
- GitHub: [@glmaximo](https://github.com/glmaximo)
- Currículo Lattes: [lattes.cnpq.br/7384837321788311](http://lattes.cnpq.br/7384837321788311)

---

## ⚖️ Uso

Material de apoio para alunos do curso. Os datasets e fórmulas podem ser usados para estudo e prática. A reprodução ou redistribuição do conteúdo do curso (aulas, slides e roteiros) depende de autorização da Proativa Educação Corporativa.
