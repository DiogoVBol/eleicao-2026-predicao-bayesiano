# Previsão Eleitoral em Tempo Real com Inferência Bayesiana — Pet Apura (Presidência 2026)

Seminário apresentado na disciplina **MAT02034 — Métodos Bayesianos para Análise de Dados** (Departamento de Estatística / UFRGS, **Profa. Silvana Schneider**) analisando a metodologia bayesiana do projeto aberto **Pet Apura — Presidência 2026** (USP).

📥 **Apresentação completa (17 slides):** [Seminario_PetApura_Bayesiana_MAT02034.pptx](./Seminario_PetApura_Bayesiana_MAT02034.pptx)

---

## Autoria do Projeto Original (Pet Apura — USP)

- **Tutoria:** Prof. Manoel Galdino — Departamento de Ciência Política (**DCP / FFLCH-USP**)
- **Colaboração:** Prof. Victor Fossaluza — Departamento de Estatística (**IME-USP**, especialista em inferência bayesiana)
- **Equipe:** **12 estudantes de graduação da USP**, sendo **3 do curso de Estatística (IME-USP)** e **9 de Ciências Sociais (FFLCH-USP)** (PET Ciências Sociais / MEC)
- **Repositório oficial (R, Stan e Python):** https://github.com/mgaldino/petapura
- **Observatório ao vivo (2026):** https://petapura.eleicoes-pet.workers.dev/

---

## Resumo da Apresentação

### 1. O Problema: viés na ordem de chegada das urnas
Na noite da eleição, os boletins de urna divulgados pelo TSE **não chegam como uma amostra aleatória do país**. No 2º turno presidencial de **25/10/2026**, quando **15,5% das seções** haviam sido totalizadas (~2h30 antes do fim), a parcial oficial ainda apontava **Flávio Bolsonaro (50,25%)** à frente de **Lula (49,75%)**, embora o placar final consolidado tenha sido **Lula 51,79%** (499.207 de 499.248 seções).

### 2. A Ideia Central e os Dados do 1º Turno
A cada instante da apuração, o placar final projetado combina dois blocos:
- **Urnas já abertas:** votos reais já contados (certeza de 100%);
- **Urnas ainda fechadas:** projeção bayesiana urna a urna com margem de incerteza (IC 95%).

Para prever cada urna fechada, o modelo usa os dados reais da **mesma seção eleitoral no 1º turno** (ocorrido 3 semanas antes), onde a correlação histórica no TSE de 2022 (`N = 472.024` seções) alcança **$R^2 = 0{,}975$**, utilizando 4 covariáveis padronizadas por seção: votação de Lula no 1º turno ($L_i$), comparecimento ($C_i$), votos em outros candidatos ($O_i$) e brancos/nulos ($H_i$).

### 3. Modelo Hierárquico + Escala Logit Suavizada
- **Estrutura hierárquica (28 grupos):** 27 UFs + Exterior, cada grupo com sua própria curva em torno da média nacional (*partial pooling* / empréstimo de informação entre estados).
- **Transformação logit suavizada:** evita previsões fora de $[0\%, 100\%]$ em seções extremas e permite modelagem Normal linear:

$$z_i = \log\!\left(\frac{Y_i + 0{,}5}{V_i - Y_i + 0{,}5}\right)$$

### 4. Especificação Bayesiana (Teorema de Bayes)
- **Parâmetro ($\theta$ — 59 coeficientes):** 28 interceptos estaduais ($\alpha_u$), 28 inclinações estaduais ($\beta_u$) e 3 coeficientes nacionais compartilhados ($\gamma, \delta, \kappa$).
- **Verossimilhança Normal:** $z_i \mid \theta \sim \mathcal{N}(\mu_i = x_i^\top\theta,\ \sigma^2 \approx 0{,}0222)$, onde cada seção $i$ possui sua própria média esperada $\mu_i = \alpha_{u[i]} + \beta_{u[i]}L_i + \gamma C_i + \delta O_i + \kappa H_i$ (ilustrada passo a passo no Slide 9 com uma seção real de Porto Alegre/RS).
- **Priori ($\theta$):** ajustada previamente sobre as **472.024 seções de 2022** no **Stan via HMC/MCMC** (necessário devido à estrutura hierárquica e às prioris não-conjugadas Meia-Normal e $\text{LKJ}(2)$), gerando $m_{22}$ e $S_{22}$, alargada pela matriz de mudança $Q$ (correlação $0{,}80$ entre UFs):

$$\theta \sim \mathcal{N}_{59}(m_{22},\ V_0), \quad V_0 = S_{22} + Q$$

