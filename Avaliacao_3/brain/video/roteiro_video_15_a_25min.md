# Roteiro Mestre de Apresentação em Dupla (15 a 25 Minutos — Meta: 18 Minutos) — 3ª Avaliação (N3)

**Disciplina:** Redes de Computadores II (2026-2) — UFPI / CSHNB  
**Equipe:** João Marcos Sousa Rufino Leal (`jsousarufinoleal@ufpi.edu.br`) & Marcos Willian de Sousa e Silva (`marcos.sousa@ufpi.edu.br`)  
**Pontuação na Rubrica (Eixo 4):** **30 Pontos** (Duração obrigatória: **entre 15 e 25 minutos**; ausência implica **Nota 0,0**).

> **Como usar este documento:** Este é o **único arquivo** que vocês precisam abrir para gravar o vídeo da 3ª Avaliação (N3). Ele foi planejado para **18 minutos** (com folga segura dentro do intervalo obrigatório de **15 a 25 minutos**), dividido 50/50 entre **João Marcos** e **Marcos Willian** e já atualizado com os números reais coletados ($N=5$).

---

## 🛠️ PASSO 0: Preparação Rápida ANTES de Gravar (2 min antes no OBS)

Abra o **PowerShell** e rode este bloco **antes** de apertar "Iniciar Gravação" no OBS (ele entra na pasta certa, protege `data/`, sobe os 3 contêineres, instala `tc`/`iperf3`/`curl-http3`, carrega `tcp_bbr` e aquece o Caddy):

```powershell
# 1. Garante que o terminal está dentro da pasta Avaliacao_3
cd "C:\Users\jsous\Desktop\Redes 2\Avaliacao_3"

# 2. Cria backup dos dados oficiais (N=5) para proteger o dataset do relatório
if (Test-Path "data") { Copy-Item -Path "data" -Destination "data_backup_n3" -Recurse -Force }

# 3. Sobe os 3 contêineres e prepara tc (iproute2), iperf3, tcp_bbr e curl HTTP/3
python -c "import run_n3; run_n3.prepare_environment()"

# 4. Aquece o servidor Caddy (evita atraso de leitura de certificado na 1ª requisição ao vivo)
docker exec client_bench curl -k --http3-only -s -o /dev/null https://172.20.0.30/1KB.bin

# 5. Confere que os 3 contêineres estão "Up" e limpa a tela para gravar
docker ps --format "table {{.Names}}\t{{.Status}}"
Clear-Host
```

---

## ⏱ Divisão do Tempo e Atalhos Rápidos (00:00 a 18:00 — Faixa Obrigatória: 15 a 25 min)

| Bloco | Tempo | Duração | Quem fala | Arquivos Clicáveis para Mostrar na Tela |
| :---: | :---: | :---: | :---: | :--- |
| **Bloco 1** | 00:00 - 03:00 | 3m 00s | **João Marcos & Marcos Willian** | 📄 [sbc-template.pdf](../../relatorio/sbc-template.pdf) *(Págs. 1 e 2)* · [README.md](../../README.md) |
| **Bloco 2** | 03:00 - 06:00 | 3m 00s | **Marcos Willian & João Marcos** | 🐳 [docker-compose.yml](../../docker-compose.yml) · [Caddyfile](../../docker/Caddyfile) · [setup_netem.py](../../scripts/setup_netem.py) |
| **Bloco 3** | 06:00 - 09:00 | 3m 00s | **João Marcos & Marcos Willian** | 🐍 [run_n3.py](../../run_n3.py) · [run_n3.sh](../../run_n3.sh) · [process_data.py](../../analysis/process_data.py) · [plot_results.py](../../analysis/plot_results.py) |
| **Bloco 4** | 09:00 - 12:30 | 3m 30s | **João Marcos & Marcos Willian** | ⚡ **Demonstração ao vivo no Terminal** (`iperf3` CUBIC vs BBR e `curl` HTTP/2 vs HTTP/3 1-RTT e 0-RTT) · [results.csv](../../data/raw/results.csv) |
| **Bloco 5** | 12:30 - 16:00 | 3m 30s | **Marcos Willian & João Marcos** | 📊 [Gráfico 1 (Bloco A)](../../data/plots/fig1_bloco_a_vazao_cc.png) · [Gráfico 2 (Bloco B)](../../data/plots/fig2_bloco_b_ttfb_handshake.png) · [sbc-template.pdf](../../relatorio/sbc-template.pdf) *(Págs. 4 e 5)* |
| **Bloco 6** | 16:00 - 18:00 | 2m 00s | **Marcos Willian & João Marcos** | 🎯 [sbc-template.pdf](../../relatorio/sbc-template.pdf) *(Discussão Tanenbaum 6ª Ed., Conclusão e Link na Pág. 1)* |

