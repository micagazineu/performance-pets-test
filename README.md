# Testes de Performance com Apache JMeter - Petstore API

Repositório dedicado aos testes de performance desenvolvidos com o **Apache JMeter 5.6.3** para a [Swagger Petstore API (v3)](https://petstore3.swagger.io/).

---

## 🎯 Objetivo do Projeto

Avaliar a performance, tempo de resposta e estabilidade dos endpoints da API Petstore através da modelagem e execução de testes de carga sob dois paradigmas distintos: **Modelo Fechado** e **Modelo Aberto**.

---

## 📁 Estrutura do Repositório

```text
performance-pets-test/
├── petstore_performance_test.jmx   # Arquivo principal do plano de testes Apache JMeter
├── jmeter/
│   └── petstore_performance_test.jmx # Cópia do plano de testes no diretório jmeter/
├── .gitignore                      # Ignora relatórios e logs de execução (.jtl, .log)
└── README.md                       # Documentação técnica e guia de execução
```

---

## ⚙️ Arquitetura dos Testes e Requisitos Atendidos

O plano de testes contido em **`petstore_performance_test.jmx`** atende rigorosamente a todos os critérios estabelecidos:

### 1. 🔒 Thread Group - Modelo Fechado (Closed Workload Model)
- **Conceito**: Em um sistema fechado, a concorrência é fixa e delimitada por um número fixo de usuários virtuais ativos. Uma requisição só é despachada após o retorno da anterior, seguida de um tempo de reflexão (*Think Time*).
- **Configuração**:
  - **Concorrência**: 5 Threads simultâneas.
  - **Ramp-up**: 5 segundos.
  - **Loop Count**: 2 iterações por thread.
  - **Think Time**: Simulado através de `Uniform Random Timer` (atraso de 1000ms com variação aleatória de 500ms).
  - **Comportamento**: A taxa de transferência (*throughput*) varia em função direta do tempo de resposta do servidor, conforme a Lei de Little ($N = X \cdot (R + Z)$).

### 2. 🌐 Thread Group - Modelo Aberto (Open Workload Model)
- **Conceito**: Em um sistema aberto, a taxa de chegada de requisições (*arrival rate*) é desacoplada do tempo de resposta da aplicação e determinada externamente.
- **Configuração**:
  - **Pool de Threads**: 10 Threads disponíveis.
  - **Ramp-up**: 5 segundos.
  - **Controle de Taxa**: Gerenciado por um `Constant Throughput Timer` compartilhado entre todas as threads ativas (`all active threads in current thread group`).
  - **Taxa Alvo**: 60 requisições por minuto (1 req/segundo constante).
  - **Comportamento**: Mesmo se o servidor apresentar lentidão ou engargalamento, novas requisições continuam sendo disparadas na taxa estipulada, permitindo avaliar a formação de filas e saturação.

### 3. 🔑 Autenticação Prévia Obrigatória (Login)
- Em ambos os Thread Groups, a **primeira requisição executada** por qualquer thread é a autenticação:
  - `GET /user/login`: Envio de `username` e `password` via parâmetros de URL.
  - `Response Assertion`: Validação mandatória de código HTTP 200.
  - `Regex Extractor`: Extração do identificador de sessão da resposta (`Logged in user session:\s*(\d+)`).
  - `HTTP Cookie Manager`: Manutenção contínua de cookies de sessão entre requisições.

### 4. 🐾 Consultas Válidas aos Endpoints `/pets`
Todas as consultas são executadas após a autenticação bem-sucedida:
- **`POST /pets`** (`POST /api/v3/pet`):
  - Cadastro de novo pet com ID randômico (`${__Random(1000000,9999999)}`), nome dinâmico e payload JSON estruturado.
  - `JSON PostProcessor`: Extração dinâmica do ID gerado (`$.id`) para a variável `${PET_ID}`.
  - `Response Assertion`: Validação de código HTTP 200.
- **`GET /pets` por ID** (`GET /api/v3/pet/{petId}`):
  - Consulta direta ao pet recém-criado utilizando a variável `${PET_ID}`.
  - `Response Assertion`: Validação de retorno HTTP 200.
- **`GET /pets` por Status** (`GET /api/v3/pet/findByStatus?status=available`):
  - Consulta de catálogo listando os pets disponíveis.
  - `Response Assertion`: Validação de retorno HTTP 200.

### 5. 📊 Ouvintes e Relatórios (Listeners)
O plano inclui listeners configurados para análise aprofundada de resultados:
- **View Results Tree** (Árvore de Resultados detalhada)
- **Summary Report** (Sumário estatístico)
- **Aggregate Report** (Relatório agregado com percentis 90%, 95%, 99%)
- **Response Time Graph** (Gráfico de tempo de resposta)

---

## 🚀 Como Executar os Testes

### Pré-requisitos
- **Java JRE/JDK 8+** instalado.
- **Apache JMeter 5.0+** (recomendado 5.6.3).

---

### Execução via Interface Gráfica (GUI)
1. Inicie o JMeter:
   ```bash
   jmeter
   ```
2. No menu superior, clique em **File > Open** e selecione `petstore_performance_test.jmx`.
3. Clique no botão **Start** (ícone de play verde) ou pressione `Ctrl + R`.
4. Clique em `Ver Árvore de Resultados` ou `Relatório Agregado` para visualizar as métricas em tempo real.

---

### Execução em Modo Headless (Linha de Comando / CI-CD)
Para testes de carga fidedignos sem sobrecarga de renderização gráfica:
```bash
jmeter -n -t petstore_performance_test.jmx -l results.jtl -e -o reports/
```
- `-n`: Execução em modo não-GUI.
- `-t`: Caminho para o arquivo `.jmx`.
- `-l`: Arquivo de saída com métricas de execução (`results.jtl`).
- `-e -o reports/`: Gera um dashboard HTML completo com gráficos na pasta `reports/`.

---

## 📈 Evidência de Execução Local

```text
Creating summariser <summary>
Created the tree successfully using petstore_performance_test.jmx
Starting standalone test @ 2026 Nov 28
summary = 120 in 00:01:25 = 1.4/s Avg: 335 Min: 154 Max: 1441 Err: 0 (0.00%)
Tidying up ...
... end of run
```
- **Total de requisições**: 120
- **Taxa de erro**: **0.00%**
