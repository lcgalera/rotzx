# Registro de decisões

Formato: data · decisão · motivo · quando revisar.

### D1 · 02/11/2026 · Python monolítico (FastAPI + HTML/JS), sem Next.js por enquanto
**Motivo:** um único ecossistema para quem não é desenvolvedor e tem 2–3 h/semana; o Node nem está instalado; nenhum passo de build.
**Revisar quando:** houver login, páginas públicas que precisem de SEO ou mais alguém desenvolvendo.

### D2 · 02/11/2026 · SQLite + arquivos brutos imutáveis
**Motivo:** zero instalação, um arquivo só e volume pequeno (dezenas de milhares de linhas).
**Revisar quando:** análises ficarem lentas (→ DuckDB) ou houver vários usuários (→ PostgreSQL).

### D3 · 02/11/2026 · Cada coleta que muda os dados vira uma versão (vintage)
**Motivo:** rastrear revisões (PIB, PNAD) e permitir, no MacroForecast, backtests com o dado disponível em cada data.
**Custo:** a série inteira é duplicada a cada versão; aceitável no volume atual.

### D4 · 02/11/2026 · Base do produto em fontes públicas primárias; Macrodados para uso pessoal
**Motivo:** a licença de uso via CORECON-SP não foi confirmada; redistribuição presumida como proibida até haver confirmação por escrito.
**Implementação:** séries importadas recebem `uso = pessoal`, ficam em `data/catalogo_local.json` (fora do catálogo público), são sinalizadas na interface e não oferecem download.

### D5 · 02/11/2026 · Sem gráfico de eixo duplo
**Motivo:** dois eixos Y induzem a leituras de correlação arbitrárias (a escala escolhida cria a "relação"). A comparação usa dois gráficos com o tempo sincronizado.

### D6 · 02/11/2026 · Brasil x Mundo rebaixado a "estudos"
**Motivo:** baixa diferenciação diante de OWID, Banco Mundial e FMI DataMapper.

### D7 · 02/11/2026 · Câmbio e Selic mensal começam em jul/1994
**Motivo:** antes do Plano Real a unidade monetária era outra; misturar os dois períodos numa série gera leituras erradas.

### D8 · 02/11/2026 · Inadimplência valida o IPFF, não o compõe
**Motivo:** se a inadimplência fosse componente, a validação seria circular.

### D9 · 02/11/2026 · Modelos de previsão com especificação fixa, definida antes do backtest
**Motivo:** escolher a ordem do SARIMA olhando o erro do backtest seria sobreajuste disfarçado. Mudanças de especificação entram como modelo novo, com nome novo, e não substituem o antigo no registro.

### D10 · 02/11/2026 · Registro de previsões imutável no próprio banco (gatilhos SQLite)
**Motivo:** a credibilidade do placar depende de ser impossível corrigir uma previsão depois. Para a mesma (modelo, origem, alvo), vale a primeira.

### D11 · 02/11/2026 · Focus comparado com a última pesquisa até o dia 15 do mês seguinte à origem
**Motivo:** nessa data o IPCA da origem já foi divulgado, então os dois lados conhecem y(o). O Focus ainda tem vantagem (IPCA-15 e outros dados), o que o torna um benchmark exigente.

### D12 · 02/11/2026 · Identidade visual editorial-financeira
Source Serif 4 nos títulos, IBM Plex Sans/Mono nos dados, filetes em vez de cartões, cor reservada para as séries e textos de status em versalete no lugar de pílulas e emojis. Categóricas fixas por modelo: SARIMA azul, Focus laranja, sazonal ingênuo verde-água, ingênuo amarelo; observado em tinta.

### D13 · 02/11/2026 · Macrodados: importação manual, sempre "uso pessoal", sem automação da área logada
**Motivo:** os Termos de uso da Macrodados proíbem cópia, redistribuição e republicação "sob qualquer forma". A autorização do Lucas cobre o lado dele, não o contrato com a Macrodados. Não há API; um robô percorrendo a área logada seria a cópia em massa que os termos vedam.
**Consequência:** a Macrodados alimenta análises pessoais e o Radar Setorial privado. Qualquer produto público usa fontes abertas ou exige autorização escrita da Macrodados.

### D14 · 02/11/2026 · Indicadores antecedentes avaliados fora da amostra, em tempo pseudo-real, com correção para múltiplos testes
**Motivo:** correlações entre séries persistentes enganam, e testar 10 indicadores × 3 horizontes gera falsos positivos. O critério é melhorar a previsão em relação ao histórico do próprio setor (Clark-West + Holm), usando só o que estaria publicado em cada data. Candidatos, transformações e defasagens de divulgação ficam declarados no código antes de rodar; novas hipóteses entram como novos candidatos, sem apagar os anteriores.

### D15 · 02/11/2026 · Hipóteses em rodadas; "ganho" exige significância e redução robusta do erro
**Motivo:** hipóteses formuladas depois de ver resultados (rodada 2) são condicionadas aos dados, então ficam numa família de Holm própria e marcadas na interface. O teste de Clark-West pode rejeitar mesmo quando o erro não cai, porque detecta conteúdo preditivo populacional, não o ganho em amostra finita. Por isso a melhora exige três coisas: teste significativo, RMSE menor no total e RMSE menor sem a pandemia.

### D16 · 02/11/2026 · Achado setorial só vale se replicar em outra série
**Motivo:** um resultado pode ser específico da série escolhida. A análise ficou parametrizada por série-alvo (`SETORES` em `leading.py`), e as mesmas hipóteses são aplicadas sem ajuste a séries novas (replicação). O resultado se reporta como "repete em k de n séries", não como regra geral.

### D17 · 02/11/2026 · Força do sinal graduada pelo número de medidas robustas e conferida em fontes independentes
**Motivo:** "repete em k de n séries" mistura sinais fortes e fracos. A interface agora classifica o sinal como forte (4 ou mais das 6 medidas de juros), fraco (1 a 3) ou ausente. Quando duas fontes discordam, uma terceira fonte pública (IBGE/PIM-PF) entra para desempatar antes de qualquer conclusão.

### D18 · 03/11/2026 · Previsão setorial com a medida de juros da rodada 1 e faixas empíricas
**Motivo:** usar a melhor medida da rodada 2 seria escolher o modelo pelo resultado. A faixa vem dos erros fora da amostra já realizados em cada origem, e não de uma fórmula do modelo, porque as faixas paramétricas do SARIMA se mostraram estreitas demais (68% para uma meta de 80%). A calibração das faixas é medida e mostrada na interface.

### D19 · 03/11/2026 · Metadado só é "conferido" com fonte oficial citada e evidência arquivada
**Motivo:** um rótulo escrito de memória pode estar errado. Isso aconteceu: o "(2002=100)" do IBC-Br e o "atraso acima de 90 dias" da inadimplência não constam dos rótulos oficiais. Uma série só sai de "a conferir" com `nome_oficial` e `fonte_metadados` no catálogo e a resposta da fonte guardada em `data/raw/bcb_metadados/`. Um teste garante isso para o BCB.

### D20 · 03/11/2026 · Versão pública: build estático só com dados abertos, com análises refeitas e verificação anti-vazamento
**Motivo:** a Macrodados ainda não respondeu sobre dados derivados e uso comercial (D13), então nada que dependa dela pode ser publicado, nem números calculados a partir dela. Por isso o build:
- usa só séries com uso "publico";
- refaz as análises com candidatos públicos (até a correção para múltiplos testes muda com a família);
- termina com uma varredura que procura ids, códigos, nomes e sequências de valores (inclusive derivados) das séries pessoais.

Site estático em vez de servidor: hospedagem gratuita e sem manutenção. A interface é a mesma, num modo que lê arquivos JSON.

### D21 · 03/11/2026 · Faixa do SARIMA empírica (erros dos últimos 60 meses, por horizonte), versionada por linha
**Motivo:** a faixa da fórmula supõe erro de tamanho constante e cobriu 64–73% para uma meta de 80%. A versão empírica com todos os erros desde 2008 também falhou (63–71%), porque o erro mudou de patamar. A janela foi escolhida entre três variantes declaradas antes, olhando só 2016–2020. Em 2021–2026, fora da escolha, cobriu 75–83%.
**Por que não um modelo novo (D9):** a previsão pontual não muda, só a faixa. Por isso o método da faixa fica registrado em cada linha (`metodo_faixa`). As linhas antigas, sem a coluna, leem "parametrica", que é o que elas são, e nenhuma previsão registrada foi alterada.
**Limite conhecido:** quando a incerteza sobe de repente, como em 2016–2020, nenhuma janela de erros passados acompanha. A cobertura ao vivo é acompanhada no placar, separada por método.

### D22 · 03/11/2026 · Registro setorial: especificação com identificador e hash, público por padrão
**Motivo:** "fixada antes" precisa ser verificável. A especificação é um objeto (`setorial.SPEC`) com identificador (`setorial_v1`), e um teste falha se ela mudar sem um identificador novo. O registro automático só cobre séries abertas (IBGE 3.27), para poder ser publicado e entrar na automação. CNI e ABIMAQ continuam possíveis localmente (`--pessoal`), mas não saem do computador do Lucas (D13).

### D23 · 03/11/2026 · Rotina mensal no GitHub Actions, com repositório público e registro em CSV só de acréscimos
**Escolha do Lucas:** GitHub Actions num repositório público, para que o histórico seja prova pública.
**Como:**
- O Actions monta um banco novo a cada execução: importa `registro/*.csv`, baixa só dados abertos, registra as previsões do mês, acrescenta as linhas novas aos CSV e roda `registro-verificar --contra HEAD`, que falha se qualquer linha antiga mudar. Em seguida faz o commit de `registro/` e publica o site no GitHub Pages.
- A identidade de cada previsão é a chave natural (modelo, série, origem, alvo), e cada linha guarda o SHA-256 dos dados usados (`coletas.csv` lista cada versão).
- As versões das bibliotecas ficam fixas, e o Python é o mesmo do Mac (3.9).

**O que fica fora do repositório (`.gitignore`):** `privado/` (configuração dos setores CNI/ABIMAQ, manifesto e scripts da Macrodados), `docs/DIARIO.md` (tem resultados calculados com dados da Macrodados), `data/` e `site/`. Dois testes falham se algum arquivo versionado estiver nessas pastas ou contiver um código do catálogo da Macrodados.

**Consequências para o uso local:**
- O registro público oficial é o do repositório.
- No Mac, `prever-setor --pessoal` registra só CNI/ABIMAQ.
- Para ver as previsões oficiais no Mac, rodar `git pull` e `rotzx registro-importar`.
- O `prever` local continua possível, mas um registro feito antes do Actions aparece como divergência em `registro-verificar`.

### D24 · 03/11/2026 · Página do setor elétrico em linguagem simples, com todo número calculado dos dados
**Motivo:** a página pública é a porta de entrada e muda todo mês. Frases fixas envelheceriam ou contradiriam os dados. Por isso a conclusão, as margens, os ciclos de alta da Selic (do primeiro aumento ao último antes de um corte), o resultado do teste e a lista do que "não ajudou" são todos calculados na hora, a partir das séries abertas, da análise pública e do registro.
- **Linguagem:** sem jargão no corpo do texto. Os termos técnicos (RMSE, Clark-West, Holm) ficam numa seção recolhível "Para quem quer o método".
- **Ressalvas na própria página:** associação preditiva não é causalidade, não é recomendação financeira, e a margem de 80% vem acompanhada da cobertura real quando ela fica abaixo de 75%.
- **Gráficos:** dois gráficos com o tempo sincronizado, em vez de eixo duplo (D5).

### D25 · 04/11/2026 · Nome do produto passa a ser rotzx (sempre em minúsculas)
**Escolha do Lucas:** a marca EconAtlas é substituída por **rotzx** em toda a interface, títulos, textos, documentação e metadados (título da página, marca no cabeçalho, rodapé, título da API FastAPI, User-Agent das coletas, docstrings e cabeçalhos de arquivos).
**O que não muda nesta etapa (de propósito, para não quebrar nada):** o nome do repositório (`lcgalera/econatlas`) e o endereço do site público (`lcgalera.github.io/econatlas`), o pacote Python `econatlas/`, os comandos `python -m econatlas …`, a variável `window.ECONATLAS_STATIC`, a chave `econatlas-theme` do `localStorage` (mudar faria quem já usa o site perder o tema escolhido), o marcador `.econatlas-publico` do build e os arquivos `econatlas.sqlite`/`econatlas_publico.sqlite`. São identificadores internos ou endereços, não marca.
**Onde o identificador antigo ainda aparece na tela:** só nas instruções de linha de comando dos estados vazios (por exemplo, "rode `python -m econatlas prever`"), porque esse é o comando real. O link do rodapé da página do setor elétrico passou a dizer "repositório público no GitHub" em vez de exibir o endereço.
**A avaliar separadamente:** renomear repositório, URL do site, pacote e comandos (exige redirecionamento do GitHub Pages, ajuste do workflow, dos imports dos testes e da documentação de uso no Mac).

### D26 · 04/11/2026 · Frases de comparação de erro dizem sempre a direção
**Motivo:** a página da indústria de materiais elétricos calculava `|razão − 1|` e escrevia sempre "errou X% menos". Uma razão de RMSE de 1,05 viraria "errou 5% menos".
**Regra:** razão = RMSE do modelo ÷ RMSE da referência. Razão < 1 = "errou menos"; razão > 1 = "errou mais"; |razão − 1| < 0,5% = "praticamente o mesmo erro". O limiar de 0,5% é o arredondamento abaixo do qual a frase com 0 casas mostraria 0%.
**Como:** as frases ficam em `web/texto.js`, sem DOM, testadas no Node (`tests/test_texto_js.py`; o teste é pulado onde não há Node, como no Mac, e roda no GitHub Actions). A frase de conclusão também muda: se o erro não diminuiu em algum horizonte, a página diz isso em vez de falar em "melhora".

### D27 · 04/11/2026 · Comunicação sem exagero: registro, backtest e nome da série
- **Registro:** "imutável" e "ninguém consegue mudar" saem da interface. O banco recusa alterações, o verificador falha se uma linha antiga mudar e o git mostra quando cada linha entrou: isso é **auditabilidade**. Quem controla o repositório ainda poderia reescrever o histórico. Os gatilhos do SQLite e as docstrings continuam a usar "imutável" no sentido técnico (o banco recusa UPDATE/DELETE).
- **Backtest:** o texto principal deixa de dizer "só os dados que existiam naquela data". Diz "só os dados até aquela data, na versão revisada de hoje", que é o que o método faz (D3: não há vintages anteriores a nov/2026).
- **Nome da série:** a série do IBGE (PIM-PF, seção 3.27 = CNAE 27) passa a ser chamada de "indústria de (máquinas e) materiais elétricos", não "setor elétrico". Ela inclui de transformadores e cabos a lâmpadas e eletrodomésticos, e não mede investimento em transmissão ou distribuição nem compras de concessionárias. A rota `#/setor-eletrico` e os identificadores internos (`eletrico_pim`, `pim_eletricos`) não mudam.

### D28 · 04/11/2026 · Radar de oportunidades começa pela exploração da fonte, não pelo classificador
**Motivo:** o plano do rotzx Intelligence (radar de projetos de transmissão para fornecedores) depende de o SIGET trazer chave estável, estágio, datas e equipamentos por módulo. Nada disso foi verificado.
**Como:** `rotzx fonte-explorar` usa a API padrão do CKAN do portal da ANEEL, baixa os recursos tabulares com SHA-256 para `data/fontes/` (fora do git) e gera um relatório de campos para avaliação humana. Não é coletor de produção e não interpreta nada.
**Critério de decisão** fixado antes de ver os dados em `docs/03-fonte-siget.md` §4. Classificador, score e interface só depois dessa decisão.
**Licença:** nenhum dado da ANEEL entra no build público até a licença do conjunto estar registrada.

### D29 · 04/11/2026 · Relatório antes da interface; conversas com compradores antes do pipeline
**Motivo:** a pesquisa de mercado (`docs/04-mercado-e-posicionamento.md`) mostra que a lista de projetos de transmissão é pública, pequena e coberta pela imprensa e por bases de obras. O valor possível está na leitura técnica (módulo → equipamento), nas mudanças e no cruzamento com o catálogo, e nada disso foi validado com comprador.
**Decisão:** (1) começar as conversas de descoberta já (roteiro em `docs/05-validacao-com-compradores.md`, registros em `privado/`); (2) a primeira entrega comercial é um relatório gerado pelo pipeline e revisado à mão; (3) a interface de oportunidades só começa depois de piloto; (4) a distribuição entra nas conversas como nicho concorrente.
**Navegação:** o Radar Setorial passa a ser o primeiro item do menu e aparece como ativo; Brasil x Mundo sai do menu e da home (D6), mas a rota continua existindo.
**Revisar quando:** houver resultado das 5 conversas ou do perfil do SIGET.

