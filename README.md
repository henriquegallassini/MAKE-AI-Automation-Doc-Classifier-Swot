# MAKE AI Automation — Document Classifier & SWOT

<p align="center">
  <img src="images/workflow-overview.svg" alt="Arquitetura da automação" width="100%">
</p>

<p align="center">
  <img alt="Make" src="https://img.shields.io/badge/Make-Automation-6D00CC?style=for-the-badge">
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-Artificial%20Intelligence-111111?style=for-the-badge">
  <img alt="Google Drive" src="https://img.shields.io/badge/Google%20Drive-Document%20Input-4285F4?style=for-the-badge">
  <img alt="Google Docs" src="https://img.shields.io/badge/Google%20Docs-Report%20Output-34A853?style=for-the-badge">
  <img alt="JSON" src="https://img.shields.io/badge/JSON-Structured%20Data-000000?style=for-the-badge">
</p>

Automação desenvolvida no **Make** para receber documentos pelo Google Drive, classificá-los com inteligência artificial, extrair dados contábeis e fiscais, executar análises especializadas e gerar relatórios estruturados no Google Docs.

O cenário trabalha com documentos como **DRE, balanço, balancete, IRPF, NF-e, CT-e e eventos de cancelamento**, além de produzir uma **análise SWOT** quando o documento não se enquadra nas rotas técnicas principais.

> Este repositório apresenta uma versão sanitizada do blueprint. Conexões, IDs de pastas e credenciais reais foram substituídos por valores demonstrativos.

## Visão geral

O fluxo monitora uma pasta do Google Drive e processa automaticamente novos arquivos. Após o download, o documento é enviado para a OpenAI, classificado e encaminhado para uma rota específica conforme seu conteúdo.

Cada rota pode executar etapas como:

- extração de dados estruturados em JSON;
- análise horizontal e vertical;
- interpretação fiscal de XML;
- elaboração de relatório técnico;
- compilação do conteúdo em Markdown;
- criação do documento final no Google Docs.

## Cenário completo no Make

<p align="center">
  <img src="images/make-scenario-overview.png" alt="Visão completa do cenário de classificação documental no Make" width="100%">
</p>

> Visão geral do cenário completo, com as rotas de classificação, extração, análise e geração dos relatórios.

## Arquitetura do fluxo

```mermaid
flowchart TD
    A["Google Drive<br/>Novo documento"] --> B["Download e conversão do arquivo"]
    B --> C["Upload para a OpenAI"]
    C --> D["Classificação documental com IA"]
    D --> E{"Tipo identificado"}

    E -->|DRE| F["Extração da DRE<br/>Análise horizontal e vertical"]
    E -->|Balanço ou Balancete| G["Extração contábil<br/>Análise horizontal e vertical"]
    E -->|IRPF| H["Extração de dados<br/>Relatório técnico"]
    E -->|NF-e ou XML| I["Parse XML<br/>Relatório fiscal"]
    E -->|CT-e| J["Classificação do evento<br/>Relatório fiscal"]
    E -->|Não classificado| K["Análise SWOT<br/>Recomendações estratégicas"]

    F --> L["Montagem em Markdown"]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M["Google Docs<br/>Relatório final"]
    M --> N["Google Drive<br/>Armazenamento do resultado"]
```

## Documentos reconhecidos

<p align="center">
  <img src="images/supported-documents.svg" alt="Documentos processados pela automação" width="100%">
</p>

| Classificação | Processamento principal |
|---|---|
| `dre` | Extração das contas, análise horizontal, análise vertical e relatório final |
| `balancete` | Extração contábil, comparações entre períodos e relatório gerencial |
| `balanco` | Tratamento patrimonial e análise contábil |
| `ambos` | Processamento combinado de demonstrações financeiras |
| `irpf` | Extração de informações da declaração e geração de relatório técnico |
| `nfe` | Leitura de XML, extração dos dados fiscais e relatório da nota |
| `cte` | Identificação de CT-e completo ou evento de cancelamento e relatório fiscal |
| `cte_evento_cancelamento` | Tratamento específico do evento de cancelamento |
| `xml` | Processamento de XML fiscal não classificado inicialmente |
| `nenhum` | Análise geral do documento e geração de análise SWOT |

## Principais recursos