- **Posteriori conjugada em tempo real (R):** como a priori e a verossimilhança são Normais (com $\sigma^2$ fixada de 2022), a posteriori também é $\mathcal{N}_{59}(m_{\text{post}}, V_{\text{post}})$ exata — atualizada por contas matriciais em **milissegundos** em R, sem necessidade de MCMC ao vivo, combinada com um **freio quadrático nos primeiros 15%** das urnas: $w(f) = \min(1, f/0{,}15)^2$.

### 5. Linha do Tempo Real da Modelagem
1. **Antes do 1º turno (2022, Stan offline):** estima os pesos a priori $\theta \sim \mathcal{N}_{59}(m_{22}, S_{22} + Q)$.
2. **Pós 1º turno de 2026 (TSE, entradas $X$):** coleta as 499.248 fichas reais de entrada sem alterar $\theta$, gerando a projeção inicial a priori (**47,35%**; IC 95%: **43,02%–51,44%**).
3. **Noite do 2º turno (25/10/2026, R ao vivo):** os boletins reais $z_i$ atualizam $\theta$ na posteriori conjugada e recalculam todas as seções ainda fechadas (via 400 sorteios da posteriori para o IC 95%).

### 6. Resultados de 2026, Olhar Crítico e Outros Modelos
- **Antecipação da virada:** aos **15,5%** das urnas, o modelo *Com Aprendizado* já projetava **51,52%** (erro de apenas **0,27 p.p.** para o resultado final de **51,79%**), enquanto a parcial do TSE ainda marcava **49,75%**.
- **Olhar crítico (subcobertura do IC 95%):** entre 15% e 35% das urnas, o intervalo de credibilidade ficou estreito demais e o resultado final chegou a ficar fora da faixa, pois a verossimilhança assume erros independentes (~77 mil urnas) enquanto ainda persiste viés regional na ordem de chegada.
- **Outros modelos em 2026:** comparativo com **Rodrigo Mahlmeister** (Duke/USP · Estadão, precisão precoce a partir de ~2%–2,4% das urnas, porém sem código/método publicado), **PollingData** (Neale El-Dash, modelo bayesiano RW2 para pesquisas), **Alves et al. (2026)** (UPE/UFRPE, inferência ecológica em RECIMA21) e iniciativas abertas no GitHub inspiradas no *NYT Election Needle*.

---

## Estrutura dos Slides (17 Slides)

| Slide | Seção / Tema |
| :---: | :--- |
| **1** | **Capa** — Como Prever uma Eleição Antes do Fim da Apuração? |
| **2** | **Sobre o Projeto e Autoria** — Prof. Manoel Galdino (FFLCH-USP), Prof. Victor Fossaluza (IME-USP), 12 estudantes e links oficiais |
| **3** | **Passo 1 • O Problema** — Viés na ordem de chegada das urnas do TSE em 2026 |
| **4** | **Passo 2 • A Ideia Central** — Urnas abertas + projeção das urnas fechadas |
| **5** | **Passo 3 • Os Dados** — Relação 1ºT → 2ºT nos dados reais de 2022 ($R^2 = 0{,}975$) e as 4 variáveis |
| **6** | **Passo 4 • Modelo Hierárquico** — 28 grupos (UFs + Exterior) e *partial pooling* (BA vs. SC) |
| **7** | **Passo 5 • Preparando a Resposta** — Escala logit suavizada e curva em S |
| **8** | **Passo 6 • Especificação Bayesiana** — Parâmetro $\theta$ (59 coef.), Verossimilhança Normal, Priori (Stan/HMC) e Posteriori conjugada |
| **9** | **Passo 7 • Exemplo na Prática** — Cálculo completo passo a passo com seção real de Porto Alegre/RS |
| **10** | **Passo 8 • A Lógica Bayesiana** — Sequência visual: 28 retas → logit → priori $\mathcal{N}_{59}$ → posteriori conjugada |
| **11** | **Passo 9 • Linha do Tempo Real** — Antes do 1ºT (2022) → Pós 1ºT ($X$ de 2026) → Noite do 2ºT |
| **12** | **Passo 10 • De 2022 para 2026** — Matriz de mudança $Q$ e correlação 0,80 entre estados |
| **13** | **Passo 11 • Tempo Real em R** — Atualização conjugada em milissegundos + freio quadrático nos primeiros 15% |
| **14** | **Passo 12 • Dois Cenários** — *Relação de 2022* (fixo) vs. *Com Aprendizado* (dinâmico) + IC 95% |
| **15** | **Passo 13 • Resultados Reais (25/10/2026)** — Trajetória completa das 499.207 seções |
| **16** | **Passo 14 • Olhar Crítico** — Subcobertura do IC 95% por viés residual de chegada |
| **17** | **Outros Modelos e Referências (2026)** — Mahlmeister, PollingData, Alves et al. (2026), comunidade aberta e o valor do código aberto |