### D30 · 04/11/2026 · SIGET validado: seguir com a fonte; autorizações (REA/DSP) como foco inicial
**Resultado** (`docs/03-fonte-siget.md`): chaves estáveis com 100% de ligação entre as tabelas, situação preenchida, 754 empreendimentos em andamento (652 com módulo de equipamento), concessionária com CNPJ, datas do ato legal e UF. Licença ODbL, atualização diária. Os três critérios fixados antes de ver os dados foram atendidos.
**Descoberta:** 616 dos 754 empreendimentos em andamento são autorizações (reforços e melhorias por resolução ou despacho em concessões existentes), com link do ato. Elas quase não saem na imprensa e descrevem a troca ou instalação de equipamento de forma concreta. É o melhor candidato a diferencial do radar, e vale testar nas conversas com compradores.
**Limites que o produto precisa mostrar:** as datas são as do ato legal, não a previsão da transmissora; potência e quantidade de disjuntores têm preenchimento parcial; `DscSituacaoModulo` está com defeito na fonte; campos fora do dicionário não são usados; lotes de leilão ainda não assinados não aparecem.
**Como:** `rotzx siget-amostra` (`providers/aneel_siget.py`) monta a visão por empreendimento só com o que a fonte afirma e uma amostra reproduzível de 20 casos, que a avaliação humana classifica com o critério de `docs/03` §5.
**Licença:** a ODbL permite republicar com atribuição ("Contém dados da ANEEL…") e exige a mesma licença na base derivada. A amostra no `docs/03` já leva a atribuição.

### D31 · 04/11/2026 · Avaliação aleatória: 80% de precisão (IC 58–92%) — regras da Fase 3 definidas, meta não demonstrada
**Resultado:** 16 de 20 relevantes numa amostra aleatória (semente 20261104) dos 612 elegíveis; 3 das 4 falhas vieram da janela de 6 meses e 1 de "revitalização" sem equipamento novo. Com n = 20, o intervalo de 95% vai de 58% a 92%: a meta de 80% não está demonstrada.
**Decisões:** (1) a janela passa a fazer parte da elegibilidade, com prazo por categoria a validar com compradores; (2) o classificador lê a descrição (verbos de troca e instalação) e não só o tipo de obra; (3) os 40 casos avaliados ficam em `avaliacoes/siget_relevancia.csv` como conjunto de teste, e as regras novas são medidas numa amostra nova.
**Revisar quando:** houver 60 casos avaliados ou a primeira avaliação feita por comprador.

### D32 · 04/11/2026 · Motor de oportunidades determinístico: evidência por regra, score separado do nível de evidência
**Como:** `rotzx/intelligence/` gera evidências por empreendimento e categoria (regras R1–R5: campo de módulo novo, texto com verbo de fornecimento, quantidades de manobra, inferência de bay e de linha), filtra pela elegibilidade (em andamento, concessionária, janela, tensão) e calcula o score 40/25/20/15 com os componentes e a explicação em cada linha. Só inferência tem teto de 60; pendência na descrição limita o estágio. Detalhes em `docs/06-motor-de-oportunidades.md`.
**Catálogo e perfis:** `catalog/product_categories.json` é versionado (`categorias_v1`). O perfil de demonstração fica em `catalog/perfil_demo.json`; perfis de clientes reais ficam em `privado/perfis/`, fora do git e do site.
**Normalização:** o CNPJ da fonte perde os zeros à esquerda; ele é completado até 14 dígitos e formatado. Essa é a única transformação de valor da fonte.
**Limite reconhecido:** com perfil amplo, o score satura (mediana 92). Ele separa o confirmado do inferido e o que está perto da janela, não os bons casos entre si.
**Verificação:** concordância de 39/40 com as avaliações humanas, que porém inspiraram as regras. A precisão fora da amostra ainda precisa de uma amostra nova.
**Sem IA:** nada aqui depende de modelo de linguagem.

### D33 · 04/11/2026 · Histórico do SIGET em CSV no git, com coleta semanal pelo GitHub Actions
**Motivo:** o valor recorrente do radar é dizer o que mudou (empreendimento novo, data adiada, obra nova). Isso exige histórico, e o histórico precisa sobreviver a containers temporários e a máquinas diferentes.
**Como:** `intelligence/historico.py` grava uma versão por empreendimento a cada coleta que trouxe arquivos diferentes e os eventos de mudança (só acréscimos, com gatilhos). `historico/*.csv` guarda coletas e eventos (só acréscimos, com verificação na exportação) e o estado da última coleta. O workflow `radar-siget.yml` roda toda segunda-feira: importa, coleta, exporta, gera o relatório como artefato e faz o commit de `historico/`.
**Coleta seletiva:** só os 7 arquivos usados, e só quando a data de modificação declarada pelo portal mudou.
**Licença:** dados da ANEEL sob ODbL, com atribuição em `historico/LEIAME.md`; a base derivada fica sob a mesma licença.
**Limite:** em 04/11/2026 só existe a linha de base; a detecção de mudanças ainda não foi exercitada com dados reais.
**Revisar quando:** o tamanho de `historico/` passar de alguns MB (o estado tem ~0,7 MB) ou houver clientes com perfis próprios, que precisarão de relatórios privados, fora do Actions público.

### D34 · 04/11/2026 · Contexto econômico no relatório, fora do score
**Como:** `intelligence/contexto.py` + `catalog/contexto_radar.json`. O relatório ganha a seção "Contexto de mercado", com o pipeline do próprio SIGET (contagens por ano), nove indicadores públicos do BCB e do IBGE (cada um com canal possível e limite, escritos antes de ver os valores) e a última previsão setorial registrada, com o aviso sobre a margem. O comando `contexto-atualizar` baixa só as séries usadas e entrou no workflow semanal.
**Por que fora do score:** a relação entre esses indicadores e uma compra específica não foi medida. Ordenar oportunidades por eles seria associação frágil.
**Elo concreto encontrado:** a receita de 370 dos 411 contratos de transmissão é reajustada pelo IPCA (e a de 41 pelo IGP-M), segundo o SIGET.
**Achado da fonte:** nenhum contrato assinado em 2025. O relatório mostra o zero em vez de esconder o ano.

### D35 · 04/11/2026 · Repositório, site, pacote e comandos passam a se chamar rotzx (revisa D25)
**Escolha do Lucas:** o repositório foi renomeado para `lcgalera/rotzx`; com isso, o site passa a ser `lcgalera.github.io/rotzx` e o pacote, os comandos, os links e os identificadores internos também mudam (`rotzx/`, `python -m rotzx`, `ROTZX_STATIC`, `rotzx_publico.sqlite`, `.rotzx-publico`, `rotzx-theme`).
**Compatibilidade:** `econatlas/` virou um pacote de redirecionamento (`python -m econatlas …` e `import econatlas…` funcionam, com aviso); o banco `data/econatlas.sqlite` é renomeado no primeiro uso; o tema salvo com a chave antiga continua sendo lido; uma pasta `site/` gerada com o marcador antigo pode ser regerada.
**O que não muda:** o registro de previsões, o histórico do SIGET e a versão do código registrada em cada previsão (`versao_codigo`). Nenhuma linha de `registro/` nem de `historico/` foi tocada. O texto de D25 fica como estava, como registro da decisão da época.
**Efeito externo:** o endereço antigo do site (`lcgalera.github.io/econatlas`) deixa de funcionar; o GitHub não redireciona sites do Pages. O repositório antigo redireciona.

### D36 · 04/11/2026 · Actions em Node 24, na menor versão de cada uma que já roda nele
**Motivo:** o GitHub avisou que o Node 20 foi descontinuado nas actions (`checkout@v4`, `setup-python@v5`, `upload-artifact@v4`).
**Versões** (conferidas no `action.yml` de cada tag): `checkout@v5`, `setup-python@v6`, `upload-artifact@v6`, `upload-pages-artifact@v5` (usa `upload-artifact@v7` por dentro) e `deploy-pages@v5`, todas em Node 24.
**Por que não a mais nova:** o `setup-python@v7` remove versões do Python fora de suporte, e o projeto usa a 3.9 (igual ao Mac, D23). A migração do Python é outra decisão.
**Efeito conhecido:** desde a v4, o `upload-pages-artifact` deixa de fora arquivos que começam com ponto (`.nojekyll`, `.rotzx-publico`). Nenhum deles faz falta no site publicado pelo Actions, que não passa pelo Jekyll.

### D37 · 04/11/2026 · Leilões de transmissão como sinal antecipado, com ligação lote → contrato conferida à mão
**Fonte:** a planilha oficial da Central de Conteúdos da ANEEL vai até o Leilão 04/2026 (30/10/2026); o conjunto do portal parou em 09/2024. O download automático da planilha é barrado por desafio anti-robô e não é contornado: a planilha é baixada à mão e importada com `rotzx leiloes-importar`. A tabela por lote fica em `historico/leiloes_transmissao.csv` (versionada, com atribuição).
**Ligação:** sem número de contrato nem código do ONS na planilha, cada lote recente foi ligado ao contrato do SIGET por nome, UF, vencedor e data, com evidência e status (`conferido`, `provavel`, `ambiguo`) em `catalog/leiloes_contratos.json`. Lotes nunca são unidos só por nome parecido.
**No relatório:** lotes arrematados nos últimos 24 meses sem contrato identificado, com categorias pela regra R6 (instalação nova confirma; continuidade fica como não verificado) e operação estimada (leilão + prazo). Os prazos até a assinatura (68 a 115 dias nos 19 lotes ligados) são medidos a partir do mapa.
**Achados:** o "nenhum contrato em 2025" do SIGET é efeito do calendário (leilão em 10/2025, contratos em 02/2026); duas fontes oficiais da ANEEL divergem na receita de dois lotes do Leilão 01/2023.

### D38 · 04/11/2026 · Nova direção em teste: "o mundo visto do Brasil", com globo interativo
**Escolha do Lucas:** um site para pessoas comuns em que cada país, clicado num globo, mostra a relação com o Brasil, a economia e as manchetes (economia, política, geopolítica e o que afeta o mundo). Monetização fica para depois.
**Por que esse recorte:** notícia internacional por país já existe em vários produtos. O diferencial possível é ligar a notícia ao efeito no Brasil com dado oficial (comércio, câmbio, juros), que é o que este projeto já sabe fazer. Começa com 20 países, não 195.
**Regras herdadas:** manchete só com título, veículo e link (sem copiar matérias); cada número com fonte; o que for interpretação aparece marcado.
**Estado:** protótipo de navegação em `prototipos/globo/`, sem dados reais. O radar do SIGET e os robôs continuam rodando como estão.

### D39 · 04/11/2026 · Globo com dados reais: Comex Stat, Banco Mundial e GDELT; FMI fora; manchetes coletadas no GitHub Actions
**Fontes:** comércio do Brasil com cada país (Comex Stat, último ano completo, 5 principais produtos SH4 de cada lado), indicadores do Banco Mundial (CC BY 4.0) e manchetes em português do GDELT (só título, veículo, data e link). O FMI barra acesso automatizado e ficou de fora.
**Regras:** o resumo de cada país só descreve números do Comex Stat; os produtos ficam numa tabela com o nome oficial completo (abreviar o SH4 enganava); manchete só entra se citar o país no título, comparando com acento (sem acento, "França" casaria com Franca, SP); categorias por palavras-chave, avisadas como automáticas.
**Operação:** o Comex Stat limita o ritmo (uma consulta a cada ~12 s; só o formato antigo de consulta por GET passou) e o GDELT bloqueou o IP compartilhado do ambiente de desenvolvimento. Por isso a coleta roda no workflow `globo.yml`: manchetes todo dia, comércio e economia todo dia 15.

### D40 · 04/11/2026 · Manchetes do globo: feeds RSS como fonte principal, GDELT como complemento
**Motivo:** o GDELT limitou o ambiente de desenvolvimento e também o GitHub Actions (429 e respostas em texto), e uma consulta em lote voltou vazia sem explicação. Uma fonte que falha assim não sustenta o produto.
**Como:** `rotzx/mundo/rss.py` lê feeds de mundo e economia de veículos em português (g1, Folha, BBC News Brasil, DW, Agência Brasil, CNN Brasil, RFI); cada manchete vai para os países que o título cita. O GDELT continua em lotes, quando responde. Cada coleta acumula com a anterior (7 dias por país; 2 dias em "Em alta no mundo", que reúne geopolítica e temas globais). Toda falha fica em `falhas` e quantos itens cada fonte trouxe fica em `diagnostico`.
**Regra mantida:** só título, veículo, data e link; o texto da matéria fica no site do veículo.

### D41 · 04/11/2026 · Globo publicado no site, com dados frescos lidos do repositório
**Como:** o build público copia `prototipos/globo/` para `site/globo/`, e o menu do site ganha o link "O mundo visto do Brasil". O globo vem com uma cópia dos dados do dia da publicação e, ao abrir, busca a versão mais nova em `raw.githubusercontent.com/lcgalera/rotzx/main/prototipos/globo/dados/`, que o workflow Globo atualiza todo dia. Se essa busca falhar, fica a cópia. Assim as manchetes ficam frescas sem republicar o site todo dia (a rotina mensal, que publica, roda nos dias 12 e 20).
**Segurança:** a varredura anti-vazamento do build passa a ler também arquivos `.js`; os dados do globo são só de fontes abertas.
**Operação:** a rotina mensal passa a fazer `git pull --rebase` antes do push, porque o workflow Globo também grava na `main`.

### D42 · 04/11/2026 · Relação de cada país com o Brasil por sinais medidos, não por veredito
**Pedido:** mostrar se a relação de cada país com o Brasil é positiva ou negativa, e também os conflitos de cada país com o resto do mundo.
**Decisão:** não há nota de "boa" ou "ruim", porque isso seria opinião apresentada como dado. O painel mostra três sinais, cada um com a fonte:
comércio (superávit ou déficit, Comex Stat), votos na ONU e disputas na OMC.
- **ONU** (`rotzx/mundo/onu.py`): índice de concordância de Lijphart nas votações nominais da Assembleia Geral (Voeten, Strezhnev e Bailey,
  Harvard Dataverse, CC0). Mostra o valor do último ano, a média de 5 anos (o índice muda com a pauta do ano, como avisam os autores) e a posição
  entre todos os países. O sinal diz em que terço da tabela o país está.
- **OMC** (`rotzx/mundo/omc.py`): a lista oficial de disputas do site da OMC, lida como texto, sem executar o JavaScript. Para países da UE, as
  disputas são da UE, e o painel avisa. O sinal conta as disputas com o Brasil abertas nos últimos 5 anos, e não as "em aberto", porque casos
  antigos muitas vezes ficam sem encerramento formal. A "visão externa" lista as disputas do país com outros países no mesmo período.
**Ficou de fora, por enquanto:**
- Blocos e alianças pelo Wikidata: a consulta trouxe o México como membro do Mercosul e deixou de fora a Holanda, na OTAN e na UE.
- Conflitos armados (UCDP, Uppsala): a API agora exige chave de acesso e o site de downloads continuou bloqueado na rede do ambiente.
**Operação:** `rotzx mundo-atualizar --so-relacoes`; a coleta mensal do workflow Globo já inclui as duas fontes. Se uma falhar, a falha fica em `falhas` e a outra segue.

### D43 · 04/11/2026 · Conflitos armados pela base de Uppsala (UCDP/PRIO)
**Fonte:** UCDP/PRIO Armed Conflict Dataset (Uppsala Conflict Data Program, CC BY 4.0), versão mais recente da página de downloads
(26.1, que cobre até 2025). A API da UCDP agora pede chave; o arquivo de download não pede.
**O que a base mede:** conflitos armados em que um dos lados é um governo e que deixaram 25 ou mais mortes em combate no ano. Para cada
um, informa os lados, quem apoia com tropas, o que está em disputa (território, governo ou os dois), o tipo (entre Estados, interno,
interno com tropas estrangeiras) e a intensidade (25 a 999, ou 1.000 ou mais mortes em combate no ano). Protestos, crises diplomáticas e
violência abaixo desse limite não entram, e o painel avisa isso.
**Como aparece:**
- No painel de cada país, os conflitos dos últimos 5 anos em que o país foi lado principal, apoiou com tropas ou que ocorreram no território
  dele, com os anos de participação do país.
