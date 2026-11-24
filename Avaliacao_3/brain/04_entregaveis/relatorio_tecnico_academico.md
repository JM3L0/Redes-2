# 04. Diretrizes para o Relatório Técnico Conciso (Padrão SBRC — 4 a 6 Páginas) — 3ª Avaliação (N3)

**Disciplina:** Redes de Computadores II (2026-2)  
**Instituição:** Universidade Federal do Piauí (UFPI) — Campus Senador Helvídio Nunes de Barros (CSHNB)  
**Curso:** Bacharelado em Sistemas de Informação  
**Equipe:** João Marcos Sousa Rufino Leal (`jsousarufinoleal@ufpi.edu.br`) & Marcos Willian de Sousa e Silva (`marcos.sousa@ufpi.edu.br`)

Este documento especifica todos os requisitos formais, estruturais e teóricos do **Relatório Técnico Conciso (valendo 50 pontos na rubrica)** da 3ª Avaliação (N3).

---

## 1. 🚨 Regras Formais Estritas do Relatório na N3

1. **Formato Obrigatório:** Artigo científico no padrão da **SBRC / SBC** (`sbc.sty`, compilado em **PDF**).
2. **Limite Estrito de Extensão:** **Mínimo de 4 páginas e máximo de 6 páginas** (Seção 5, item 2 do edital: *"Relatório Técnico Conciso (PDF — mínimo 4, máximo 6 páginas)"*).
3. **Link do Vídeo na 1ª Página (Critério Eliminatório — Nota 0,0 se ausente):**
   O link público/não-listado do vídeo no YouTube (**15 a 25 minutos**, valendo 30 pontos) deve constar de forma destacada logo no bloco de endereço/identificação da **primeira página** (linha 50 de `relatorio/sbc-template.tex`, atualmente marcada com `[ESPECIFICAR: inserir URL real do vídeo no YouTube]`):
   ```latex
   \author{João Marcos Sousa Rufino Leal\inst{1} \and Marcos Willian de Sousa e Silva\inst{1}}

   \address{Departamento de Computação -- Universidade Federal do Piauí (UFPI) -- CSHNB -- Picos -- PI\\
     \texttt{jsousarufinoleal@ufpi.edu.br}, \texttt{marcos.sousa@ufpi.edu.br}
     \par\vspace{0.1cm}
     Vídeo explicativo no YouTube (15--25 min): \url{https://youtu.be/LINK_DO_VIDEO_N3}
   }
   ```

---

## 2. Estrutura Implementada (6 Páginas no Padrão SBRC)

Para cumprir rigorosamente a faixa de **4 a 6 páginas** no template SBRC sem cortes abruptos nem excesso de páginas:

### Página 1 e início da Página 2: Título, Autores, Link do Vídeo, Resumo, Abstract e Seção 1
- **Título:** *Análise Experimental de Controle de Congestionamento (TCP CUBIC vs. BBR) e Retomada de Sessão (0-RTT) em Redes Degradadas*
- **Resumo & Abstract:** Contexto, objetivos dos Blocos A e B, metodologia em Docker + `tc netem` (`iperf3` e `curl`), síntese numérica dos resultados (E01 a E06) e conclusões.
- **Seção 1 — Introdução e objetivos pedagógicos:** Contextualização da evolução da camada de transporte: a transição do controle de congestionamento baseado em perda (CUBIC) para o controle baseado em modelo (BBR), e a unificação transporte-criptografia do QUIC (1-RTT e 0-RTT) frente à pilha clássica TCP+TLS 1.3 (HTTP/2).

### Páginas 2 e 3: Seção 2 (Fundamentação teórica — Tanenbaum 6ª Ed.)
- **2.1. Controle baseado em perda (TCP CUBIC) vs. modelo BDP (TCP BBR):**
  - Equação de crescimento cúbico da janela (Tanenbaum 6ª Ed., Seção 6.5.11):
    $$W_{\text{cubic}}(t) = C(t - K)^3 + W_{\max}, \quad K = \sqrt[3]{\frac{W_{\max}\beta}{C}}$$
  - Explicação do fator de decréscimo multiplicativo ($\beta \approx 0{,}3$, contraindo a janela para $0{,}7\,W_{\max}$) e da incapacidade de distinguir perdas por congestionamento de descartes estocásticos em enlaces WAN de alto BDP.
  - Modelo do BBR (Tanenbaum 6ª Ed., Seção 6.6.2): estimativa contínua de $\widehat{\text{BtlBw}}$ e $\widehat{\text{RTprop}}$ para operar no ponto de Kleinrock ($\text{BDP} = \widehat{\text{BtlBw}} \times \widehat{\text{RTprop}}$), evitando *bufferbloat* e mantendo a vazão estável sob perdas aleatórias de 2%.
