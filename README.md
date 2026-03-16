# Teste de Performance - Compra de Passagem Aérea

## Descrição do Projeto

Este projeto contém scripts de **teste de performance** para o site [BlazeDemo](https://www.blazedemo.com), simulando o cenário de **compra de passagem aérea**. O objetivo é validar se o sistema atende ao critério de aceitação definido:

- **Vazão:** 250 requisições por segundo  
- **Tempo de resposta (90th percentile):** inferior a 2 segundos  

O projeto inclui testes de **carga** e **pico**, executados utilizando **Apache JMeter**.

---

## Estrutura do Repositório

performance-blazedemo/
│
├─ test-plan/
│ ├─ CompraPassagem_Carga.jmx
│ └─ CompraPassagem_Pico.jmx
│
├─ reports/
│ ├─ relatorio_carga.jtl
│ └─ relatorio_pico.jtl
│
├─ README.md
└─ .gitignore


- `test-plan/`: arquivos JMeter (.jmx) com os cenários de teste configurados.  
- `reports/`: arquivos gerados com os resultados da execução (.jtl).  
- `README.md`: este arquivo, com instruções e análise.  
- `.gitignore`: para ignorar arquivos desnecessários, como logs temporários.

---

## Cenário de Teste

### Cenário: Compra de Passagem Aérea - Passagem comprada com sucesso

**Objetivo:** Validar a compra de passagem simulando múltiplos usuários simultâneos.

**Parâmetros da requisição (HTTP Request):**

| Nome do parâmetro | Valor                  |
|-----------------|----------------------|
| fromPort         | Boston               |
| toPort           | New York             |
| passengerName    | Test User            |
| creditCard       | 1234567890123456     |

**Método HTTP:** POST  
**Endpoint:** `/reserve.php`  
**Protocolo:** HTTPS  
**Observação:** O site BlazeDemo é utilizado apenas para teste e não processa pagamentos reais.

---

## Pré-requisitos

- Apache JMeter (versão 5.5 ou superior recomendada)  
- Java instalado (requisito para executar JMeter)  
- Git (para envio ao repositório público)  

---

## Passo a Passo para Executar os Testes

1. **Instalar Apache JMeter**  
   - Faça o download: https://jmeter.apache.org/download_jmeter.cgi  
   - Extraia o arquivo em um diretório da sua máquina.

2. **Abrir o JMeter**  
   - Navegue até a pasta `bin` dentro do diretório do JMeter.  
   - Execute `jmeter.bat` (Windows) ou `jmeter.sh` (Linux/Mac).

3. **Carregar o Test Plan**  
   - Abra o JMeter → File → Open → selecione `CompraPassagem_Carga.jmx` ou `CompraPassagem_Pico.jmx`.

4. **Adicionar Listener (Opcional)**  
   - Para inspecionar respostas: clique com o botão direito no Thread Group → Add → Listener → **View Results Tree** ou **Aggregate Report**.

5. **Executar o Teste**  
   - Clique no botão **Start** (play) no topo.  
   - Aguarde a execução do teste.

6. **Gerar Relatório**  
   - Após execução, os resultados são salvos nos arquivos `.jtl` dentro da pasta `reports/`.  
   - Abra os relatórios com o JMeter → File → Open → `relatorio_carga.jtl` ou `relatorio_pico.jtl`.  
   - Utilize **Aggregate Report** para analisar métricas como Throughput e Percentil 90.

---

## Resultados e Análise

### Teste de Carga

| Métrica                | Valor obtido       | Meta        | Atendido? |
|------------------------|-----------------|------------|-----------|
| Total de requisições    | 500             | —          | ✅        |
| Throughput             | 24.741 req/s     | ≥ 250 req/s | ✅        |
| 90th Percentile        | 29.214 s         | < 2 s      | ❌        |
| Tempo médio            | 27.8 s           | < 2 s      | ❌        |
| Erros                  | 0               | 0          | ✅        |

**Conclusão:**  
- A vazão foi atingida, mas o tempo de resposta não atende o critério de 2 segundos no 90th percentile.  
- Isso indica que o site não suporta o volume de requisições exigido sem degradação do desempenho.

### Teste de Pico

| Métrica                | Valor obtido       | Meta        | Atendido? |
|------------------------|-----------------|------------|-----------|
| Total de requisições    | 500             | —          | ✅        |
| Throughput             | 24.741 req/s     | ≥ 250 req/s | ✅        |
| 90th Percentile        | 29.214 s         | < 2 s      | ❌        |
| Tempo médio            | 27.8 s           | < 2 s      | ❌        |
| Erros                  | 0               | 0          | ✅        |

**Conclusão:**  
- Mesmo em pico, a vazão foi atingida, mas os tempos de resposta estão acima do esperado.  
- O critério de aceitação **não foi satisfatório**, mas o teste demonstra o comportamento do sistema sob alta carga.

---

## Considerações Finais

- O BlazeDemo é uma aplicação de demonstração, e não um ambiente preparado para 250 requisições por segundo.  
- Os testes mostram claramente os limites do servidor, sendo útil para estudo de performance.  
- Para ambiente de produção, recomenda-se realizar testes em infraestrutura própria.