- No "Mundo agora", a aba "Conflitos" lista os do último ano, os mais intensos primeiro.
**Cuidado de leitura:** a base registra como "apoio com tropas" também os países que mandam tropas para missões multinacionais, como as de paz
da ONU (o Brasil aparece assim na República Centro-Africana, ao lado de outros 38 países). Quando há mais de 5 países do mesmo lado, o painel
mostra quantos são e explica isso. Os nomes ficam como na base, em inglês.
**Códigos:** os países do protótipo foram ligados aos códigos Gleditsch & Ward da UCDP e conferidos contra os nomes "Government of …" da própria base.

### D44 · 04/11/2026 · Manchetes organizadas por assunto, dia e lugar
**Pedido:** as quatro formas sugeridas de organizar as notícias: por assunto, destaques no topo, linha do tempo e pelo mapa.
**Como:**
- **Assuntos mais cobertos (topo):** manchetes que dividem pelo menos duas palavras do título (fora as vazias e os nomes de países) viram um
  grupo. Os grupos cobertos por mais veículos diferentes sobem, até 4. O critério é o número de veículos, não uma opinião sobre importância.
  O grupo mostra as palavras em comum, para dar para conferir, e nada é resumido nem reescrito.
- **Linha do tempo:** o resto, por dia (Hoje, Ontem, data), com a hora de Brasília quando o feed informa o fuso. Sem fuso, a hora fica em branco.
- **Pelo mapa:** cada manchete é marcada com os países que o título cita, os 21 do protótipo e mais 34 frequentes no noticiário (`MENCOES`
  em `paises.py`, com os mesmos cuidados: acento e palavra inteira, sem termos ambíguos como "peru", "sírio" ou "libanês"). O globo pinta
  os países pelo número de manchetes da aba aberta (camada "Notícias"; a outra, "Países com dados", volta às cores de antes). Os botões
  "Onde" filtram a lista por país. Os países de `MENCOES` abrem um painel só com as manchetes que os citam.
- **Coleta:** a marcação roda junto com a de categorias, sobre todas as manchetes guardadas. Cada coleta guarda até 60 manchetes por país e
  100 em "Em alta no mundo" (antes, 30).

### D45 · 05/11/2026 · Notícias pausadas; o globo vira retrato histórico (portfólio)
**Pedido:** voltar o rotzx para projeto pessoal e portfólio. As notícias saem por ora (voltam no futuro como frente principal), e o globo passa
a mostrar a relação histórica e geopolítica de todos os países com o Brasil, sem coleta recorrente.
**Como:** `NOTICIAS = false` no topo do script do globo esconde abas, filtros, mapa de calor e blocos de manchetes, e o globo não busca mais
`noticias.json`. Os agendamentos do workflow Globo saíram (ficam comentados no arquivo, para reativar); a coleta passa a ser só à mão.
O código das notícias (`rss.py`, `gdelt.py`, marcação de países e assuntos) e os testes continuam no repositório.

### D46 · 05/11/2026 · Retrato histórico de todos os países com o Brasil, com seletor de ano
**Pedido:** portfólio com a relação histórica e geopolítica de todos os países com o Brasil, mais interativo, sem atualização recorrente.
**Tabela de países** (`rotzx/mundo/codigos.py` → `catalog/paises_mundo.csv`, versionada): 249 países com ISO numérico (id do mapa), ISO3,
nome em português de uso comum, códigos do Comex Stat, COW (ONU) e GW (UCDP). ISO e nomes oficiais vêm do pycountry (iso-codes do Debian).
O casamento por nome tem exceções escritas à mão e testadas: o "Congo" do Comex é a República do Congo; Dubai soma nos Emirados e Inglaterra
no Reino Unido; Alemanhas, Iêmens e Vietnã do Sul vão para os países de hoje (o painel avisa: fronteiras atuais).
**Coleta de uma vez** (`rotzx mundo-atualizar --historico` → `prototipos/globo/dados/historia.json|js`):
- comércio por país e ano de 1997 a 2025 numa consulta por fluxo (a API devolve `coAno`);
- produtos de todos os países num ano numa consulta (pares país × SH4), para 2000 e 2025;
- concordância na ONU de 1946 a 2024, com a mediana anual;
- conflitos por ano de 1946 a 2025: no território, como lado, com tropas;
- disputas na OMC com o Brasil;
- Banco Mundial para todos os países.
Ano sem dado fica nulo, nunca zero.
**Interface:**
- Embaixo do globo: indicador (Comércio, Saldo, Votos na ONU, Conflitos), ano de 1946 a 2025 e ▶. O globo pinta os países pelo indicador
  no ano e avisa quando o ano está fora da cobertura da fonte.
- À direita: ranking do ano, conflitos do ano e fontes.
- Painel de qualquer país, com gráficos (ECharts 5.5.0, a mesma versão do resto do site). Clicar num ponto muda o ano.
**Itamaraty:** o site responde com um desafio anti-robô (página de JavaScript), então não dá para ler nem conferir a página de cada país. O painel
leva ao índice oficial de relações bilaterais e diz para procurar o país lá; nenhuma "história" é escrita de cabeça.

### D47 · 06/11/2026 · Atlas "Como o Brasil se conecta ao mundo": o globo organizado pela relação comercial
**Pedido:** transformar o globo num atlas das relações e dependências comerciais do Brasil, guiado pela pergunta "de quem o Brasil depende
para vender e para comprar — e como isso mudou?". Diplomacia, conflitos e economia viram contexto.
**Dados:**
- A composição por produto passou a ter denominador exato. A consulta do Comex Stat traz todos os pares país × SH4 do ano, e para cada país
  em 2000, 2010 e 2025 ficam o total bilateral, o número de posições e os 10 maiores produtos.
- O explorador por produto (`produtos.json`) tem:
  - séries do Brasil por SH4 de 1997 a 2025, para 695 posições que passaram de US$ 50 milhões num ano;
  - 4 grupos somados sobre a distribuição completa: fertilizantes, petróleo e derivados, carnes, veículos e partes;
  - os 12 maiores parceiros de cada produto, mais o total do produto, em 2000, 2010 e 2025.
- Nomes curtos revisados para 79 posições (`rotzx/mundo/produtos_nomes.py`). O nome oficial e o código ficam sempre à mão. O código 9998 não
  tem descrição no Comex e aparece assim.
- A tabela de países ganhou o ISO de 2 letras (para as bandeiras) e o tipo (país ou território), com nomes ambíguos corrigidos ("Ilhas Virgens").
**Interface:** a página foi reescrita na mesma stack.
- Início com resumo do ano e perguntas que executam ações reais.
- Métricas do mapa (exportações, importações, corrente, participação, mudança em p.p.) com escalas fixas para todos os anos.
- Painel do país em três partes (relação comercial, produtos e concentração, contexto diplomático), com resumo por regras fixas.
- Explorar por produto e comparar dois parceiros.
- Bandeiras flag-icons 7.5.0 (MIT): bandeira atual, com substituto neutro quando não carrega.
- Estado na URL, com compatibilidade com `#China`.
- Lista funcional sem WebGL.
**Regras:**
- Dado ausente aparece como "sem registro", nunca como zero.
- Participações dizem o denominador. Há quatro, cada um com seu significado: destinos, origens, composição bilateral e fornecedores de um produto.
- Mudança de participação é dada em pontos percentuais, só com comércio registrado nos dois anos.
- Nenhuma nota de risco ou dependência: participação alta indica concentração, não vulnerabilidade.
**Limitações:**
- A composição por produto existe só em 2000, 2010 e 2025.
- O explorador guarda os 12 maiores parceiros de cada produto.
- Valores em dólares correntes, sem correção pela inflação.
- Países que não existem mais aparecem nas fronteiras atuais.
- Países pequenos ficam fora do mapa 1:110m, mas estão na lista e na busca.
**Notícias:** continuam pausadas. A interface delas está no histórico do git (`prototipos/globo/index.html` no commit `d193691`), e os
coletores em Python seguem no repositório.

### D48 · 06/11/2026 · Atlas: espaço de leitura, informação em dois níveis e continuidade da investigação
**Pedido:** refinar a experiência sem mudar o foco nem acrescentar funcionalidades. Mais espaço para as análises, menos detalhe técnico no meio da
leitura e uma pergunta seguida até o fim, sem perder o contexto.
**Espaço:**
- Na entrada, mapa e conteúdo dividem a tela. Nas análises (país, produto, comparação, ranking), o conteúdo ganha mais largura.
- "Ampliar análise" recolhe o mapa, e "Mostrar mapa" o devolve, sem perder nenhum filtro (`amplo=1` na URL). Gráficos e listas de produtos usam
  o espaço liberado.
- Uma barra de análise no fluxo da página mostra onde a pessoa está (ex.: Início › Fertilizantes › Importações › Rússia), o ano e o botão.
  Num ranking com o mapa recolhido, ela mostra também a métrica.