- **2.2. Handshakes de conexão e retomada de sessão no QUIC (1-RTT vs. 0-RTT):**
  - Comparação do custo em RTTs (Tanenbaum 6ª Ed., Seção 6.6.1) entre HTTPS/HTTP/2 sobre TCP+TLS 1.3 (E04: 2 RTTs de handshake + 1 RTT de requisição = 3 RTTs), HTTP/3 Cold 1-RTT (E05: 1 RTT de handshake integrado + 1 RTT de requisição = 2 RTTs) e HTTP/3 Warm / Session Resumption 0-RTT (E06: 0 RTT de handshake + 1 RTT de requisição = 1 RTT).

### Páginas 3 e início da Página 4: Seção 3 (Arquitetura do ambiente e metodologia experimental)
- Topologia Docker na sub-rede `net_bench` (`172.20.0.0/16`): `server_tcp_cc` (`172.20.0.10`, `networkstatic/iperf3`), `server_http3_quic` (`172.20.0.30`, `caddy:2.7-alpine`) e `client_bench` (`172.20.0.50`, `curlimages/curl:latest` com `curl` 8.22), todos com `cap_add: [NET_ADMIN]`.
- Configuração dos **3 Cenários `tc netem`** (Cenário 1 LAN 1ms/0%, Cenário 2 WAN 50ms/2%, Cenário 3 WAN 50ms/0%) e justificativa da simetria do atraso unidirecional ($\text{delay} = \text{RTT}/2$).
- Execução dos 6 ensaios (E01 a E06) com $N = 5$ repetições independentes via `run_n3.py` / `run_n3.sh`, limpeza de cache TCP entre rodadas do Bloco A e exportação para `data/raw/results.csv` e `results.json`.

### Páginas 4 a 6: Seção 4 (Resultados experimentais e discussão)
- **Tabela 1 (Resumo):**
  - Bloco A (E01, E02, E03): Vazão Média (Mbps), Desvio-padrão (Mbps), Retransmissões/Fluxo e **Total de Retransmissões**.
  - Bloco B (E04, E05, E06): TTFB Médio (ms) e Desvio-padrão (ms).
- **4.1 e Gráfico 1 (Bloco A):** Figura de alta resolução (300 DPI, `1.0\textwidth`) com **barras de erro (desvio-padrão)** comparando TCP CUBIC (LAN/WAN) e TCP BBR (WAN), confrontada com as **Seções 6.5.11 e 6.6.2 de Tanenbaum (6ª Ed.)**.
- **4.2 e Gráfico 2 (Bloco B):** Figura de alta resolução (300 DPI, `0.94\textwidth`) com **barras de erro (desvio-padrão)** comparando HTTP/2 vs. HTTP/3 Cold vs. HTTP/3 Warm/Resumed, confrontada com a **Seção 6.6.1 de Tanenbaum (6ª Ed.)**.

### Página 6: Seção 5 (Conclusões) e Referências
- Síntese dos resultados empíricos dos Blocos A e B.
- Referências bibliográficas no padrão SBC (`sbc.bst`), com **Tanenbaum, Feamster e Wetherall (6ª Ed., Bookman/Pearson, 2021)**, Cardwell et al. (*CACM*, 2017), Ha et al. (*ACM SIGOPS OSR*, 2008) e RFCs 7540 (HTTP/2), 8446 (TLS 1.3), 9000 (QUIC), 9001 (QUIC-TLS) e 9114 (HTTP/3).

---

## 3. Checklist de Blindagem do Relatório (50 Pontos + Prevenção de Penalidades)

- [x] Formato oficial de artigo da **SBRC / SBC** compilado em PDF (`relatorio/sbc-template.pdf`).
- [x] Número total de páginas entre **4 e 6 páginas** (atualmente **6 páginas**).
- [ ] **Link do vídeo no YouTube (15 a 25 min)** substituindo `[ESPECIFICAR: inserir URL real do vídeo no YouTube]` na **linha 50** de `relatorio/sbc-template.tex` e recompilação final do PDF (mantendo 6 páginas).
- [x] **Gráfico 1 (Bloco A)** presente e com **barras de erro (desvio-padrão)** visíveis (evita -10 pts).
- [x] **Gráfico 2 (Bloco B)** presente e com **barras de erro (desvio-padrão)** visíveis (evita -10 pts).
- [x] **Tabela Resumo** contendo médias, desvios-padrão e total de retransmissões (Bloco A) + médias e desvios-padrão de TTFB (Bloco B).
- [x] **Discussão teórica explícita** citando **Tanenbaum 6ª Ed., Seção 6.5.11 (TCP CUBIC), Seção 6.6.2 (BBR) e Seção 6.6.1 (QUIC)** (evita -20 pts).