- Monitoramento automático de arquivos no Google Drive.
- Classificação documental orientada por IA.
- Resposta estruturada com tipo, confiança e motivo.
- Roteamento condicional por categoria documental.
- Suporte principal a arquivos XML, PDF e DOCX.
- Extração de dados contábeis e fiscais em JSON.
- Análise horizontal e vertical de demonstrações financeiras.
- Relatórios fiscais para NF-e e CT-e.
- Relatório técnico para documentos de IRPF.
- Análise SWOT para documentos sem classificação especializada.
- Compilação de relatórios em Markdown.
- Criação e armazenamento automático de documentos no Google Docs e Google Drive.
- Tratamento de erro no processo de classificação.

## Tecnologias e integrações

| Tecnologia | Utilização |
|---|---|
| **Make** | Orquestração do cenário e roteamento das operações |
| **OpenAI** | Classificação, extração, interpretação e geração dos relatórios |
| **Google Drive** | Entrada dos arquivos e armazenamento dos resultados |
| **Google Docs** | Leitura de documentos convertidos e criação dos relatórios finais |
| **XML** | Interpretação de NF-e, CT-e e eventos fiscais |
| **JSON** | Estruturação das respostas e comunicação entre as etapas |
| **Markdown** | Formatação intermediária dos relatórios |

## Estrutura do repositório

```text
MAKE-AI-Automation-Doc-Classifier-Swot/
├── Make/
│   └── classificacao_documentos_swot.blueprint.json
├── images/
│   ├── make-scenario-overview.png
│   ├── workflow-overview.svg
│   └── supported-documents.svg
└── README.md
```

## Como importar o blueprint

1. Faça o download do arquivo localizado em `Make/classificacao_documentos_swot.blueprint.json`.
2. Acesse o Make e crie um novo cenário.
3. Abra o menu do cenário e selecione **Import Blueprint**.
4. Escolha o arquivo JSON deste repositório.
5. Reconecte os módulos do Google Drive, Google Docs e OpenAI.
6. Substitua os IDs demonstrativos pelas pastas da sua estrutura.
7. Recrie as estruturas dos módulos **Parse JSON** utilizando exemplos de resposta de cada etapa.
8. Execute testes com arquivos fictícios antes de ativar o cenário.

## Configurações necessárias

Após a importação, revise principalmente:

- conexão do Google Drive;
- conexão do Google Docs;
- conexão da OpenAI;
- pasta monitorada para entrada de documentos;
- pastas de destino dos relatórios;
- modelos de IA disponíveis na conta;
- estruturas de dados dos módulos Parse JSON;
- filtros das rotas e extensões aceitas.

## Atenção sobre os módulos Parse JSON

As estruturas internas dos módulos **Parse JSON** não fazem parte da versão pública do blueprint. Depois da importação, crie cada estrutura utilizando a opção de gerar o esquema a partir de um JSON de exemplo.

Exemplo da classificação inicial:

```json
{
  "tipo": "dre",
  "confianca": 0.95,
  "motivo": "O documento apresenta contas e resultados característicos de uma DRE."
}
```

## Segurança e privacidade

Antes de publicar ou reutilizar uma automação semelhante:

- não inclua chaves de API no repositório;
- não publique IDs reais de pastas ou conexões;
- utilize apenas documentos fictícios em demonstrações;
- revise a necessidade de armazenamento das respostas no provedor de IA;
- aplique controles compatíveis com a LGPD;
- mantenha revisão humana para informações contábeis, fiscais e estratégicas.

## Limitações atuais

- A qualidade do resultado depende da legibilidade e da estrutura do documento recebido.
- Classificações feitas por IA podem exigir validação humana.
- Algumas categorias fiscais podem ser identificadas de forma determinística diretamente pelas tags do XML.
- A análise SWOT é uma análise preliminar baseada apenas no conteúdo fornecido.
- O blueprint precisa ser reconfigurado após a importação e não é uma solução plug-and-play.

## Evoluções planejadas

- validação determinística de XML antes do uso da IA;
- rota de revisão humana para classificações com baixa confiança;
- registro de logs e métricas de processamento;
- redução de chamadas repetidas ao modelo;
- modularização do cenário em automações menores;
- notificações de sucesso e falha;
- painel de acompanhamento dos documentos processados.

## Blueprint

O arquivo principal está disponível em:

```text
Make/classificacao_documentos_swot.blueprint.json
```

## Autor

Desenvolvido por **Henrique Gallassini** como projeto de automação documental, integração de sistemas e inteligência artificial aplicada à área contábil e fiscal.

## Aviso

Este projeto tem finalidade educacional e de portfólio. As análises produzidas pela automação não substituem a revisão de profissionais habilitados das áreas contábil, fiscal, tributária ou estratégica.