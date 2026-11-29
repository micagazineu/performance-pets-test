# Testes de Performance - API de Pets

Plano de testes de performance desenvolvido em **Apache JMeter 5.6.3** para validação de carga, tempo de resposta e vazão dos endpoints da API de Pets.

---

## 📌 Estrutura do Teste

O plano executa os grupos de threads de forma sequencial (`serialize_threadgroups=true`) contemplando dois cenários de carga:

### 1. Modelo Fechado (`ThreadGroup`)
- **Usuários Virtuais**: 1 thread
- **Ramp-up**: 10 segundos
- **Duração**: 60 segundos
- **Fluxo**:
  1. `POST /login` (executado uma única vez por thread via `OnceOnlyController`): autentica e extrai o `token` via JSON PostProcessor (`$.token`).
  2. `POST /pets`: cadastra pet dinâmico (`Pet-${__UUID()}`), com `Think time` aleatório (500ms a 1500ms) e validação HTTP 201.
  3. `GET /pets`: lista pets cadastrados com cabeçalho `Authorization: Bearer ${token}` e validação HTTP 200.

### 2. Modelo Aberto (`OpenModelThreadGroup`)
- **Perfil de Carga**: Taxa de chegadas orientada a schedule desacoplado do tempo de resposta do servidor:
  - `rate(0/sec) random_arrivals(10 sec) rate(5/sec)`: ramp-up de 0 a 5 req/s em 10 segundos.
  - `random_arrivals(40 sec) rate(5/sec)`: platô de 5 req/s por 40 segundos.
  - `random_arrivals(10 sec) rate(0/sec)`: ramp-down de 5 a 0 req/s em 10 segundos.
- **Fluxo**:
  1. `POST /login`: autenticação inicial via `OnceOnlyController` e extração de token.
  2. `POST /pets` e `GET /pets`: requisições autenticadas com cabeçalho Bearer token e validações de status HTTP 201 e 200.

---

## ⚙️ Variáveis de Ambiente

As configurações principais estão centralizadas no elemento **User Defined Variables**:

| Variável | Valor Padrão | Descrição |
|---|---|---|
| `PROTOCOL` | `http` | Protocolo da API (`http` ou `https`) |
| `HOST` | `localhost` | Endereço do servidor da aplicação |
| `PORT` | `3000` | Porta onde a API está exposta |
| `USERNAME` | `tiago` | Nome de usuário para autenticação |
| `PASSWORD` | `123456` | Senha para autenticação |

---

## 📁 Estrutura de Arquivos

```text
performance-pets-test/
├── jmeter/
│   └── petstore_performance_test.jmx # Plano de testes Apache JMeter
├── .gitignore                      # Ignora relatórios e logs de execução (.jtl, reports/)
└── README.md                       # Documentação técnica do projeto
```

---

## 🚀 Como Executar

### Pré-requisitos
- **Java JRE ou JDK 8+**
- **Apache JMeter 5.6.3**
- API de Pets ativa no endereço configurado (`http://localhost:3000`)

---

### Execução via Linha de Comando (CLI / CI-CD) - Recomendado

Para obter medições precisas sem overhead gráfico:

```bash
jmeter -n -t jmeter/petstore_performance_test.jmx -l results.jtl -e -o reports/
```

- `-n`: Execução em modo não-GUI (headless).
- `-t`: Arquivo `.jmx` a ser executado.
- `-l`: Arquivo de saída com dados brutos da execução (`results.jtl`).
- `-e -o reports/`: Gera o dashboard HTML com gráficos analíticos na pasta `reports/`.

---

### Execução via Interface Gráfica (GUI)

Utilizada para inspeção e depuração de requisições:

1. Inicie o JMeter:
   ```bash
   jmeter
   ```
2. Abra o arquivo `jmeter/petstore_performance_test.jmx` (**File > Open**).
3. Verifique ou edite as variáveis no componente **User Defined Variables**.
4. Inicie o teste com **Ctrl + R** ou clicando no ícone verde de **Start**.
5. Acompanhe os resultados no ouvinte **Summary Report** (ou habilite temporariamente o **View Results Tree** para debug).