---

## 🎬 Roteiro Falado Minuto a Minuto com Comandos Integrados

---

### 📌 Bloco 1: Abertura e Objetivos Pedagógicos da N3 [00:00 - 03:00]
* **Clique para abrir na tela:** 📄 [sbc-template.pdf](../../relatorio/sbc-template.pdf) *(Página 1 e depois rolar até a Seção 2 na Página 2)* e [README.md](../../README.md).

* **Fala — João Marcos (00:00 - 01:30):**
  > *"Olá, professor, tudo bem? Essa é a apresentação do nosso trabalho prático da Terceira Avaliação de Redes de Computadores II, da UFPI, campus de Picos.  
  > Eu sou o **João Marcos**, e fiz esse projeto em dupla com o **Marcos Willian**.  
  > Nesse trabalho, a gente continuou usando a bancada em Docker com emulação de rede no Linux, agora para comparar na prática dois mecanismos importantes da camada de transporte.  
  > No **Bloco A**, a gente compara duas formas bem diferentes de controlar congestionamento no TCP, usando testes de quinze segundos no `iperf3`: o **CUBIC**, que reage a perdas de pacotes, contra o **BBR**, do Google, que trabalha em cima de um modelo da capacidade real do enlace.  
  > Já no **Bloco B**, a gente mede o tempo até o primeiro byte chegar — o TTFB — baixando um arquivo pequeno de um kilobyte. A ideia é comparar o **HTTP/2** tradicional com o **HTTP/3** em duas situações: na primeira conexão, feita do zero, e numa segunda requisição reaproveitando a sessão."*

* **Fala — Marcos Willian (01:30 - 03:00):**
  > *(Ação: Rolar o [sbc-template.pdf](../../relatorio/sbc-template.pdf) até a Seção 2 de Fundamentação Teórica nas páginas 2 e 3).*  
  > *"Como a gente detalha aqui na fundamentação teórica, baseada na sexta edição do livro do Tanenbaum, os dois blocos respondem a duas perguntas bem práticas de redes.  
  > A primeira — das **Seções 6.5.11 e 6.6.2 do Tanenbaum** — é por que o TCP tradicional perde quase toda a velocidade numa rede de longa distância quando aparece uma pequena perda aleatória de pacotes, de dois por cento. O motivo é que o **CUBIC** trata qualquer descarte como congestionamento de fila e corta a janela de envio em trinta por cento toda vez que perde um pacote. Já o **BBR** mede continuamente a banda disponível e o menor tempo de ida e volta, mantendo o envio ajustado ao enlace sem derrubar a velocidade por causa de perdas isoladas.  
  > A segunda pergunta — da **Seção 6.6.1 do Tanenbaum** — é o peso dos handshakes na latência. No **HTTP/2**, antes de pedir o arquivo, o cliente precisa esperar uma ida e volta para abrir o TCP e mais uma para negociar a criptografia TLS — fechando três tempos de ida e volta até receber o primeiro byte. O **QUIC**, que é a base do **HTTP/3**, junta transporte e criptografia numa única viagem na primeira conexão, caindo para duas idas e voltas. E quando reaproveita a sessão, pula o handshake e entrega o primeiro byte em apenas uma ida e volta."*

---

### 🏗 Bloco 2: Arquitetura Simplificada no Docker e os 3 Cenários `tc netem` [03:00 - 06:00]
* **Clique para abrir na tela:** 🐳 [docker-compose.yml](../../docker-compose.yml) · [Caddyfile](../../docker/Caddyfile) · [setup_netem.py](../../scripts/setup_netem.py).

* **Fala — Marcos Willian (03:00 - 04:30):**
  > *(Ação: Mostrar [docker-compose.yml](../../docker-compose.yml) e [Caddyfile](../../docker/Caddyfile)).*  
  > *"Seguindo o edital, a gente montou tudo no [docker-compose.yml](../../docker-compose.yml) com uma rede isolada e apenas três contêineres, cada um com seu IP fixo, como dá para ver aqui na tela.  
  > O primeiro é o servidor do **iperf3**, que fica escutando para os testes de vazão e retransmissões do Bloco A.  
  > O segundo é o servidor **Caddy**, já configurado com certificado TLS local e servindo aquele arquivo fixo de um kilobyte. Aqui no [Caddyfile](../../docker/Caddyfile), ele responde tanto em HTTP/2 quanto em HTTP/3 na porta 443.  
  > E o terceiro é o contêiner **cliente**, de onde rodamos o `iperf3` e o `curl` com suporte a HTTP/3.  
  > Todos eles têm permissão de administração de rede habilitada no Docker, justamente para o Linux conseguir aplicar as regras de atraso e perda direto na placa de rede virtual de cada contêiner."*