- No celular, a análise já abre com o mapa recolhido; a barra fica presa no topo.
**Dois níveis:**
- Sempre visíveis: nome legível, valor, participação com o que ela representa ("das compras brasileiras desse produto", "das vendas do Brasil a
  esse parceiro"), ano e fonte resumida.
- Sob demanda: "Detalhes" em cada produto (código SH4, descrição oficial, regra do grupo) e "Sobre este dado" em cada bloco (fórmula,
  denominador, cobertura, limitações).
- Avisos indispensáveis ficam visíveis: anos com distribuição por produto, "fora dos 12 maiores" não é zero, sem registro.
**Produto → país:**
- Clicar num fornecedor ou destino no explorador abre o país visto por aquele produto, fluxo e ano (`pais` + `prod` na URL). Mostra:
  - o valor;
  - a parte no total brasileiro do produto e a posição;
  - o peso do produto na relação bilateral;
  - os anos com distribuição por parceiro (2000, 2010, 2025, sem inventar série anual);
  - "Voltar aos fornecedores/destinos", que restaura filtros e a posição de leitura (guardada na sessão do navegador);
  - "Ver a relação comercial completa".
- A busca do topo sempre abre o painel geral, sem herdar o produto.
**Comparação:**
- Os dois parceiros ficam na URL (`a`, `b`; o antigo `vs` vira `b`). "Comparar com outro parceiro" mantém o país atual e deixa o segundo campo
  vazio, com instrução.
- Cada campo não oferece o país do outro. País repetido ou código inválido na URL vira um aviso recuperável.
- Destaque para as exportações (gráfico em US$, mesmo eixo) e para os produtos vendidos a cada um.
**Entrada:** três explorações em destaque, cada uma com título, uma frase calculada dos dados e uma ação:
- a China desde 2000: o painel ganha a tabela "2000 × 2025" em p.p. e os gráficos marcam os dois anos;
- os fornecedores de fertilizantes;
- China × Estados Unidos.
As outras perguntas ficam em "Outras perguntas".

### D49 · 06/11/2026 · Atlas: identidade editorial (tema claro, tipografia, globo cartográfico)
**Pedido:** transformar o atlas numa publicação econômica editorial, sóbria e agradável de explorar.
- **Referências:** a sobriedade e o conforto de leitura da Anthropic e a hierarquia editorial do NYT, sem copiar páginas, marcas ou fontes proprietárias.
- **Escopo:** só design e usabilidade. Dados, cálculos, funções e estado na URL não mudam.

**Identidade:**
- **Tema claro como principal.** Fundo `#F3F0E8`, superfície `#FAF8F3`, texto `#222721`, acento verde `#385344`, ocre `#A16D2F` e linhas `#D8D4C9`.
- **Tema escuro mantido.** Segue o sistema; um botão no cabeçalho alterna entre automático, claro e escuro, e a escolha fica no navegador.
- **Cores só por tokens CSS.** O globo e os gráficos leem os tokens e se redesenham ao trocar o tema.
- **Contraste conferido.** Texto, apoio e acento ficam acima de 4,5:1 nos dois temas. O ocre fica abaixo disso no claro (3,9:1), então só pinta barras e linhas; o texto que usa o ocre é escurecido.
- **Sem ornamento.** Saíram as caixas arredondadas, gradientes e sombras. Fundo preenchido só em seleção, resumo e agrupamento.

**Tipografia:**
- Newsreader (serifa, OFL) para títulos, descobertas e números de destaque.
- IBM Plex Sans (OFL) para texto e controles, com números tabulares em valores e tabelas.
- A IBM Plex Mono saiu.
- A hierarquia vem de tamanho, peso e espaço.

**Composição:**
- **Cabeçalho:** marca "rotzx" em serifa, descrição curta, navegação (Início, Parceiros, Produtos, Comparar), busca, Fontes e método, tema.
- **Entrada:**
  - propósito do projeto;
  - exploração principal (a China) com gráfico da participação 1997–2025, anotado em 2000 e no último ano;
  - duas secundárias em larguras diferentes: fertilizantes, com os três maiores fornecedores calculados quando os dados de produtos chegam, e China × EUA, com as exportações a cada um;
  - "Outras perguntas" em lista compacta e sempre visível.
- **País:** abertura própria com bandeira, nome, ano, leitura curta e uma faixa de indicadores separados por linhas finas, sem caixa por número. Abas com títulos em serifa; Home e End também funcionam.
- **Rankings:** posição, bandeira, nome, barra na própria linha e valor alinhado, com a escala explicada embaixo. Na "Mudança", a barra parte do centro. O país selecionado ganha fundo e marcador lateral.
- **Comparação:**
  - abre com o mapa recolhido no computador;
  - cada parceiro com bandeira, nome e a cor da sua série (A verde, B ocre) em todos os elementos;
  - no celular, cada medida vira um bloco, com o nome do país junto de cada valor.
- **Gráficos:**
  - fundo integrado e grade tracejada fina;
  - nome da série no fim da linha (legenda só quando falta o último ano);
  - rótulos curtos nas marcas do ano e do ano-base;
  - anotação do maior valor da participação nas exportações.
  - Sem animação ornamental; tabelas de dados e "sem registro" mantidos.
- **Globo:**
  - oceano liso e claro, sem a imagem Blue Marble nem relevo;
  - terra neutra para "sem registro" e contornos finos;
  - métricas em rampas de cor com as mesmas escalas fixas;
  - país selecionado em tinta escura e mais alto;
  - Brasil em cinza com contorno, por ser o ponto de vista, como diz a legenda.
- **Lista sem WebGL:** uma nota de uma linha, sem caixa de alerta; países sem registro num grupo próprio.

**Correção de exibição:** um fluxo sem registro no ano aparecia como "0% do total" no painel, na tabela "ano × ano" e na comparação. Agora aparece "sem registro", e a mudança em p.p. vira "—". O cálculo não mudou.

### D50 · 06/11/2026 · Atlas: mais espaço para a leitura, abertura que segue a pergunta, um controle de ano
**Pedido:** acabamento pontual, mantendo a identidade da D49. Dados, cálculos e funções continuam os mesmos.

**Espaço:**
- **Proporção:** na entrada, mapa ou lista ficam com cerca de 35% da largura e a leitura com 65% (mínimo de 340 px para o mapa). Nas análises, 33% e 67%. "Ampliar análise" continua igual.
- **Exploração principal:** o título ocupa a largura toda, com até 30 caracteres por linha (2 linhas em 1280, 1440 e 1920 px). Texto e gráfico ficam embaixo, em 5:7.
- **Lista no painel do mapa:** a barra fica sob o nome e o valor fica à direita, em duas linhas. Nomes e números mantêm o tamanho.

**Abertura que segue a pergunta:**
- **País aberto diretamente** (busca, ranking ou mapa): continua a relação comercial completa, com a posição na métrica.
- **País aberto a partir de um produto:** a abertura mostra o país, o produto ou grupo, o fluxo visto do Brasil, o ano, a posição nesse produto e fluxo, e a parte no total brasileiro desse produto.
  - "Principal fornecedor" ou "principal destino" só aparece quando o país é o 1º.
  - Fora dos 12 maiores, a abertura diz isso e lembra que não é zero.
  - O ranking geral da corrente sai da abertura e continua em "Ver a relação comercial completa".
- **Corpo da análise:** fica só com o que é diferente da abertura (valor, total do produto, peso na relação bilateral) e explica os dois denominadores.

**Controles do produto:**
- **Atalhos com rótulos curtos de navegação:** Soja em grão, Carnes, Veículos e peças, Telefones e redes, Medicamentos. O nome completo continua na dica do atalho, na análise e em "Detalhes"; códigos e filtros não mudam.
- **Um controle de ano**, o "Ano do recorte" na barra da análise, só com 2000, 2010 e 2025.
  - Saíram as faixas de ano do explorador e do painel produto → país.
  - O mapa mostra o ano, mas não oferece uma segunda escolha.
  - A série anual do Brasil diz que sua cobertura é completa, ao contrário da distribuição por parceiro.
- **Ano pedido sem recorte** (por exemplo, um link com 2023): a página usa o recorte anterior e avisa ("Não há distribuição por parceiro em 2023 … Mostrando 2010"). A URL passa a mostrar o ano usado.

### D51 · 06/11/2026 · Atlas: versão estável (cobertura do recorte, coerência, falhas e identidade brasileira)
**Pedido:** última rodada por enquanto. Corrigir a leitura dos dados, a navegação e o acabamento, sem novo redesenho, e dar um toque brasileiro aos detalhes.

**Cobertura do recorte por produto (problema confirmado):**
- **O problema:** a base detalha só os maiores parceiros de cada produto (até 12). Os demais estão somados em "Outros". Em fertilizantes 2010, a lista mostrava 12 países com dado e 236 "sem registro", embora a fonte registre 58 origens.
- **Como fica agora**, perto do resultado e calculado de cada produto, fluxo e ano:
  - texto do recorte: "12 maiores fornecedores detalhados neste recorte. A fonte registra 58 origens no total; as outras 46 estão somadas em 'Outros'";
  - "Outros" com quantidade e valor;
  - quando todos os parceiros estão detalhados (664 casos em que o total é 12 ou menos), o texto diz isso, e quem falta aparece como "sem registro", o que nesse caso é correto.
- **Três estados distintos** em mapa, legenda, dica do globo, lista, painel e tabela de anos:
  - detalhado;
  - fora do recorte detalhado (cinza próprio, "não é zero");
  - sem registro.
- **Lista do mapa:** os países fora do recorte ficam num grupo recolhido "sem detalhamento individual". Quais países estão em "Outros" não é informado, porque a base não diz.
- **Diferença entre totais:** a série anual de um produto pode ser maior que a soma por parceiro, porque inclui operações sem país definido (provisões para navios e aeronaves). Por exemplo, derivados de petróleo em 2010: US$ 3,1 bi contra US$ 2,2 bi. Acima de 1% de diferença, a página explica e diz qual total é o denominador. Conferido em 4.087 recortes: a série nunca é menor, e a mediana da diferença é 0.

**Coerência:**
- O gráfico do produto mostra só o fluxo da análise e se identifica como "Total do Brasil — todos os parceiros". No painel de um país, acrescenta "não só esse país".
- "Peso" virou "Participação" nos títulos. A parte do produto no comércio com o país virou "Parte do comércio com esse parceiro", e os dois denominadores aparecem juntos.
- No lugar de "Grupo de produtos", entra a regra do grupo (ex.: "Reúne posições 3101 a 3105").
- Aviso sobre as revisões do Sistema Harmonizado (2002, 2007, 2012, 2017 e 2022) em Fontes e nos detalhes de cada produto.
- Tabelas alternativas nos gráficos que não tinham: votos na ONU, conflitos e China × EUA da entrada.

**Navegação e estados:**
- **Avisos curtos sob a barra:**
  - ano fora da cobertura da métrica (ex.: votos na ONU em 2025 mostram 2024, com aviso);
  - ano sem recorte por parceiro;
  - país, métrica ou produto inválidos na URL.
- **"Ver todo o comércio com esse parceiro"** deixa clara a mudança de escopo.
- **Falha dos dados de produtos:** não há mais "Carregando…" eterno. Aparece uma mensagem com "Tentar de novo", e o resto do atlas segue funcionando.
- **Acessibilidade:** link "Ir para a análise" para teclado; tabelas largas rolam dentro do próprio componente.
- **Celular:** o mapa da entrada ficou mais baixo (32vh) e ganhou o botão "Ler a análise ↓".

**Identidade brasileira nos detalhes:**
- **Carregamento com a silhueta do Brasil:**
  - contorno do Natural Earth 1:50m (domínio público, o mesmo do mapa), simplificado num SVG embutido, sem serviço externo;
  - a silhueta se traça e se preenche de verde;
  - só aparece depois de cerca de 0,35 s, para não piscar em cargas rápidas;
  - não finge medir progresso;
  - vira desenho estático com movimento reduzido;
  - é anunciada uma vez como status.
- **Assinatura no fim da entrada:** "Pátria amada, Brasil.", em serifa itálica, com o contorno do Brasil, um ponto ocre e a referência do retrato ("coletado em 06/11/2026, sem atualização em tempo real").

### D52 · 06/11/2026 · Logo e ícone do rotzx
**Pedido:** adotar a logo e o ícone novos ("Dois traços. Uma conexão.") onde o site precisa deles.
- **Vetorização:** o símbolo e o nome foram vetorizados da arte enviada com potrace, mantendo a composição original. Não é um redesenho.
- **Logo no cabeçalho:** a logo embutida em SVG substitui o texto "rotzx" no cabeçalho do atlas e no da página principal.
  - A cor vem do tema: verde #385344 no claro, verde-claro #8DBA9F no escuro.
  - Na página principal, que tem outra paleta, a cor vem de uma variável própria (`--marca`).
  - Leitor de tela: o SVG é anunciado como "rotzx".
- **Ícone do navegador e de tela inicial:** quadrado verde arredondado com o símbolo claro, em `icone.svg` e `icone-180.png` (180 px, para iPhone e Android).
  - Fica em `prototipos/globo/` e em `web/`; o build público copia os dois.
  - A cor da barra do navegador no celular é #385344.
- A silhueta do Brasil continua no carregamento e na assinatura "Pátria amada, Brasil." (D51).

### D53 · 06/11/2026 · O site público passa a ser só o atlas, na raiz
**Pedido:** tirar a página inicial e deixar ativo só o atlas, em https://lcgalera.github.io/rotzx/.

**O que muda no site:**
- `rotzx publicar` gera o atlas "Como o Brasil se conecta ao mundo" na raiz.
- Radar Setorial, Radar Brasil, MacroForecast e o placar de previsões saem do site público.
- `/globo/` vira uma página que redireciona para a raiz levando o que vem depois do `#`. Links antigos como `/globo/#pais=CHN&ano=2010` continuam abrindo o mesmo estado; sem JavaScript, um aviso com link leva à raiz.
- A varredura anti-vazamento continua rodando sobre o site novo.

**O que continua igual no repositório:** a interface `web/`, os dados, o registro de previsões (só acréscimos), a rotina mensal e o servidor local.

**Como voltar atrás:** `rotzx publicar --completo` gera o site antigo, com os radares na raiz e o atlas em `/globo/`. Os testes de vazamento do modo completo continuam valendo.

### D54 · 08/11/2026 · Atlas: fluxo sem repetição e página dinâmica
**Pedido:** o site tinha partes redundantes e um fluxo confuso. Melhorar o fluxo e deixar a página mais dinâmica, mantendo a identidade (D49–D53) e as regras de dados. As quatro direções foram aprovadas: globo que reage, transições suaves, linha do tempo viva e entrada em forma de história.

**O que se repetia e como ficou:**
- **Voltar:** havia cinco caminhos para a visão do mundo. Ficam a trilha ("Início › …") e o ✕ do painel do país. Saíram os dois "← Visão do mundo" (sobre o mapa e no painel) e o "Ler a análise ↓" do celular.
- **Ano:** era escolhido no controle deslizante do mapa, no seletor da barra e nos botões 2000/2010/2025 de Produtos e de Comparar. Agora é **um controle só**: linha do tempo com ▶. Fica no painel do mapa, ou na barra da análise quando o mapa está recolhido (sempre no celular). É o mesmo elemento, que só muda de lugar e de valores.
  - Em produto, ou país visto por produto, o controle encaixa nos anos do recorte (2000, 2010, 2025), com as marcas visíveis e a nota "Ano do recorte" (D50).
  - Quando o ano não tem composição por produto, a tela diz qual recorte mostra.
- **Métrica:** saiu o seletor de métrica da barra ampliada. Os botões do controle único valem para todas as telas.
- **Painel do país:**
  - a posição aparecia no cabeçalho, nos cartões "Posição em…" e na tabela de anos; a parte nas exportações e importações, na frase de abertura e nos cartões;
  - agora cada cartão do topo traz valor, parte (com o denominador) e posição ("1º destino de 243"), e a frase de abertura fala só do que os números não dizem (produtos, mudança desde o ano-base);
  - saiu a seção "Posição em {ano}". A tabela base × ano fica, porque é a única comparação entre dois anos.
- **País visto por produto:** os dois denominadores eram explicados duas vezes. Fica a legenda dos próprios números e o texto completo em "Sobre este dado".
- **Entrada:** "Outras perguntas", "Maiores parceiros" e três botões no fim levavam aos mesmos lugares do menu. Viraram o passo final "Escolha seu caminho": a busca de país e quatro portas (Maiores parceiros, Quem ganhou espaço, Produtos, Comparar).
- **Lista × Parceiros:** Parceiros ganhou o grupo recolhido "Demais N países e territórios: sem registro em {ano}". A lista completa de países passou a morar ali. O modo "Lista" do mapa continua como alternativa ao globo (sem WebGL, acessibilidade).
- **Celular:** o cabeçalho e os controles passavam da largura da tela (o item do grid crescia com a faixa de métricas sem quebra). Corrigido com `min-width: 0`. Conferido sem rolagem horizontal em 390 px.

**O que ficou dinâmico:**
- **Entrada em forma de história:** são seis passos (o Brasil no ano, a China desde 2000, China × EUA, soja em 2000 e agora, fertilizantes, "Escolha seu caminho").
  - Cada passo, ao chegar ao meio da leitura (IntersectionObserver), aplica uma "cena": métrica, ano, produto e foco do globo. O globo voa até o país.
  - O foco "maior parceiro" da soja e dos fertilizantes é calculado dos dados, não fixado.
  - A cena muda o mapa e o controle, mas não o texto nem a URL. Um link para a entrada nunca abre o explorador de produtos.
  - No passo da soja, o globo mostra o primeiro ano do recorte e, pouco depois, o mais recente; os botões de ano deixam trocar à mão.
  - No celular, o globo fica preso no alto (28vh) enquanto a história rola.
  - Todos os números dos textos continuam calculados dos dados.
- **Linha do tempo viva:** o ▶ funciona em todas as telas, inclusive no painel do país. O mapa, os números e a marca do ano nos gráficos andam juntos. Navegar para outro lugar encerra a animação.
- **Transições:**
  - os números marcados contam do valor anterior até o novo quando só o ano ou a métrica muda no mesmo lugar; o texto final é sempre o valor formatado da página, e "sem registro" não é animado;
  - os gráficos que continuam no mesmo lugar são atualizados, não recriados, e a marca do ano desliza;
  - a troca de tela usa `document.startViewTransition` só na coluna de leitura (cruzamento de 0,16 s), quando o navegador tem.
- **Globo que reage:**
  - o cartão do país mostra a variação sobre o ano anterior (em % para valores e em p.p. para participação), só quando os dois anos têm dado, e convida ao clique;
  - passar o mouse numa linha do ranking ou da lista realça o país no globo, e vice-versa;
  - ao abrir um país, o globo para de girar e vai até ele; em Comparar, enquadra os dois.
- **Movimento reduzido:** o globo não voa, os números não contam, a troca de tela é instantânea e o ▶ avança mais devagar.

**O que não mudou:** dados, cálculos, fontes, URLs antigas (`#pais=…&ano=…`, `#China`, `vs=`, `/globo/#…`) e o aviso de ano ajustado (D51).

### D55 · 09/11/2026 · Documentação alinhada ao estado atual
**Pedido:** a documentação não conversava entre si depois das D53 e D54.

**O que estava em conflito e como ficou:**
- **Foco do projeto:** o README dizia que o foco era o Radar Setorial, e o PROJETO chamava a frente 3 de "o mundo visto do Brasil", com manchetes e site em `/globo/`. Agora todos dizem a mesma coisa: o atlas é a frente em foco e o único conteúdo do site público, na raiz. Os radares continuam no repositório e rodam localmente.
- **Estado e datas:** o PROJETO dizia "estado em 05/11/2026, decisões até D47", o PROMPT descrevia o estado da D47 e o README dizia "v0.12". Agora: v0.13, 09/11/2026, decisões até D55.
- **Número de testes:** os documentos diziam 146, 147 ou 148. Agora todos dizem 148 passam e 1 é pulado.
- **"O que a pessoa vê" (PROJETO 7.1):** era uma crônica por decisão que ainda descrevia a entrada da D47. Foi reescrita como a página de hoje, com a referência à decisão de cada parte.
- **Afirmações que deixaram de valer, removidas ou corrigidas:**
  - "as manchetes ficam frescas porque a página lê os dados do repositório";
  - "sinais da relação só para 20 países";
  - "média de 5 anos da ONU" e "disputas abertas nos últimos 5 anos";
  - "camada de conflitos" como próximo passo (já existe).
- **Publicação:** a nota sobre falhas no Pages ganhou o caso "try again later" (repetir o job resolve) e o aviso de que a versão anterior fica guardada por até cerca de 10 minutos.
- **O que não mudou:** as decisões D1–D54 não foram reescritas (o registro só recebe acréscimos), nem os documentos de histórico do radar (`docs/01`–`08`).

### D56 · 09/11/2026 · Versão do pacote alinhada: 0.13.0
**O que mudou:**
- O pacote Python dizia `0.1.0`, enquanto o projeto e a interface já usavam v0.13 (D35, `?v=0.13.0` em `web/index.html`). Agora `rotzx.__version__` é `0.13.0`.
- O servidor local (`api.py`) lê a versão do pacote em vez de repeti-la à mão.

**Efeito no registro de previsões:**
- A versão entra só como anotação (`versao_codigo`) nas linhas novas do registro.
- A chave que evita duplicatas não inclui a versão: setor ou série + modelo + origem + alvo. Repetir a rotina continua sem duplicar nada.
- As linhas antigas continuam com `0.1.0`, porque o registro só recebe acréscimos.

### D57 · 09/11/2026 · Gráficos: marca do ano fora do eixo e séries que começam sem dado
**Contexto:** a D54 foi conferida no navegador antes de ser publicada, em 16 telas no computador e no celular. Dois erros de gráfico apareciam no console, nenhum deles visível no resultado final.

**Correções:**
- **Marca do ano fora do eixo:** com o ano 2025, o gráfico dos votos na ONU (base até 2024) tentava marcar um ano que não existe no eixo. A marca do ano e do ano-base agora só aparece quando o ano está no período do gráfico. ONU e conflitos informam a própria cobertura.
- **Série que começa sem dado:** a linha da China na ONU, por exemplo, começa vazia, e o rótulo do fim da linha ficava sem posição durante a animação de entrada. Essas séries agora são desenhadas sem animação de entrada.

**O que não mudou:** dados, cálculos e o desenho final dos gráficos.

### D58 · 09/11/2026 · Actions fixados no Ubuntu 24.04
**O que aconteceu:** a rotina mensal falhou ao instalar o Python. O `ubuntu-latest` do GitHub passou a ser o Ubuntu 26.04, que não oferece mais o Python 3.9 ("The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04"). O README já previa esse risco (D36).

**Decisão:**
- Os três workflows (rotina mensal, radar SIGET e globo) passam a rodar em `ubuntu-24.04`. Esse Ubuntu ainda tem o Python 3.9 e mantém os cálculos idênticos aos do Mac.
- Migrar para o Python 3.12 fica para quando o 24.04 sair de suporte. Exige refazer o ambiente local e testar as dependências fixadas, sem pressa.

### D59 · 09/11/2026 · rotzOn: newsletter semanal em `rotzon/`, edição #1 (fertilizantes)
**Pedido:** lançar a rotzOn ("O mundo, explicado daqui"), newsletter semanal com um mapa ou gráfico por edição, no ângulo da frente 3 (como o Brasil se conecta ao mundo).
- Pasta própria `rotzon/`, fora do pacote `rotzx/` e do site: cada edição tem scripts autocontidos (`baixar.py`, `calcular.py`, `graficos.py`), só com biblioteca padrão + pandas/matplotlib/pycountry, pra o autor refazer sem o resto do projeto.
- Edição #1: importações do capítulo NCM 31 pela API do Comex Stat (mesmo formato GET de `rotzx/mundo/comex.py`), 2015–out/2026, país × SH4, kg líquido e US$ FOB. A resposta bruta fica em `dados_brutos/` com a consulta exata.
- Gancho escolhido pelo autor: a China passou a Rússia **em toneladas em 2025**, mas não em dólares, e em jan–out/2026 a Rússia voltou à frente. O texto não arredonda isso para "a China passou a Rússia".
- "85% importado": MAPA, apresentação na Câmara de 30/09/2025, slide 4 (PDF aberto pelo autor; o domínio da Câmara não é alcançável daqui).
- Mapa de prévia: Natural Earth 110m via pacote npm `world-atlas@2.0.2` (o jsdelivr não é alcançável daqui). O Brasil (reimportação, 87 t) fica no total e fora do mapa.

### D60 · 13/11/2026 · Troca de tela sem sobreposição (modo ampliado e demais)
**Problema relatado:** com "Ampliar análise" (`amplo=1`), alternar entre Produtos, Comparar e Parceiros deixava cabeçalhos, textos e campos de busca da tela anterior sobrepostos à nova.

**Diagnóstico:**
- O código da página estava limpo: depois de cada troca havia um só título e só as buscas da tela atual.
- A sobreposição vinha da transição da D54 (`document.startViewTransition` com `view-transition-name` em `#corpo`). O navegador fotografa a coluna de leitura inteira, inclusive a parte rolada para fora da tela, e desenha a foto antiga e a nova acima de toda a página.
- Como `#corpo` fica dentro de uma área que rola (`#conteudo`), a foto antiga caía sobre o cabeçalho e a barra da análise, sobretudo no modo ampliado, com a coluna larga e rolada.
- Confirmado por captura no meio da troca: atalhos de produto e campos de "Comparar" apareciam por cima do cabeçalho.

**Decisão:**
- Sai a View Transition. A troca é determinística: o conteúdo antigo deixa o DOM no mesmo instante, e o novo esmaece por 0,18 s (classe `entra`, só opacidade, só na coluna de leitura).
- Mudar ano ou métrica no mesmo lugar não pisca.
- Com movimento reduzido, nada se move.
- Vale para o modo dividido, o ampliado e o celular.

**Verificado:**
- Captura no meio da troca, no computador e no celular.
- Cliques rápidos seguidos, voltar e avançar.
- 16 telas sem erros, com globo 3D e sem WebGL.
- Os percursos da D54 (história, ▶, produto → país → volta, Comparar).

**Junto:** o teste `test_noticias_combinam_rss_e_mantem_historico` dependia da data real. A manchete de exemplo, de 04/11/2026, saiu da janela de 7 dias em 12/11 e o teste quebrou, também na `main`. O teste passa a usar um relógio fixo; o código das notícias não muda.

### D61 · 13/11/2026 · Detalhamento sob demanda: série anual por parceiro, UF, via, porto e NCM
**Pedido:** a página deve suportar a distribuição por parceiro em todos os anos (não só 2000, 2010 e 2025), recortes por UF e via ou porto, e itens NCM de 8 dígitos. A coleta fica num projeto de dados à parte; este repositório define o formato e a página.

**Formato:**
- `rotzx.detalhe.v1`, descrito em `docs/SCHEMA.md`: `dados/detalhe/indice.json`, um arquivo por produto (`prod/{codigo}.json`) e um por país (`pais/{iso3}.json`).
- Cada bloco `{t, n, top}` traz o denominador (`t`), quantos itens a fonte registra (`n`) e os maiores (`top`); o resto vira "Outros", sem valor individual.
- Ano ausente é "sem registro", nunca zero.
- Os exemplos do esquema usam marcadores (`<total>`, `<valor>`), não números, porque nem exemplo pode ter número inventado.

**Página:**
- **Carga:** o índice é lido ao abrir. Cada arquivo é buscado só quando a pessoa abre o produto ou o país, com cache em memória. Sem índice, ou com falha, tudo funciona como antes.
- **Leitura centralizada:** `distProd` e `compPais` preferem o arquivo detalhado e recuam para `produtos.js` e `historia.js`; `anosDe` e `anosPais` juntam os anos dos dois.
- **Linha do tempo:** encaixa em todos os anos com distribuição (ex.: "2000, 2010 e 2015–2025"). Um link direto para um ano que só o detalhamento tem volta ao ano pedido quando o índice chega.
- **Produto → país:** tabela com todos os anos e gráfico da parte do parceiro ano a ano. O eixo é contínuo, e ano fora do recorte ou sem distribuição fica em branco.
- **Camadas:** UF, via e porto no explorador e na aba Produtos do país, cada uma com o próprio total. Itens NCM no explorador e, sob demanda, em "Detalhes" de cada SH4 (o arquivo só é buscado ao abrir).
- **Fontes e método:** diz se o detalhamento está publicado, de quando é e quantos produtos e países cobre.

**Validação:**
- `rotzx detalhe-validar [pasta]` (`rotzx/mundo/detalhe.py`) confere schema, campos obrigatórios, ordem, soma ≤ total, valores > 0, anos, códigos de país (tabela `catalog/paises_mundo.csv`), UF e NCM, e índice × arquivos.
- Os testes rodam o validador sobre a pasta publicada, se existir.

**Verificado:**
- Com arquivos montados a partir do download real da rotzOn (fertilizantes, importações 2015–2025, via em 2025), o SH4 3105 em 2025 confere com o site: US$ 4,71 bi, 45 fornecedores, Rússia em 1º.
- As camadas sem dado real (UF, porto, NCM, país) foram testadas com valores inventados e marcados como tal, só no teste.
- Sem arquivos, nada muda na página.

### D62 · 13/11/2026 · Exportar imagem, baixar CSV, copiar link e incorporar
**Pedido:** etapa 3 do plano de produto: exportar o gráfico como PNG, baixar os dados da tela em CSV, compartilhar a análise pelo endereço e incorporar a visualização em outro site.

**Exportar imagem:**
- Botão "Exportar imagem" em cada seção com gráfico.
- Gera um cartão PNG em 2× com o título da seção, o contexto (país, comparação ou produto e o ano), o gráfico, a fonte da seção e a assinatura "rotzx · lcgalera.github.io/rotzx".
- Usa as cores do tema ativo (claro ou escuro). O gráfico vem do próprio ECharts (`renderToSVGString`) desenhado num `<canvas>`; nada é enviado a servidor.

**Baixar CSV:**
- Botão "Baixar CSV" nas séries (tabelas "ver os números"), no ranking, nos parceiros de um produto e na comparação.
- O CSV sai dos números brutos, não do texto formatado: separador `;`, vírgula decimal, UTF-8 com BOM (abre direto em planilha em português).
- Cada linha traz `unidade` e `fonte`. Participações vão em fração do total, e a unidade diz o denominador. Na mudança, o arquivo traz o ano-base.
- Dado ausente sai como célula vazia, nunca zero.

**Link e incorporação:**
- "Copiar link" copia o endereço com o estado completo (país, produto, fluxo, ano, métrica, ano-base, comparação, aba, ampliado), que já estava no `#` da URL.
- "Incorporar" abre um diálogo com o código `<iframe>` da visão atual com `embed=1`.
- O modo incorporado esconde o cabeçalho do site e o mapa, mostra a análise ampliada e põe um selo "rotzx · ver a análise completa ↗" com o link sem `embed`. Fontes, avisos e créditos continuam na página.

**Fora do escopo:** sem coleta nova, sem trava de monetização, sem mudança de dados.

**Verificado:**
- Chromium sem tela, em 1440×900 e 390×844, nos temas claro e escuro: downloads de PNG e CSV na China, no ranking (exportações e mudança), no produto 3105 e na comparação China × EUA.
- Os valores do CSV conferem com a tela.
- O link copiado reabre a mesma visão, e o iframe abre no modo incorporado.
- Sem rolagem horizontal no celular e sem erros de console.

### D63 · 13/11/2026 · Cartão de compartilhamento e título por tela
**Pedido:** etapa 4 do plano de produto: meta tags OpenGraph e Twitter, e o estado completo da análise na URL.

**Cartão:**
- `og.png` (1200×630) na raiz do site: marca rotzx, o título "Como o Brasil se conecta ao mundo", a silhueta do Brasil, uma frase de escopo e as fontes de dados. Não tem números além de "desde 1997".
- Meta tags `og:*` e `twitter:*` (`summary_large_image`), `canonical` e texto alternativo da imagem, em endereço absoluto (`https://lcgalera.github.io/rotzx/`).
- **Limite:** o estado fica depois do `#`, e os robôs das redes não rodam JavaScript nem leem o `#`. Por isso o cartão é o mesmo para qualquer link. Um cartão por país ou produto exigiria páginas estáticas por estado ou um servidor; fica fora por ora.

**Título e descrição por tela:**
- `atualizarMeta()` troca, a cada desenho, o título da aba, a `description` e os `og`/`twitter` de título, descrição e URL.
- Valores conforme a tela: país ("China e o Brasil"), comparação ("China × Estados Unidos"), produto e fluxo, ranking (métrica e ano) e fontes.
- Serve a favoritos, histórico e leitores que desenham a página. O cartão das redes continua o fixo.

**Estado na URL:**
- Já refletia país, vista, ano, métrica, ano-base, produto, fluxo, comparação, aba, ampliado e `embed` (D62).
- Conferido que abrir o link reconstrói o mesmo estado: o estado lido depois de reabrir é igual ao de antes, inclusive depois de trocar a métrica pelos controles.

**Verificado:**
- Chromium sem tela, em 1440×900 e 390×844: oito telas com título e descrição certos.
- A ida e volta do estado dá igual em todas, e não há erros de console.

### D64 · 13/11/2026 · Correções pós-publicação: painel produto × país, controles, rolagem e botões
**Pedido:** quatro problemas vistos no site publicado.

**1. Soja e China, 34,5% × 79,3%:**
- O cálculo estava certo; o painel é que confundia.
- A página do produto (`#ver=produto&prod=1201`) já mostrava US$ 43,5 bi no total e a China com 79,3%.
- O problema estava no painel "produto em foco" dentro do país (`#pais=CHN&prod=1201`):
  - o primeiro cartão, "Exportações do Brasil de soja · US$ 34,5 bi", parecia o total do produto;
  - o único percentual em destaque era o peso da soja nas vendas para a China (34,5% = 34,5 ÷ 99,9).
- Agora são três cartões, cada um com o denominador escrito:
  - o total do Brasil no produto (todos os destinos);
  - as vendas para o país, com a fatia no produto (79,3% = 34,5 ÷ 43,5) e a posição;
  - o peso do produto no comércio com o país (34,5% = 34,5 ÷ 99,9).
- O texto da história guiada e as duas telas passam a mostrar os mesmos 79,3%.

**2. Controles do mapa:**
- Em Produtos e Comparar ficam só o ano e o ▶, porque as métricas do mapa não mudam essas análises.
- Em Fontes e método, os controles somem.
- Em Parceiros, no país e no início, nada muda.
- Link direto para um produto sem `m` passa a pintar o mapa pelo próprio produto.

**3. Rolagem dupla:**
- No desktop (≥ 981 px de largura e ≥ 600 px de altura), a página fica do tamanho da janela (`100dvh`, `overflow: hidden`) e só a coluna da análise rola.
- A coluna da análise ganhou `position: relative`. Antes, os elementos só para leitor de tela (`.sr`) eram posicionados em relação à página e a esticavam, o que criava a faixa vazia abaixo.
- No celular continua a rolagem da página inteira, com a barra da análise presa no topo.

**4. Botões da barra:**
- O grupo Copiar link / Incorporar / Ampliar análise fica preso à direita (`margin-left: auto`, sem quebra de linha).
- "Ampliar análise" e "Mostrar mapa" ocupam a mesma largura.

**Verificado:**
- Chromium sem tela, em 1440×900 e 390×844, nas rotas `#ver=produto&prod=1201` (normal e ampliada), `#ver=comparar&a=CHN&b=USA&amplo=1`, `#ver=ranking&pais=CHN`, `#ver=ranking`, `#ver=fontes` e `#pais=CHN&prod=1201`.
- **Rolagem e cabeçalho:** no desktop, a página não rola e o cabeçalho fica no topo, mesmo com a coluna rolada até o fim. Não há rolagem horizontal.
- **Botões:** na troca normal → ampliado → normal, eles não se mexem.
- **Console:** sem erros.

### D65 · 13/11/2026 · Sem slogans; contato do autor no rodapé
**Pedido do dono:** tirar "Como o Brasil se conecta ao mundo" de junto da marca e "Pátria amada, Brasil." do rodapé, e pôr o LinkedIn e o GitHub do autor no rodapé.

- **Cabeçalho:** sai a descrição ao lado da logo.
- **Rodapé:**
  - "Pátria amada, Brasil." dá lugar a "Autor: LinkedIn · GitHub", com links para linkedin.com/in/lucasfgalera e github.com/lcgalera, abertos em nova aba.
  - A silhueta do Brasil e a linha de fontes ficam.
- **Nome do atlas:** "Como o Brasil se conecta ao mundo" continua só como nome no título da aba, nas meta tags e no cartão `og.png` (o teste `test_compat_nome` confere o nome).
- **Verificado:** Chromium sem tela, em 1440×900 e 390×844, sem rolagem horizontal e sem erros.

### D66 · 16/11/2026 · Páginas estáticas por país e produto, e medição de acessos
**Pedido do dono:** as duas primeiras direções da análise do projeto: saber se o atlas é usado e fazê-lo aparecer em buscadores.

**Páginas estáticas (`rotzx/mundo/paginas.py`):**
- O estado do atlas fica depois do `#`, que buscadores e redes não leem. O build público passa a gerar HTML simples:
  - `pais/{slug}/` para cada país ou território com comércio registrado (sem o próprio Brasil);
  - `produto/{codigo}/` para cada produto ou grupo;
  - os índices `pais/` e `produto/`, `sitemap.xml` e `robots.txt`.
- Cada página tem título, descrição e `canonical` próprios, e traz:
  - os números do último ano, com o denominador escrito;
  - os maiores produtos ou parceiros;
  - a série anual desde 1997;
  - fonte e data da coleta;
  - um botão que abre o atlas no estado correspondente.
- Só reescreve o que já está em `historia.json` e `produtos.json`, com as mesmas regras de formato da página ("sem registro", nunca zero). Não coleta nada.
- O slug vem do nome; repetição ganha o ISO3. O produto usa o código.
- O atlas ganhou os links "Todos os países" e "Todos os produtos" no rodapé. Eles só existem no site publicado, não no protótipo local.
- A imagem do cartão ainda é a mesma (`og.png`) em todas as páginas; o título e a descrição já são próprios.

**Medição (`prototipos/globo/medicao.js`):**
- GoatCounter, sem cookies e sem script de terceiros: a página manda um pedido simples com o caminho, o título, a origem e o tamanho da tela.
- Ligada com o código `rotz` (rotz.goatcounter.com), informado pelo dono em 16/11/2026. Com `ROTZX_MEDICAO.goatcounter` vazio, fica desligada.
- Respeita "não rastrear" e o Global Privacy Control, e não conta em `localhost`.
- O caminho traz só o lugar (`/pais/CHN`, `/produto/1201`, `/comparar/CHN-USA`, `/ranking/exp`), sem ano nem métrica. O modo incorporado conta à parte (`/embed/...`).
- Eventos: `acao/baixar-csv`, `acao/exportar-imagem`, `acao/copiar-link` e `acao/copiar-incorporacao`.
- "Fontes e método" diz se a medição está ligada e o que ela conta.
- O plano gratuito do GoatCounter é para uso não comercial; se o projeto passar a ter receita, é preciso rever o plano.

**Verificado:**
- pytest: 160 passaram, 2 pulados; `tests/test_paginas.py` é novo.
- Os números das páginas estáticas conferem com o atlas (China: US$ 99,9 bi, 28,7%, 1º destino de 243; soja: US$ 43,5 bi, China com 79,3%).
- Chromium sem tela, em 1440×900 e 390×844: sem rolagem horizontal, o botão abre o atlas no estado certo, e as telas e ações chegam à medição.

### D67 · 16/11/2026 · Atlas ligado às páginas estáticas de país e produto
**Pedido do dono:** interligar os países e os produtos no site principal.

- **País:** o painel do país ganhou o link "Página de dados em tabela", que leva a `pais/{slug}/`.
- **Produto:** a tela do produto ganhou "Página de dados em tabela" (`produto/{codigo}/`) e "Lista de todos os produtos".
- **Ranking:** ganhou "Lista de todos os países e territórios".
- **Volta:** as páginas estáticas já levavam ao atlas no estado certo e se ligavam entre si (país ↔ produto).
- **Endereços:** o atlas calcula o slug com a mesma regra de `rotzx/mundo/paginas.py` (`PAG_PAIS`). Se a regra mudar num lugar, tem de mudar no outro.
- **Modo incorporado:** os links não aparecem.
- **Protótipo local:** os links só funcionam no site publicado, porque as páginas são geradas no build.
- **Correção de número:** são 247 páginas de país (a D66 e o PR falavam em 243, que é o total de destinos com exportação em 2025).
- **Verificado:** Chromium sem tela, em 1440×900 e 390×844, sobre o site construído: os 247 slugs do atlas batem com as 247 pastas geradas, sem erro e sem rolagem horizontal.

### D68 · 16/11/2026 · Detalhamento ligado: parceiros de cada produto e produtos de cada país, ano a ano
**Pedido do dono:** seguir com os próximos passos da análise; este é o de ligar o detalhamento que a página já sabia ler (D61).

**Gerador (`rotzx/mundo/detalhe_coleta.py`, comando `rotzx detalhe-gerar`):**
- Uma consulta ao Comex Stat por ano e fluxo (todos os pares país × SH4), de 1997 a 2025: 58 consultas, com o intervalo de sempre.
- O resumo de cada consulta fica em `data/fontes/mundo/detalhe/` (fora do git), então uma coleta interrompida continua de onde parou.
- Quando a API recusa (403 ou 5xx), espera e tenta de novo, até seis vezes. Na primeira coleta, a API recusou três consultas e todas passaram na nova tentativa.
- Usa as mesmas regras do retrato (`historia.py`): mesma ponte de nomes de país, mesmos grupos de produto, `t` = soma de tudo, `n` = itens que a fonte registra, 12 parceiros por produto e 10 produtos por país.
- O D61 previa gerar esses arquivos num projeto de dados à parte. Como o coletor do Comex Stat já mora neste repositório, o gerador ficou aqui, e `docs/SCHEMA.md` continua sendo o contrato.

**Resultado (`prototipos/globo/dados/detalhe/`, 13 MB):**
- 695 arquivos de produto (camada `parceiros`) e 247 de país (camada `produtos`), mais o índice (180 KB, lido ao abrir a página).
- No atlas, a linha do tempo passa a andar ano a ano no explorador de produtos, no produto dentro do país, na aba de produtos do país e na comparação.
- País com comércio esporádico continua mostrando só os anos com registro, com o aviso de que não é série anual.
- UF, via, porto e NCM pedem outras consultas e ficam para depois.
- As páginas estáticas (D66) passam a ler o detalhamento: a tabela do último ano vem dele, sem item de valor zero, e cada página ganha "Principal destino/origem em cada ano" (produto) ou "Principal produto vendido/comprado em cada ano" (país).
- Dois países têm "US$ 0" na série anual porque o Comex Stat registra a operação com valor zero; isso é diferente de "sem registro" e fica como na fonte.

**Verificado:**
- `rotzx detalhe-validar`: sem problemas.
- Nos anos que já estavam no site (2000, 2010 e 2025), `t` e `n` são idênticos em todos os 5.399 blocos. A única diferença é que 14 blocos listavam um item com valor arredondado para US$ 0, e os arquivos novos não listam esse item.
- Chromium sem tela, em 1440×900 e 390×844: seis telas sem erro e sem rolagem horizontal. O aviso de "arquivo não encontrado" no console sumiu.
- pytest, com o teste novo `tests/test_detalhe_coleta.py` (sem rede).

### D69 · 16/11/2026 · Rolagem da entrada não volta mais ao topo
**Problema (visto pelo dono no site):** na página inicial, ao rolar a história, a página pulava de volta para o topo.

**Causa:**
- A cena da soja põe o produto no estado da página sem trocar de tela.
- Com o detalhamento ligado (D68), a cena pedia o arquivo do produto e, quando ele chegava, a página era redesenhada inteira.
- O redesenho via "outro lugar" (o produto entrava na chave do lugar) e aplicava a rolagem guardada desse lugar, que era zero.

**Correção:**
- A entrada passa a ser um lugar só (`chaveLugar` e `baseLugar` devolvem "inicio"), qualquer que seja a cena.
- Quando o arquivo de detalhamento chega com a pessoa na entrada, a página só repinta o mapa; não redesenha o conteúdo.

**Verificado:** Chromium sem tela, em 1440×900 e 390×844: rolagem contínua em sete telas sem nenhum salto para trás; ir da entrada a um país e voltar devolve a posição; sem erros. O teste reproduzia o salto antes da correção.

### D70 · 16/11/2026 · Cartão de compartilhamento próprio para cada país e produto
**Pedido do dono:** o item 5 dos próximos passos. Antes, todo link colado em rede social mostrava a mesma imagem.

**Como funciona (`rotzx/mundo/cartao.py`):**
- O build público desenha um PNG de 1200×630 para cada página estática (247 países e 695 produtos) e o grava como `cartao.png` na pasta da página.
- O cartão é desenhado sobre uma base fixa (`rotzx/mundo/fontes/cartao-base.png`: marca, silhueta do Brasil, faixa e fonte dos dados).
- Texto do cartão: rótulo, título e até três números que já estão na página, com o denominador.
  - País: exportações, importações e saldo do último ano.
  - Produto: o fluxo maior, o principal parceiro desse fluxo e o outro fluxo.
- O módulo só escreve o texto que recebe; não calcula número.
- `og:image` e `twitter:image` de cada página apontam para o próprio cartão. Os índices e o atlas continuam com `og.png`.

**Dependências:**
- Pillow 11.3.0 entra em `requirements.txt` (licença MIT-CMU).
- As fontes Newsreader e IBM Plex Sans (SIL Open Font License) vão em `rotzx/mundo/fontes/`, convertidas para TTF, com os textos das licenças.

**Custos:** o build leva cerca de um minuto e meio a mais, e o site publicado passa de 43 MB para 68 MB (cada cartão tem cerca de 20 KB). Nada disso entra no git: os cartões são gerados a cada publicação.

**Limite:** o link do atlas com `#` (por exemplo `#pais=CHN`) continua mostrando o cartão geral, porque as redes não leem o `#`. O cartão próprio aparece ao compartilhar a página estática (`/pais/china/`).

**Verificado:** os 942 cartões foram gerados; conferi uma amostra com título curto, título de duas linhas, país com um fluxo só e grupo de produtos. pytest tem o teste novo do cartão.

### D71 · 16/11/2026 · Correções de interface e contexto diplomático na comparação
**Pedido do dono:** quatro bugs e três melhorias vistos no site.

**Bugs:**
1. **Tema:**
   - O botão alternava entre automático, claro e escuro. Com o sistema em modo claro, o primeiro clique (automático → claro) trocava o ícone e não mudava a tela.
   - Agora o botão alterna entre claro e escuro a partir do tema que está na tela. O ícone mostra o tema atual e o rótulo diz para qual vai.
   - "Automático" vale só até o primeiro clique.
   - A meta `color-scheme` passou de `dark` para `light dark`.
2. **KPIs ao trocar o ano:**
   - Os cartões contavam do valor antigo ao novo (≈0,45 s). Enquanto isso, mostravam números que não eram do ano escolhido e ficavam fora de sincronia com a lista.
   - A contagem agora só acontece durante o ▶; trocar o ano mostra o valor final na hora.
3. **Botão "vazio":**
   - Era o botão de fechar do painel do país. O caractere ✕ falta em algumas fontes do sistema.
   - Virou um ícone desenhado em SVG, com `title` e `aria-label`.
4. **Métricas no modo ampliado:** em telas largas (≥ 1181 px), a barra fica numa linha só ("Conflitos" não quebra mais). Em telas menores, continua podendo quebrar.

**Melhorias:**
5. **Parceiros com a lista à esquerda** (escolhida ou por falta de WebGL):
   - A coluna do mapa repetia o ranking. Nesse caso a análise abre ampliada.
   - O aviso "o globo 3D não abriu" vai para a barra de avisos.
   - "Mostrar mapa" devolve a coluna.
6. **Comparar:** nova seção "Diplomacia, conflitos e economia", com os dois parceiros lado a lado e CSV próprio:
   - **Votos na ONU:** concordância com o Brasil no ano e primeiro ano da série de cada país (a China, por exemplo, desde 1971).
   - **OMC:** disputas com o Brasil desde 1995, com quem abriu; a nota sobre a UE aparece quando se aplica.
   - **UCDP/PRIO:** situação no ano (no território, como lado principal, com tropas de apoio) e anos com registro desde 1946.
   - **Banco Mundial:** PIB, crescimento, inflação e população, com o ano de cada dado.
   - **Gráfico:** a concordância na ONU dos dois parceiros, com a mediana dos países.
   - Nada vira nota de risco ou de "melhor/pior".
7. **Fontes e método:** links para os portais oficiais (Comex Stat, Harvard Dataverse, UCDP, OMC, Banco Mundial, Itamaraty) e para as ferramentas citadas. Abrem em nova aba, com `rel="noopener noreferrer"`.

**Verificado:** Chromium sem tela, em 1440×900 e 390×844, sem erros e sem rolagem horizontal.
- O tema alterna nas seis telas (Início, Parceiros, Produtos, Comparar, Fontes, país), inclusive nas cores dos gráficos.
- Na Alemanha, com o slider em 2025, 2011, 2019 e 2025, os cartões batem com os dados 30 ms depois de cada troca.
- O ranking abre sem a lista duplicada, sem WebGL e com a lista escolhida.
- Os links diretos voltam ao mesmo estado (14 de 14 casos).
- CSV, PNG e código de incorporar funcionam na comparação nova.

### D72 · 16/11/2026 · Título "rotzx", abertura com o dado e guia passo a passo
**Pedido do dono (para apresentar o projeto no LinkedIn):**
- tirar o slogan do título da aba;
- trocar a abertura da entrada, que "passava uma vibe de vibe code";
- criar um guia com balões que mostram o que cada parte faz, passo a passo.

**Título:** a aba mostra só "rotzx" na entrada. As outras telas seguem "China e o Brasil — rotzx", "China × Estados Unidos — rotzx" etc. O cartão de compartilhamento (`og:title`) continua com o nome do atlas.

**Abertura:**
- Saem o selo em maiúsculas, o título-slogan e a linha de metadados com pontos.
- Entra uma manchete com o dado do último ano, calculada como antes: "Em 2025, o Brasil exportou US$ 348 bi. *O maior destino: China, com 28,7%.*"
- Abaixo, uma frase curta sobre o que é o atlas.
- A cobertura (países e territórios, anos) foi para a linha de fonte.
- O parágrafo seguinte deixou de repetir a fatia do maior destino.

**Guia (botão "?" no cabeçalho):**
- Abre sozinho só na primeira visita pela entrada, sem `#` e fora do modo incorporado; a escolha fica no `localStorage`.
- Depois, abre pelo botão "?".
- Cada passo escurece a página, destaca a parte com um contorno, liga um cartão a ela por uma linha e explica o que ela faz.
- Passos: busca; globo; métricas; linha do tempo; Parceiros/Produtos/Comparar; história; Fontes e método.
- No celular, os passos de partes escondidas (métricas e linha do tempo da entrada) são pulados.
- Controles: Próximo, Voltar e Pular. Setas e Esc também funcionam.
- O cartão é um `role="dialog"` que recebe o foco. Com movimento reduzido, sem transições.
- A medição conta `acao/guia`.

**Verificado:** Chromium sem tela, em 1440×900 e 390×844 no tema claro e em 1280×760 no escuro.
- Nenhum cartão sai da tela, e a segunda visita não abre o guia sozinha.
- Esc fecha o guia.
- Sem erros e sem rolagem horizontal.

### D73 · 16/11/2026 · Revisão de desempenho, bugs e segurança
**Pedido do dono:** revisar desempenho, bugs e segurança dos dados antes de divulgar o projeto.

**O que foi verificado e estava bem:**
- **Injeção pelo endereço:** 21 endereços maliciosos ou inválidos no `#` (HTML e script em `prod`, `pais`, `a`, `m`, `aba`, `ano`, `embed`…). Nada foi executado: o texto vindo da URL é sempre escapado.
- **Repositório:** sem tokens, chaves ou e-mail pessoal versionados. As séries da Macrodados não estão no git (`data/` e `privado/` ignorados). O build público continua passando por `verificar()`.
- **Desempenho (Chromium, servidor local):**
  - a página carrega em menos de 1 s, e o primeiro texto aparece em cerca de 0,1 s;
  - trocar de país leva cerca de 70 ms (95% abaixo de 110 ms);
  - 29 anos seguidos no slider levam 0,8 s;
  - depois de 90 trocas de tela, memória e número de nós não crescem, e os gráficos antigos são descartados.
- **Links:** nas páginas estáticas, todos os 76 mil links internos existem.

**Corrigido:**
- `#prod=__proto__` ou `#prod=constructor` derrubavam a tela, porque o nome casava com propriedades do objeto. Agora o endereço só aceita código SH4 de 4 dígitos ou grupo `g-…`; o resto vira aviso.
- `#pais=BRA` tinha o título "Brasil e o Brasil"; agora é "O Brasil e o mundo".

**Reforçado:**
- **Integridade dos scripts de fora (SRI):** globe.gl, topojson e ECharts são carregados com o hash sha384 do arquivo publicado no npm, e o contorno dos países (`world-atlas`) é buscado com `integrity`. Se o CDN entregar outro arquivo, o navegador recusa.
  - O ECharts passou do cdnjs para o jsDelivr, que serve o arquivo exato do pacote npm. Os hashes foram calculados dos pacotes oficiais baixados do registro do npm.
- **Política de conteúdo (CSP)** no atlas e nas páginas estáticas: scripts só do próprio site e do jsDelivr; dados só do próprio site, do jsDelivr e da medição (GoatCounter); fontes só do Google Fonts; sem plugins, formulários ou `<base>`. `referrer` ficou em `strict-origin-when-cross-origin`.
- **CSV:** células de texto que começam com `=`, `+`, `-` ou `@` ganham um apóstrofo, para a planilha não as tratar como fórmula.
- **Site publicado:** deixa de levar `dados/mundo.*` e `dados/noticias.*`, que a página não usa desde D53.

**Testado depois:** sem violações da política de conteúdo e sem erros em 1440×900 e 390×844.
- Globo, gráficos, bandeiras, PNG, tema, slider, comparação, lista sem WebGL e guia continuam funcionando.
- A medição continua contando.

**Fica para depois (não mudado):**
- **Ações do GitHub:** estão fixadas por versão (`@v5`), não por commit; fixar por SHA protege mais, mas pede atualização manual.
- **CSP:** ainda permite script inline (`'unsafe-inline'`), porque a página é um arquivo só.
- **`produtos.js`:** 1,4 MB, mas cerca de 300 KB com a compressão do GitHub Pages; é carregado logo na entrada para a história da soja e poderia esperar a rolagem.

### D74 · 16/11/2026 · O repositório passa a ser só o atlas rotzx (v1.0.0)
**Pedido do dono:** "não pretendo voltar para os outros, apenas seguir com o rotzx". Apagar o nome antigo (econatlas), a newsletter
(rotzOn) e o que não é o atlas.

**Removido (continua no histórico do git; último commit com tudo: `081a87c`):**
- **Nome antigo e newsletter:** o atalho do nome antigo (`econatlas/`, D35) e a newsletter (`rotzon/`).
- **Radar econômico e setorial (D1–D27):** `rotzx/forecast/`, `rotzx/analysis/`, `rotzx/providers/` (BCB, IBGE, Focus, Macrodados,
  SIGET, CKAN, leilões), `storage`, `quality`, `transforms`, `payloads`, `registro.py`, `catalog.py`, o registro de previsões
  (`registro/`), o site antigo (`web/`) e o servidor FastAPI (`api.py`, `rotzx servir`).
- **Radar de transmissão (D28–D37):** `rotzx/intelligence/`, `historico/`, `avaliacoes/`, catálogos e o workflow `radar-siget.yml`.
- **Globo v1 e notícias pausadas (D38–D45):** `rotzx/mundo/build.py`, `gdelt.py`, `rss.py`, `paises.py` e `dados/mundo.*` e
  `dados/noticias.*`. A página não usava nada disso desde a D53.
- **Testes e documentos dessas frentes:** os testes correspondentes e `docs/01`–`08`.

**Mudou:**
- **CLI:** fica com `mundo-atualizar`, `detalhe-gerar`, `detalhe-validar`, `mundo-codigos` e `publicar`.
  - `mundo-atualizar` faz o retrato, o antigo `--historico`.
  - Antes, baixa a versão mais recente da ONU e da UCDP; esse download ficava no globo v1 e foi para `onu.baixar` e `conflitos.baixar`.
    Se falhar, vale a cópia guardada e o erro vai para `falhas`.
- **Build (`public_build.py`):** só o atlas. Saem o modo `--completo` e o verificador de séries da Macrodados, porque não há mais séries
  pessoais no projeto. Fica a marca que impede apagar pasta alheia.
- **Workflows:**
  - `rotina-mensal.yml` virou `publicar.yml`: à mão; testes, `detalhe-validar`, build e deploy. Sem agendamento, sem BCB/IBGE e sem
    commit de registro; `contents: read`.
  - `globo.yml` virou `dados.yml`: à mão; testes, `mundo-atualizar` e, se pedido, `detalhe-gerar`, com commit dos dados.
- **Dependências:** `requirements.txt` fica com pytest, pycountry e Pillow (saem pandas, numpy, scipy, statsmodels, patsy, fastapi,
  uvicorn, openpyxl e httpx).
- **Docs:**
  - `README`, `PROJETO`, `PROMPT`, `CLAUDE.md` e o `LEIAME` do atlas foram reescritos só sobre o atlas;
  - as regras de Macrodados e de notícias saíram das regras ativas;
  - fica a regra de nada de uso pessoal no repositório.
- **Versão:** 1.0.0.

**Verificado:**
- O pytest passa, só com os testes do atlas.
- `detalhe-validar` passa.
- O site gerado tem os mesmos arquivos de antes, menos `dados/mundo.*` e `dados/noticias.*`, e o mesmo `index.html`.
- No Chromium sem tela, em 1440×900 e 390×844: sem erros e sem violação de CSP.
- Uma instalação limpa com o `requirements.txt` novo passa nos testes e gera o site.

### D75 · 16/11/2026 · Guia passo a passo alinhado e com a página parada por baixo
**Problema (visto pelo dono no site):** o guia "não acompanha a página e fica desalinhado quando interage".

**Causa:**
- Com o guia aberto, a página continuava viva por baixo.
  - No celular, rolar levava o elemento destacado para fora da tela, e o balão ficava solto.
  - No desktop, rolar a coluna trocava a cena da história, e o globo mudava atrás do guia.
- Clicar e arrastar o globo também passava para a página.
- Destaque e balão andavam com animação de 0,25 s, e a rolagem até o alvo era suave, então o destaque corria atrás do elemento.

**Correção:**
- **Página parada:** enquanto o guia está aberto, a camada escura segura cliques, toques, roda do mouse e as teclas de rolagem. Clicar fora devolve o foco ao cartão, e o Tab fica dentro dele. Ao fechar, tudo volta ao normal.
- **Destaque preso ao elemento:** a posição é recalculada a cada quadro enquanto o guia está aberto, e só mexe na tela quando algo muda (fonte que carrega, janela que muda de tamanho, globo que redimensiona). Sem animação de posição; o cartão só aparece com um esmaecer curto.
- **Rolagem até o passo:** feita na hora, sem animação. Elemento maior que a tela é levado pelo topo.
- **Passos:**
  - "Leia a história" destaca a manchete, e não o bloco inteiro, que no celular era maior que a tela.
  - No último passo, sai "Pular o guia" e os botões não quebram linha.
  - Se o elemento de um passo sumir, o guia fecha em vez de apontar para o nada.
  - O ▶ da linha do tempo para ao abrir o guia.

**Verificado:** Chromium sem tela, em 1440×900, 1024×700 e 390×844. Logo depois de rolar, apertar PageDown, clicar fora, avançar, voltar e redimensionar (medido a 60–80 ms de cada ação):
- o destaque coincide com o elemento, com 0 px de diferença;
- o cartão fica dentro da tela e não cobre o destaque;
- a página não rola e a cena da história não muda;
- depois de fechar, a rolagem volta a funcionar;
- sem erros.

### D76 · 24/11/2026 · rotzx Pro: plano do serviço pago e teste da API mensal
**Pedido do dono:** planejar a parte paga do projeto, para empresas e produtores.

**Decisões do dono:**
- o serviço se chama **rotzx Pro**, sem slogan;
- o tema de cada trabalho vem da demanda do cliente: cada contratação é um estudo com análise focada no que ele pediu;
- o começo é simples, com entrega por e-mail e cobrança por plataforma pronta;
- a formalização (CNPJ) é etapa do plano.

**Plano:** em [`docs/PRO.md`](PRO.md). Resumo:
- **Serviços:** diagnóstico (avulso), acompanhamento mensal do mesmo recorte (assinatura) e sob medida.
- **Kit automático:** monta dados, tabelas e gráficos de cada recorte; o trabalho manual é a análise.
- **Fases:** 0 valida, com página, briefing, estudo-amostra e conversas; 1 constrói o kit, em repositório privado; 2 cria área do cliente e alertas; 3 traz API e licenças.
- **Fora do repositório público:** dados de clientes, briefings e o código do Pro.

**Teste da API (spike), 24/11/2026:** com `monthDetail` e `metricKG` ligados e filtro por SH4, a API do Comex Stat devolve mês e kg líquido. O detalhe pode ser por:
- país (`noPaispt`);
- UF (`noUf`);
- via (`noVia`);
- unidade da Receita, isto é, porto ou aeroporto (`noUrf`);
- NCM de 8 dígitos (`coNcm`, `noNcmpt`).

**Âncora:** a soma dos 12 meses de 2025 da soja (SH4 1201) para a China é US$ 34.505.104.723, igual ao total anual publicado no atlas; o total do produto com país identificado também bate (US$ 43.535.950.700).

**Cobertura:** 2026 já tem dado de janeiro a outubro.

**Ainda não muda nada no site público.**

### D77 · 24/11/2026 · rotzx Pro, Fase 0: página, briefing e estudo-amostra
**Pedido do dono:** começar a Fase 0 do plano (D76), com briefing por Google Forms e estudo-amostra sobre fertilizantes.

**O que entrou:**
- **`rotzx/pro/`:** coleta mensal no Comex Stat (mês, kg, país, UF, porto/aeroporto, via e NCM, filtro por SH4, cache em `data/fontes/pro/`), indicadores puros (fatia com denominador, p.p., US$/t, efeito preço × volume exato, dependência) e relatório em HTML → PDF pelo Chromium sem tela, com gráficos em SVG gerados em Python e a identidade do atlas.
- **Estudo-amostra** "De quem o Brasil compra fertilizantes, e o que mudou em 2026" (SH4 3101–3105, importação, 2024, 2025 e jan–out 2026 contra jan–out 2025), 9 páginas, em `prototipos/globo/pro/estudo-fertilizantes.pdf`, pelo comando `rotzx pro-amostra`. A interpretação fica num bloco separado, "Leitura do analista", marcado como interpretação.
- **Página `/pro/`** (o que é, para quem, exemplos de perguntas, serviços sem preço, como funciona, link para a amostra, aviso de que não é recomendação) e **política de privacidade `/pro/privacidade/`** (LGPD: dados, finalidade, 12 meses de guarda, exclusão), geradas no build no estilo das páginas estáticas, com a mesma CSP e medição; `/pro/` e `/pro/privacidade/` entram no sitemap.
- **Links:** "Pro" no cabeçalho do atlas (escondido no modo incorporado), no rodapé do atlas e na navegação das páginas estáticas.
- **Briefing:** as 13 perguntas do Google Forms estão em `docs/PRO.md`; o dono cria o formulário. Até lá, o botão aponta para o LinkedIn.

**Conferência:** a soma mensal de 2025 por fornecedor bate com o total anual do grupo publicado no atlas (teste em `tests/test_pro.py`). Chromium sem tela em 1440×900 e 390×844: `/pro/`, `/pro/privacidade/` e o atlas sem erros e sem violação de CSP, sem rolagem horizontal.

**Publicação:** só depois do link do formulário e da revisão do PDF pelo dono.

### D78 · 24/11/2026 · Página rotzx Pro refeita e tema contínuo nas páginas estáticas
**Pedido do dono:** a página `/pro/` abria sempre no tema do sistema, sem botão, quebrando a continuidade com o atlas. O visual era texto corrido, o público parecia só empresa e o rodapé herdado ("sem atualização em tempo real") contradizia o acompanhamento mensal.

**Tema (todas as páginas estáticas, porque o molde é um só):**
- `_pagina` usa os mesmos tokens e seletores do atlas (`data-theme` + `prefers-color-scheme`);
- lê a escolha `rotzx-tema` num script no `<head>`, antes do CSS, sem flash;
- ganha o botão de tema do atlas, com a mesma lógica: alterna claro ↔ escuro e grava a escolha; no celular fica na linha da marca;
- a CSP não muda.

**Página `/pro/` (CSS próprio, só nela):**
- hero em duas colunas, com o card "O que o Pro abre além do atlas gratuito" (NCM 8 dígitos, UF, porto/aeroporto e via, mês a mês com kg, preço médio US$/t, preço × volume; tudo conferido na API em D76);
- público explícito: pessoas físicas, MEIs, pequenos negócios e autônomos (pesquisadores, jornalistas, consultores), produtores e cooperativas, empresas e entidades;
- três planos em cards com badge de entrega, com o Diagnóstico destacado como ponto de partida;
- passos numerados 01–04;
- card de prévia do estudo-amostra, que abre o PDF em nova aba;
- faixa final com o pedido.

**Copy:**
- empresa e cargo são opcionais no formulário;
- escopo, prazo e valor chegam por e-mail em até 2 dias úteis, antes de qualquer compromisso;
- escopos enxutos para perguntas pontuais;
- licença do atlas × Incorporar: a licença traz a marca do cliente no lugar da do rotzx e recortes do setor ou estado; os créditos das fontes continuam visíveis.

**Rodapé das páginas Pro:** a data fixa se refere ao retrato público do atlas gratuito; os estudos usam a base mensal mais recente publicada pelo MDIC no Comex Stat.

**Privacidade:** empresa e cargo opcionais; vale para pessoa física; link de volta ao Pro.

**Conferência:** Chromium sem tela, sistema claro e escuro × escolha clara e escura, sem flash.
- **Continuidade de tema:** atlas → `/pro/`, `/pro/privacidade/` e `/pais/` mantêm o tema; o botão alterna e o atlas segue a nova escolha.
- **Tamanhos:** 1440×900 e 390×844 sem rolagem horizontal e sem violação de CSP.
- **Links:** formulário, PDF (200, nova aba), privacidade e volta ao atlas.

### D79 · 24/11/2026 · Acabamento editorial e microinterações na página rotzx Pro
**Pedido do dono:**
- estética editorial moderna, limpa, tipográfica e com respiro;
- animações elegantes, sem pesar nem exagerar;
- copy, links e tema iguais.

**Cabeçalho (todas as páginas estáticas, porque o molde é um só):**
- **Logo:** o logo completo do atlas (ícone + texto) volta ao cabeçalho. O build extrai o SVG do `index.html` do atlas para `logo.svg` (uma fonte só) e as páginas o usam como máscara CSS em `currentColor`: a cor segue o tema, com um arquivo só em cache (inline em 940 páginas seriam cerca de 14 MB).
- **Navegação:**
  - sem sublinhado, com hover em pílula;
  - item da seção atual com `aria-current="page"` e traço animado em `--accent`;
  - no celular, uma linha com rolagem horizontal que abre já mostrando o item ativo.

**Página `/pro/` e privacidade:**
- **Superfícies:** cards com elevação tonal (`--card` sobre `--bg`), borda quase invisível, raio de 14px e sombra só no destaque e no hover.
- **Respiro e tipografia:** respiro de 72–120px entre seções; h1 até 60px; linhas de 58–62ch.
- **Planos:**
  - os selos viram metadado em caixa alta acima do título, sem cara de botão;
  - "Ponto de partida" fica sobre a borda do card;
  - a nota sobre o Incorporar sai do card Sob medida para um callout abaixo da grade, com a mesma copy;
  - os três cards ficam equilibrados.
- **Prévia real do estudo:**
  - em vez da folha abstrata, a capa e a página dos maiores fornecedores do PDF real, em leque;
  - são miniaturas WebP com cerca de 30 KB no total, geradas por `rotzx pro-amostra` com `pdftoppm`;
  - selo "PDF · 9 páginas", com o número conferido no teste contra o PDF.
- **Privacidade:** em cartão de leitura de 68ch.

**Movimento (CSS e um `IntersectionObserver` de cerca de 0,6 KB, só na página Pro):**
- **Hero:** entrada escalonada com fade e subida de 12px, a cada 75ms; os recortes do card acendem em sequência e reagem ao hover com uma dica (`title`); o card brilha na borda.
- **Revelação ao rolar:** uma vez só, apenas nos blocos abaixo da dobra (sem flash e sem CLS).
- **Como funciona:** a linha dos passos cresce da esquerda para a direita (de cima para baixo no celular) e os círculos 01–04 se preenchem em sequência.
- **Microinterações:** setas dos CTAs deslizam; cards de plano sobem 4px; "Ponto de partida" pulsa 3 vezes e para.
- **Sem animação quando não deve:** com `prefers-reduced-motion: reduce`, nada se move; sem JS, tudo aparece.

**Conferência (Chromium sem tela):**
- **Tamanhos e temas:** 1440×900, 390×844 e 375×812, nos temas claro e escuro, sem erros, sem violação de CSP e sem rolagem horizontal durante as animações.
- **CLS:** 0,000–0,005 na página Pro. A privacidade no celular fica em 0,024, que vem da troca de fonte do Google Fonts (`display=swap`): isso já acontecia nas páginas de país (0,02), não vem das animações e fica abaixo do limite "bom" de 0,1.
- **Movimento reduzido:** nenhum elemento escondido ou deslocado; sem JS, tudo visível.
- **Tema:** contínuo, do atlas escuro a `/pro/` e à privacidade.
- **Links:** formulário, PDF em nova aba, miniaturas, logo e privacidade respondem 200.

### D80 · 24/11/2026 · Estudo-amostra v2: de descritivo a decisório, e destaque do Pro no atlas
**Pedido do dono:**
- o estudo de fertilizantes descrevia, mas não ajudava a decidir; deve mostrar por que alguém pagaria pelo Pro;
- no atlas, o "Pro" precisa de mais destaque que uma palavra solta.

**Correções:**
- **Concentração:** a tabela de concentração tem jan–out/2025, o mesmo par citado no resumo (55,9% → 49,1%). Um teste garante que o número do resumo está na tabela.
- **Via aérea:** jan–out/2026 tem US$ 320 mi (623 mil t) declarados como via aérea, contra US$ 1,4 mi em todo o ano de 2025.
  - 92% desse valor foi desembaraçado em unidades da Receita de portos marítimos, em lotes de milhares de toneladas, e cresce mês a mês.
  - É tratado como provável erro de registro: o dado fica como a fonte publica, com nota e evidência, e as análises de porto e frete usam a unidade da Receita.
- **Acentos:** URF e via ganham acento por um dicionário explícito (`rotzx/pro/nomes.py`); o que estiver fora dele não é chutado.
- **NCM:** nome curto legível nas tabelas e texto oficial completo no apêndice; o "…" sumiu.

**Método:**
- **Volume × preço × mix:** a variação de valor é decomposta em volume, preço (dentro de cada NCM) e mix (composição), no total e por fornecedor. A soma é exata (`indicadores.decompor`, com `assert` e teste). Item novo entra só no mix; valor sem peso fica numa parcela à parte.
- **Resultado:** o preço médio subiu 12,6%, dos quais +13,9 p.p. vieram do preço e −1,3 p.p. do mix. A alta é de preço; o mix puxou para baixo, sobretudo pela China.

**Seções novas:**
- preço por produto e origem;
- referência internacional pelo Pink Sheet do Banco Mundial (CC BY 4.0), com o KCl comparado em CIF contra o CFR Brasil e os outros produtos em FOB;
- dependência por NCM com HHI;
- calendário com volume mensal e acumulado por ano;
- frete por tonelada por origem e por porto, com frete, seguro e CIF da API do Comex Stat;
- contexto de fornecimento: Ormuz, China, cotas da Rússia, tarifa da UE, só com fonte datada e confirmada em mais de uma publicação, marcado como contexto e não causa;
- leitura por perfil;
- 3 sinais para o próximo mês, com limiar;
- o que o diagnóstico inclui.

**Coleta:** três consultas cruzadas por ano (país × NCM, URF × via, UF), com mês, kg, frete, seguro e CIF. Os totais das três são iguais em cada ano.

**Rede:** `thedocs.worldbank.org` foi liberado na rede do ambiente para o Pink Sheet. Os sites de notícia do contexto não são alcançáveis daqui; os itens foram confirmados pelos resultados de busca e têm os links citados.

**Entregáveis:**
- `estudo-fertilizantes.pdf` (12 páginas);
- `estudo-fertilizantes.xlsx` (13 abas, com fonte e data em cada uma);
- miniaturas da capa e da página 3;
- a página /pro/ atualizada (seções, páginas e link da planilha);
- `openpyxl` fixado em `requirements.txt`.

**Atlas:** o link do Pro vira uma pílula com ícone e etiqueta "PRO" e um brilho que passa uma vez (sem movimento com `prefers-reduced-motion`). No celular aparecem só o ícone e a etiqueta, e "Fontes e método" vira "Fontes" (o nome completo fica no `aria-label`), para o cabeçalho caber numa linha.

**Conferência:**
- testes de âncoras e totais cruzados;
- decomposição;
- nomes;
- rigor do HTML;
- planilha;
- revisão visual das 12 páginas renderizadas;
- Chromium em 1440×900 e 390×844 no atlas e na /pro/, sem erros e sem violação de CSP.

### D81 · 24/11/2026 · Pro "redondinho": motor de estudos, amostra de café, escopo sem preço, "Quem faz" e selo rotzx PRO
**Pedido do dono:**
- deixar o Pro pronto antes de divulgar: "Quem faz", escopo sem preço e uma segunda amostra, do lado da exportação (café);
- feedback visual: o "Pro" do atlas sem personalidade, o card do Pro "meh", o item "rotzx Pro" das páginas estáticas xoxo e o "ROTZX PRO" pequeno acima do título.

**Motor de estudos:**
- **Separação:** `rotzx/pro/estudo.py` (cálculo, HTML, planilha e miniaturas) e um `Recorte` por estudo em `rotzx/pro/amostras/` (fertilizantes, café).
- **Rótulos pelo fluxo:** importação fala em fornecedor e origem; exportação, em destino. Frete, seguro e CIF só existem na importação.
- **Comando:** `rotzx pro-amostra [--estudo …]`.
- **Não regressão:** o PDF de fertilizantes sai com o texto idêntico ao de D80 (conferido com `pdftotext`).
- **Miniaturas:** passam a se chamar `estudo-<slug>-pN.webp`.

**Amostra de café** ("Para onde o Brasil vende café, e o que mudou em 2026", 11 páginas):
- **Recorte:** SH4 0901 mais as NCMs 2101.11 (café solúvel e extratos), filtradas dentro da 2101, que também tem chá e mate. Por isso as três consultas cruzadas incluem a NCM.
- **Âncora:** a soma de 2025 das NCMs 0901 = item 0901 do atlas.
- **Referência:** arábica e robusta do Pink Sheet (indicadores da OIC, convertidos de US$/kg para US$/t). Como a NCM do café cru junta arábica e conilon, a comparação é com a faixa entre as duas.
- **Contexto, com fontes datadas:** tarifa adicional dos EUA e isenção do café em 20/11/2025 (o solúvel ficou de fora); adiamento da EUDR para 30/12/2026; expectativa de safra ampla em 2026/27.
- **Leitura:** a receita caiu por preço (−7,9 p.p. no preço médio), com volume estável e embarques concentrados no segundo semestre.

**Página /pro/:**
- **Exemplos:** dois cards de amostra ("Exportação" e "Importação"), cada um com prévia real, páginas, PDF e .xlsx.
- **Escopo:** "parte de tudo o que está nas amostras e vai além", sem preço.
- **"Quem faz":** rascunho com lacunas (`QUEM_FAZ`), escondido até o dono completar.

**Visual:**
- **Selo "rotzx PRO":** o símbolo X e a palavra do logo do atlas, mais a etiqueta PRO, com animação curta: o X gira e aparece, a palavra desliza, a etiqueta cai no lugar, um brilho passa e, no hover, o X gira 90°. Sem animação com `prefers-reduced-motion`.
  - No atlas, via `<use>` dos dois desenhos do logo.
  - Nas páginas estáticas, via máscara de `logo.svg`. No celular, só o X e a etiqueta; a navegação rola até o item ativo e não encolhe a pílula.
  - Substitui o kicker "ROTZX PRO" no topo da /pro/ e o link "rotzx Pro" da navegação das páginas estáticas.
- **Card do Pro:** fundo verde profundo nos dois temas e grade sutil; os recortes acendem em dourado em sequência e reagem ao hover.

**Conferência:**
- 56 testes, entre eles âncora do café, totais cruzados, rigor do HTML, amostras e miniaturas da /pro/, e lacunas do "Quem faz" que nunca chegam à página;
- revisão visual das 11 páginas do café;
- Chromium em 1440×900 e 390×844, nos temas claro e escuro, no atlas, na /pro/ e nas páginas de país: sem erros, sem violação de CSP e sem rolagem lateral.

**Revisão do café no mesmo dia (pedido do dono: "muito cru e pouco direcionado"):**
- **Público e pergunta, escolhidos pelo dono:** cooperativa e produtor; "Quem paga mais pelo café brasileiro, e o que mudou em 2026" (10 páginas).
- **Unidade:** US$ por saca de 60 kg e sacas, a unidade de quem vende café.
- **Seções próprias** (gancho `secoes` do motor):
  1. quem paga mais, com o prêmio de cada destino com 1% ou mais do volume sobre a média do Brasil;
  2. o prêmio mês a mês dos 4 maiores compradores;
  3. arábica × conilon pelo estado produtor, com a produção por espécie da Conab (3º levantamento de 2026, gov.br, baixado e lido na fonte);
  4. quando vender: o preço por saca mês a mês, por ano;
  5. para onde foi o volume;
  6. café solúvel e a tarifa americana.
- **Contexto:** ganha a safra 2026 da Conab.
- **Nota:** o preço por destino mistura preço e tipo (arábica ou conilon).
- **Gancho `grandes`:** os números da capa são próprios do estudo (preço por saca, sacas e valor).
- **Data da coleta:** o motor passa a imprimir a data das consultas em cache (a data em que os dados foram de fato coletados), não a data de geração do PDF.

### D82 · 25/11/2026 · Estudo do café v3: prêmio por tipo, R$/saca, relação de troca e ressalvas
**Pedido do dono:** as quatro melhorias propostas para o estudo do café.

**O que entrou:**
- **Prêmio por tipo:**
  - nova consulta destino × estado produtor × NCM (`pais_uf_ncm`);
  - os estados são agrupados pela produção por espécie da Conab: arábica = Minas Gerais, São Paulo e Paraná (74% do volume); conilon = Espírito Santo e Rondônia (21,5%); a Bahia, de produção mista, e os estados menores ficam fora das duas contas;
  - o prêmio de cada destino é calculado sobre a média do próprio grupo;
  - **Resultado:** no arábica os prêmios ficam entre cerca de −3% e +6% (os EUA, maior comprador, pagaram −2,8%); os −30% de México e Colômbia no café misturado vinham do tipo;
  - uma página explica por que separar e diz que ainda é aproximação.
- **R$/saca:** PTAX de venda do Banco Central (média mensal, `rotzx/pro/cambio.py`, fonte nova). Em real, a saca caiu 15,4% (em dólar, 7,3%), porque a PTAX média caiu de 5,63 para 5,15. Sem rede, o estudo sai só em dólar.
- **Relação de troca:** sacas de café cru (US$/saca FOB) por tonelada de KCl e de ureia importados (US$/t CIF), mês a mês, a partir das consultas do estudo de fertilizantes. KCl: de 0,86 para 1,07 saca/t (+23,5%). A nota diz que CIF no porto e FOB de exportação não são os preços na fazenda.
- **Ressalvas:**
  - o Comex registra o mês do embarque, não o do contrato;
  - 2026 é comparado com 2024, também de alta bienalidade segundo a Conab (citação do boletim).
- **Gráfico do prêmio mês a mês:** em % sobre a média do mês, com eixo simétrico e linha do zero (`linhas_mensais` aceita valores negativos; os gráficos sem negativos saem iguais).
- **PDF:** 11 páginas. As tabelas por destino foram para a planilha (abas C1 por tipo e C1 com todo o café cru); C3 ganha o preço em R$; C4 traz a relação de troca.

**Conferência:**
- âncora destino × estado = destino × NCM;
- prêmio sobre a média do grupo;
- relação de troca = CIF ÷ FOB;
- PTAX sem rede devolve vazio (fixture);
- o PDF de fertilizantes segue com o texto idêntico;
- revisão visual das 11 páginas.

### D83 · 26/11/2026 · Fase 0 do rotzx Pro concluída
**Pedido do dono:** finalizar a fase.

**Entregue e publicado (D76 a D82):**
- página `/pro/`, privacidade e formulário de briefing;
- estudos-amostra de fertilizantes (importação) e de café (exportação, para cooperativas e produtores), cada um com PDF e planilha;
- motor de estudos reaproveitável;
- selo "rotzx PRO";
- fontes novas: Pink Sheet do Banco Mundial, PTAX do Banco Central e Conab.

**Pendente com o dono:** "Quem faz", formalização (CNPJ), as primeiras conversas e os primeiros diagnósticos, a decisão sobre preço, a divulgação e a revisão dos textos de interpretação. A lista e o critério de entrada na Fase 1 (3 a 5 diagnósticos pagos e 2 interessados em Acompanhamento, em repositório privado) estão em `docs/PRO.md`.

O site não muda com esta decisão; é só registro.

### D84 · 27/11/2026 · Quatro correções e busca unificada no cabeçalho
**Pedido do dono:** corrigir quatro problemas e transformar a busca do cabeçalho em busca de países e produtos.

**Correções:**
1. **Gráfico da seção 1 (Concentração) sumia ao trocar o tema.**
   - Antes: a troca destruía e recriava todos os gráficos com animação de entrada, em que a linha é revelada por um recorte. Uma animação interrompida deixava a linha invisível até o próximo redesenho.
   - Agora: a troca atualiza cada gráfico no lugar (mesma instância, opções novas, `notMerge`) e sem animação (`redesenhoTema`).
   - Teste: quatro trocas seguidas; a cor da linha muda na hora e o recorte fica completo.
2. **Selo "rotzx PRO" vazio nas páginas estáticas.**
   - O primeiro quadro da animação de entrada deixava o X, a palavra e a etiqueta invisíveis; num navegador que não roda a animação, sobrava a pílula vazia.
   - Agora a animação só começa quando um script liga a classe `anima-pro` (no atlas e nas páginas estáticas), e os quadros iniciais nunca ficam totalmente invisíveis.
   - Sem script, o selo fica parado e legível.
3. **Pílulas da aba Produtos abriam no fluxo anterior.**
   - O clique agora aplica o fluxo predominante do produto no ano (`fluxoPred`: o maior valor entre exportação e importação).
   - Soja, petróleo, minério e carnes abrem em exportações; fertilizantes, telefones, medicamentos e veículos, em importações.
   - O fluxo vai para a URL.
4. **Bandeira de Essuatíni em cinza.**
   - O código (SZ) e o arquivo (`sz.svg` no flag-icons 7.5.0) estão certos; o retângulo cinza aparece quando o download do CDN falha.
   - Agora, se o jsDelivr falhar, a bandeira é pedida ao unpkg (mesmo pacote e versão) antes de virar retângulo vazio; vale para todas as bandeiras.
   - A CSP do atlas ganhou `https://unpkg.com` em `img-src`.

**Busca unificada:**
- **Campo:** placeholder "Buscar país, território ou produto…".
- **Resultados:** dois grupos com cabeçalho, "Países e territórios" (com bandeira) e "Produtos (SH4)" (nome e código), até 6 de cada.
- **Produtos:** casam por início de palavra no nome e no texto oficial, ou pelo código SH4 (prefixo); ignora acentos e maiúsculas; os dados de produtos carregam sob demanda na primeira busca.
- **Teclado:** ↑ ↓ Enter Esc (os cabeçalhos de grupo não são selecionáveis).
- **Destino:** produto abre `#ver=produto&m=prod&prod=<SH4>` com o fluxo predominante; país abre o perfil.
- **Guia:** o passo da busca foi atualizado.

**Conferência:**
- Chromium em 1440×900 e 390×844, sem erros e sem violação de CSP.
- Buscas por Alemanha, Soja, 1201, Fertilizantes e "sao" (sem falsos positivos).
- Selo legível nos dois temas, sem script e nos primeiros milissegundos.
- Pílulas abrindo no fluxo certo.
- Essuatíni com falha simulada no CDN.

**Pendente, de fora:** 6 testes do Pro dependem da lista de países consultada ao vivo na API do Comex Stat, que em 26 e 27/11/2026 respondeu 503 e depois certificado autoassinado. Os outros 52 passam.

### D85 · 04/12/2026 · Limpeza de código sem uso
**Pedido do dono:** tirar do rotzx o que não é útil. Nada do que saiu era chamado (conferido com grep e pyflakes).

**O que saiu:**
- `rotzx/mundo/onu.py`: a função `alinhamento()` e o `Optional` do import de `typing`.
- `rotzx/mundo/omc.py`: a constante `URL_TABELAS`.
- `rotzx/pro/relatorio.py`: a função `nome_urf()`, o `import re` (que ficou sem uso) e o parâmetro `titulo_eixo` de `linhas_ano()`.
- `rotzx/pro/estudo.py`: o campo `licencas_extra` de `Recorte`, o import `date` e a variável `padrao`.
- `prototipos/globo/index.html`: a regra CSS `.titulo-sec`.

**Branches remotas:** `atlas-fluxo-dinamico`, `claude/magical-knuth-rfhjxu` e `claude/rotzon-newsletter-launch-ibimcq` são apagadas se não tiverem nada fora da `main`.

**Conferência:** 52 testes passam (6 do Pro seguem pulados, como em D84).

### D86 · 13/12/2026 · O Pro sai do site; no lugar, um botão para o portfólio
**Pedido do dono:** tirar o rotzx Pro do site, porque ficava sem nexo no atlas, e pôr no lugar um botão para o portfólio dele (https://lcgalera.github.io/). Os estudos de caso (café e fertilizantes) continuam, mas vão para o portfólio.

**O que mudou:**
- **Atlas (`prototipos/globo/index.html`):** o selo "rotzx PRO" do cabeçalho virou o botão "Portfólio ↗", com as cores do antigo selo e sem animação (some no modo incorporado, como o selo). No rodapé da história, "rotzx Pro: análise sob demanda" virou "Portfólio", ao lado de LinkedIn e GitHub. Saiu a classe `anima-pro`.
- **Páginas estáticas (`rotzx/mundo/paginas.py`):** o item "rotzx Pro" da navegação virou o mesmo botão para o portfólio, e o rodapé ganhou o link "Portfólio". Saiu a chamada que gerava as páginas do Pro.
- **Build (`rotzx/public_build.py`):** a pasta `prototipos/globo/pro/` não vai mais para o site, e `/pro/` e `/pro/privacidade/` viram redirecionamentos para o portfólio, para links antigos não quebrarem. O sitemap não lista mais o Pro.
- **Saiu `rotzx/pro/pagina.py`** (gerador da página `/pro/` e da privacidade) com os quatro testes dela. O motor dos estudos (`rotzx/pro/`), o comando `pro-amostra` e os arquivos dos estudos em `prototipos/globo/pro/` ficam no repositório; um teste novo confere que os PDFs, as planilhas e as miniaturas continuam lá.
- **Documentação:** `docs/PRO.md` ganha um aviso no topo; `docs/PROJETO.md`, `README.md` e `CLAUDE.md` acompanham.

**Atenção:** os PDFs dos estudos ainda trazem "lcgalera.github.io/rotzx/pro" no texto; esse endereço agora leva ao portfólio.

**Conferência:** 50 testes passam (6 do Pro seguem pulados, como em D84 e D85), entre eles um novo de build: sem selo PRO e sem estudos no site, `/pro/` redirecionando, botão no atlas e nas páginas de país. Sem Chromium no ambiente desta mudança, então a conferência visual em 1440×900 e 390×844 fica para antes de publicar.
