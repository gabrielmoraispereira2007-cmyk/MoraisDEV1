![Banner Gabriel Morais](banner.svg)

# Oi, eu sou o Gabriel 👋

Estudante de **Análise e Desenvolvimento de Sistemas** no Centro Universitário Senac, construindo minha trajetória em tecnologia com foco em **aprender na prática**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vamos_nos_conectar-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/gabriel-morais-pereira/)

---

## 🚀 Projetos em destaque

### 💵 [Monitoramento de Cotação do Dólar](https://github.com/gabrielmoraispereira2007-cmyk/automacao-cotacao-dolar-n8n)

Consulta a cotação USD-BRL, trata os dados e decide automaticamente entre registrar na planilha ou enviar um alerta.

```mermaid
flowchart LR
    A[AwesomeAPI] --> B[Tratamento JSON] --> C{Decisão}
    C --> D[Google Sheets]
    C --> E[Alerta por e-mail]
```

`n8n` `AwesomeAPI` `JSON` `Google Sheets` `SMTP`

### 👥 [Triagem de Processo Seletivo](https://github.com/gabrielmoraispereira2007-cmyk/automacao-processo-seletivo-n8n)

Fluxo agendado que filtra candidatos por experiência e escolaridade e comunica o resultado.

```mermaid
flowchart LR
    A[Agendamento] --> B[Google Sheets] --> C{Filtro}
    C -->|Aprovados| D[E-mail individual com pausa]
    C -->|Reprovados| E[Relatório ao recrutador]
```

`n8n` `Google Sheets` `E-mail`

### 🐍 [Cotação do Dólar em Python](https://github.com/gabrielmoraispereira2007-cmyk/cotacao-dolar-python) 🚧 Em desenvolvimento

Consulta a cotação USD-BRL, exibe alertas no terminal e salva o histórico em CSV.

```mermaid
flowchart LR
    A[AwesomeAPI] --> B[Python]
    B --> C[Alerta no terminal]
    B --> D[Histórico em CSV]
```

`Python` `REST API` `JSON` `CSV`

---

## 🛠️ O que estou explorando

**Automações e integrações**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-444444?style=flat-square)
![Webhooks](https://img.shields.io/badge/Webhooks-444444?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-444444?style=flat-square&logo=json&logoColor=white)

**Programação e IA**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white)
![Inteligência Artificial](https://img.shields.io/badge/Inteligência_Artificial-444444?style=flat-square)

**Ferramentas**

![Google Sheets API](https://img.shields.io/badge/Google_Sheets_API-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Fundamentos de TI:** redes · sistemas operacionais · infraestrutura · lógica de programação

---

<sub>📚 Este GitHub é meu caderno de estudos e portfólio, onde registro projetos reais.</sub>