* **Fala — João Marcos (04:30 - 06:00):**
  > *(Ação: Mostrar [setup_netem.py](../../scripts/setup_netem.py)).*  
  > *"Aqui no [setup_netem.py](../../scripts/setup_netem.py), a gente automatizou os três cenários de rede do trabalho. Um detalhe importante é que o atraso aplicado na saída da interface vale para um sentido só, então para simular o tempo total de ida e volta a gente configura metade em cada ponta.  
  > No **Cenário 1**, de rede local ideal, colocamos meio milissegundo por sentido — dando um milissegundo de ida e volta e zero por cento de perda. Ele serve de referência de velocidade máxima pro CUBIC.  
  > No **Cenário 2**, de longa distância degradada, colocamos vinte e cinco milissegundos por sentido — dando cinquenta milissegundos de ida e volta — com dois por cento de perda aleatória. É aqui que colocamos CUBIC e BBR frente a frente.  
  > E no **Cenário 3**, mantemos os cinquenta milissegundos de ida e volta, mas sem perda nenhuma, só para medir o custo puro dos handshakes no Bloco B. E ao final de cada teste, o script sempre limpa as regras das interfaces."*

---

### 💻 Bloco 3: O Script de Automação (`run_n3`) e a Matriz de 6 Testes [06:00 - 09:00]
* **Clique para abrir na tela:** 🐍 [run_n3.py](../../run_n3.py) · [run_n3.sh](../../run_n3.sh) · [process_data.py](../../analysis/process_data.py) · [plot_results.py](../../analysis/plot_results.py).

* **Fala — João Marcos (06:00 - 07:30):**
  > *(Ação: Percorrer o código de [run_n3.py](../../run_n3.py)).*  
  > *"Para rodar tudo sem trabalho manual, a gente criou o orquestrador [run_n3.py](../../run_n3.py), com atalhos para Linux e Windows.  
  > Quando executamos o script, ele primeiro prepara todo o ambiente: gera o certificado TLS e o arquivo de um kilobyte, sobe os contêineres, ativa o módulo do BBR no kernel e garante que as ferramentas de teste estão prontas no cliente.  
  > Depois ele roda os seis testes do edital, repetindo cada um cinco vezes para termos média e desvio-padrão confiáveis.  
  > Nos testes do **Bloco A**, antes de cada rodada de quinze segundos, o script limpa o cache de rota do TCP para uma execução não interferir na próxima, roda o `iperf3` primeiro com CUBIC e depois com BBR, e já salva automaticamente a vazão e o número de retransmissões."*

* **Fala — Marcos Willian (07:30 - 09:00):**
  > *(Ação: Mostrar a função `run_curl_block_b` em [run_n3.py](../../run_n3.py) e depois [process_data.py](../../analysis/process_data.py) e [plot_results.py](../../analysis/plot_results.py)).*  
  > *"Na segunda parte do [run_n3.py](../../run_n3.py), ele muda a rede para o Cenário 3, sem perda, e faz os testes do **Bloco B** usando o `curl` para medir o tempo até o primeiro byte do arquivo de um kilobyte.  
  > Primeiro ele mede o **HTTP/2** tradicional. Depois, seguindo a própria dica do edital, ele dispara duas requisições seguidas em **HTTP/3** no mesmo comando: a primeira abre a conexão do zero e mede o handshake de uma viagem do QUIC; a segunda aproveita a sessão já aberta e mede o ganho sem esperar handshake.  
  > Quando termina as trinta coletas, o script salva todos os dados brutos em CSV e JSON, limpa a emulação de rede e chama o [process_data.py](../../analysis/process_data.py) e o [plot_results.py](../../analysis/plot_results.py) para montar a tabela resumo e os dois gráficos com barras de erro."*

---

### ⚡ Bloco 4: Demonstração Ao Vivo no Terminal [09:00 - 12:30]
* **Na tela:** Terminal PowerShell aberto dentro de `C:\Users\jsous\Desktop\Redes 2\Avaliacao_3`, ao lado do VS Code *(todos os comandos abaixo foram testados no PowerShell 5.1)*.

* **Fala — João Marcos (09:00 - 10:45) — Bloco A (CUBIC vs. BBR na WAN degradada):**
  > *"Agora vou mostrar tudo funcionando ao vivo aqui no terminal, começando pelo Bloco A, comparando CUBIC e BBR numa rede com atraso e perda:"*

  **Comando 1 — Aplicar o Cenário 2 (`wan_loss`):**
  ```powershell
  python scripts/setup_netem.py wan_loss
  ```
  > **O que falar ao rodar:** *"Primeiro eu aplico o cenário de rede degradada: cinquenta milissegundos de ida e volta e dois por cento de perda de pacotes nos contêineres."*

  **Comando 2 — Executar E02 (`TCP CUBIC` por 5 s):**
  ```powershell
  docker exec client_bench iperf3 -c 172.20.0.10 -t 5 -C cubic
  ```
  > **O que falar ao rodar:** *"Agora eu disparo um teste rápido de cinco segundos do cliente até o servidor usando o algoritmo **CUBIC**. Olhem na tela como a janela de congestionamento fica travada bem baixa e a velocidade cai para cerca de dois a quatro megabits por segundo, porque toda perda faz o CUBIC frear o envio."*

  **Comando 3 — Executar E03 (`TCP BBR` por 5 s no mesmo canal):**
  ```powershell
  docker exec client_bench iperf3 -c 172.20.0.10 -t 5 -C bbr
  ```
  > **O que falar ao rodar:** *"Agora rodo exatamente o mesmo teste, na mesma rede, só trocando o algoritmo para **BBR**. Olhem o salto imediato: a janela sobe para a casa de megabytes e a vazão passa fácil de duzentos e cinquenta megabits por segundo — cerca de cem vezes mais que o CUBIC — porque o BBR não reduz a janela por causa de perdas isoladas."*

* **Fala — Marcos Willian (10:45 - 12:30) — Bloco B (HTTP/2 vs. HTTP/3 Cold e Warm):**
  > *"Agora vamos testar o **Bloco B** ao vivo, vendo a diferença de latência nos handshakes:"*

  **Comando 4 — Aplicar o Cenário 3 (`wan_noloss`):**
  ```powershell
  python scripts/setup_netem.py wan_noloss
  ```
  > **O que falar ao rodar:** *"Aqui eu tiro a perda de pacotes e deixo só os cinquenta milissegundos de ida e volta, para isolar o tempo puro dos handshakes."*

  **Comando 5 — Executar E04 (`HTTPS / HTTP/2`):**
  ```powershell
  docker exec client_bench curl -k --http2 -o /dev/null -s -w 'E04 HTTP/2 TTFB: %{time_starttransfer}s\n' https://172.20.0.30/1KB.bin
  ```
  > **O que falar ao rodar:** *"Esse comando baixa o arquivo de um kilobyte em **HTTP/2** aceitando nosso certificado local e mostra só o tempo até o primeiro byte. Como dá para ver, fica em torno de cento e sessenta milissegundos — exatamente os três tempos de ida e volta mais um pouco de processamento."*

  **Comando 6 — Executar E05 (`HTTP/3 Cold`) e E06 (`HTTP/3 Warm`) em sequência:**
  ```powershell
  docker exec client_bench curl -k --http3-only -s -w 'Req HTTP/3 TTFB: %{time_starttransfer}s\n' -o /dev/null https://172.20.0.30/1KB.bin -o /dev/null https://172.20.0.30/1KB.bin
  ```
  > **O que falar ao rodar:** *"Agora eu forço **HTTP/3** sobre QUIC e peço o mesmo arquivo duas vezes seguidas no mesmo comando. A primeira linha é a conexão fria, que cai para cerca de cento e onze milissegundos — economizando uma viagem inteira. E a segunda linha aproveita a sessão já aberta, caindo para cerca de sessenta e um milissegundos — só uma ida e volta, sem espera de handshake."*

  **Comando 7 — Limpar as regras de rede ao final da demonstração:**
  ```powershell
  python scripts/setup_netem.py clean
  ```
  > **O que falar ao rodar:** *"Por fim, esse comando limpa todas as regras de atraso dos contêineres e devolve a rede ao normal. E aqui em [results.csv](../../data/raw/results.csv) ficam salvos todos os resultados brutos das trinta medições oficiais."*

---

### 📊 Bloco 5: Gráficos com Barras de Erro e Tabela Resumo [12:30 - 16:00]
* **Clique para abrir na tela:** 📊 [fig1_bloco_a_vazao_cc.png](../../data/plots/fig1_bloco_a_vazao_cc.png) · [fig2_bloco_b_ttfb_handshake.png](../../data/plots/fig2_bloco_b_ttfb_handshake.png) · [sbc-template.pdf](../../relatorio/sbc-template.pdf) *(Páginas 4 e 5)*.

* **Fala — Marcos Willian (12:30 - 14:15):**
  > *(Ação: Abrir o **Gráfico 1** [fig1_bloco_a_vazao_cc.png](../../data/plots/fig1_bloco_a_vazao_cc.png) e a Tabela 1 na página 4 do PDF — os números exatos estão visíveis na tela).*  
  > *"Olhando agora os resultados consolidados das cinco repetições no **Gráfico 1**, com as barras de erro mostrando o desvio-padrão:  
  > No painel da esquerda, o CUBIC na rede local sem perda bateu quase **vinte e dois gigabits por segundo** na rede virtual do Docker — esse foi o nosso teto de referência.  
  > Quando colocamos os cinquenta milissegundos de atraso e dois por cento de perda — aqui no destaque da direita — o **CUBIC** desabou para **pouco mais de dois megabits e meio**, enquanto o **BBR** manteve **mais de trezentos megabits por segundo**, um ganho de mais de **cento e quinze vezes**.  
  > E aqui na Tabela 1 dá para entender um ponto curioso sobre as retransmissões: o CUBIC teve menos de quatrocentas retransmissões no total, não porque foi bem, mas porque ficou travado e mal conseguiu enviar dados. Já o BBR passou de trinta e nove mil retransmissões justamente porque transferiu quase três gigabytes numa rede que descarta dois por cento de tudo que passa, repondo os pacotes perdidos sem deixar o canal parado."*

* **Fala — João Marcos (14:15 - 16:00):**
  > *(Ação: Abrir o **Gráfico 2** [fig2_bloco_b_ttfb_handshake.png](../../data/plots/fig2_bloco_b_ttfb_handshake.png) — apontar para as barras e para as linhas tracejadas de 150, 100 e 50 ms).*  
  > *"No **Gráfico 2**, também com barras de erro de desvio-padrão, fica bem visual a escadinha de cinquenta em cinquenta milissegundos na rede sem perda.  
  > O **HTTP/2** ficou na faixa de **cento e sessenta e três milissegundos**, bem próximo da linha teórica de três idas e voltas, mais o tempo de processamento.  
  > O **HTTP/3** na primeira conexão caiu para cerca de **cento e doze milissegundos**, próximo da linha de duas idas e voltas — uma economia de cerca de cinquenta e um milissegundos.  
  > E quando reaproveita a sessão, no modo **Warm**, o tempo cai para cerca de **sessenta e um milissegundos**, encostado na linha de uma única ida e volta. No fim das contas, isso representa mais de cem milissegundos a menos — uma redução de mais de sessenta por cento em relação ao HTTP/2."*

---

### 🎯 Bloco 6: Articulação Teórica (Tanenbaum 6ª Ed.) e Conclusão [16:00 - 18:00]
* **Clique para abrir na tela:** 📄 [sbc-template.pdf](../../relatorio/sbc-template.pdf) *(Páginas 5, 6 e retorno à Página 1)*.

* **Fala — Marcos Willian & João Marcos (16:00 - 18:00):**
  > *(Ação: Mostrar as páginas 5, 6 e 1 do [sbc-template.pdf](../../relatorio/sbc-template.pdf)).*  
  > **Marcos Willian:** *"Para fechar, toda essa análise prática está amarrada com a teoria no nosso relatório de **seis páginas** no formato da **SBRC**, conectando os resultados diretamente às **Seções 6.5.11, 6.6.1 e 6.6.2** da sexta edição do Tanenbaum."*  
  > **João Marcos:** *"Na primeira página do PDF deixamos o link deste vídeo no YouTube, e o pacote enviado no SIGAA reúne todos os scripts, dados brutos, gráficos e o relatório final. Muito obrigado pela atenção, professor, e até mais!"*

---

## 🧹 PASSO FINAL (APÓS PARAR A GRAVAÇÃO NO OBS)

```powershell
# Restaura o backup oficial dos dados e desliga os contêineres Docker
if (Test-Path "data_backup_n3") {
    Copy-Item -Path "data_backup_n3\*" -Destination "data" -Recurse -Force
    Remove-Item -Path "data_backup_n3" -Recurse -Force
}
python scripts/setup_netem.py clean
docker compose down
```
