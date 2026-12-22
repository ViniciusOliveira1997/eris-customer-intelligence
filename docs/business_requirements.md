# ERIS | Customer Intelligence Platform

**Versão:** 1.0 — baseline de discovery  
**Natureza:** projeto de portfólio, empresa e dados fictícios  
**Período:** janeiro de 2020 a dezembro de 2025

## 1. Contexto
A Eris Educação para Empresários atua nacionalmente com educação empresarial, gestão, desenvolvimento de colaboradores, cultura organizacional e vendas. Sua jornada começa com aquisição digital e treinamentos presenciais, avança para a imersão INICIAL e pode resultar em contratos anuais BIG ou Small.

## 2. Problema de negócio
Como integrar informações comerciais, financeiras, educacionais e de relacionamento para identificar antecipadamente empresas com risco de não renovação e apoiar ações de retenção?

A operação apresenta dados descentralizados, perda da origem dos leads na integração com o CRM, informações cadastrais incorretas, transferência manual de vendas ao financeiro e dificuldade de alcançar a meta de renovação.

## 3. Objetivos e indicadores
| Indicador | Cenário simulado | Meta |
|---|---:|---:|
| Renovação BIG | 35% | 50% |
| Renovação Small | 40% | 50% |
| CAC INICIAL | A calcular | < R$ 1.500 |
| ROAS | A calcular | ≥ 5 |
| Onboarding | A calcular | Até 7 dias |

Considerando 240 novos BIG e 360 novos Small por ano, a diferença entre as taxas atuais e as metas equivale a 36 renovações adicionais de cada produto, ou R$ 11,7 milhões em valor bruto potencial de contratos. Não é receita realizada nem impacto comprovado.

## 4. Escopo do MVP
- Integrar dados de empresas, pessoas, leads, oportunidades, contratos, pagamentos, eventos, consumo, interações e pesquisas.
- Construir pipelines reproduzíveis, validações e histórico de dados.
- Analisar engajamento, satisfação, inadimplência, renovação e expansão.
- Construir Health Score explicável e dashboard gerencial.
- Avaliar modelo de risco de não renovação em etapa posterior, com separação temporal e prevenção de vazamento de informação.

Fora do MVP: implantação real de CRM/ERP, processamento de pagamentos, automação de contatos reais, atribuição multicanal completa e otimização de mídia. Marketing e Comercial fornecem contexto analítico.

## 5. Requisitos funcionais
| ID | Requisito | Critério de aceite |
|---|---|---|
| RF-01 | Identificar empresas e pessoas em fontes distintas | Chaves estáveis e vínculos rastreáveis; ambiguidades sinalizadas |
| RF-02 | Reconstruir jornada comercial | Histórico de etapas, inscrições, presença e compras com datas coerentes |
| RF-03 | Controlar contratos e renovações | Vigência, produto, status, predecessor e ausência de sobreposição ativa |
| RF-04 | Controlar direitos e consumo | Saldo por contrato e tipo de entregável; adicionais e expiração registrados |
| RF-05 | Consolidar financeiro | Valor bruto, descontos, parcelas, pagamentos e saldo conciliáveis |
| RF-06 | Monitorar relacionamento | Carteira, onboarding, contatos semanais e histórico por empresa |
| RF-07 | Consolidar satisfação | NPS trimestral e CSAT por consumo, com não respostas distinguíveis |
| RF-08 | Medir retenção e expansão | Coortes elegíveis, renovação, upsell, cancelamento e censura temporal separados |
| RF-09 | Calcular Health Score | Componentes documentados, reproduzíveis e calculados na data de referência |
| RF-10 | Disponibilizar BI | Indicadores reconciliados com as bases analíticas e filtros por período e produto |
| RF-11 | Avaliar qualidade | Testes de unicidade, integridade, domínio, completude e temporalidade |

## 6. Fontes propostas
| Fonte simulada | Conteúdo | Formato inicial proposto |
|---|---|---|
| CRM | Leads, oportunidades, histórico e vendas | JSON |
| ERP | Contratos, parcelas, pagamentos, ajustes | SQL |
| Eventos | Edições, inscrições e presenças | CSV |
| Educação | Diagnósticos, mentorias, consultorias, vídeos | JSON |
| CS | Carteiras, contatos, pesquisas e renovação | CSV/Excel |

Arquitetura proposta: fontes → Bronze → Silver → Gold → Analytics, BI e ML. Python, SQL, Faker e Pandas para geração inicial; Databricks, PySpark e Delta Lake para evolução. Escolhas técnicas ainda sujeitas a disponibilidade e custo.

## 7. Dimensionamento
| Registro | Referência para 72 meses |
|---|---:|
| Leads | 360.000 |
| Day Trainings | 360 |
| Participações Day Training | 360.000 |
| INICIAL | 72 edições |
| Participações INICIAL | 36.000 |
| Encontros BIG | 24 |
| Novos BIG | 1.440 |
| Novos Small | 2.160 |
| Sócios adicionais | 360 |

Volumes de referência, não contagens garantidas. Renovações, upsells, parcelas, consumo e interações serão derivados da simulação. Participações não equivalem a pessoas ou empresas únicas.

## 8. Requisitos não funcionais
- Reprodutibilidade por seed e configuração versionada.
- Dados exclusivamente sintéticos, sem informações reais de clientes.
- Preservação dos registros brutos e rastreabilidade das transformações.
- Testes automatizados e documentação de granularidade, chaves e métricas.
- Separação entre dados de referência limpos e defeitos introduzidos nas fontes.
- Nenhuma variável posterior à data de previsão poderá alimentar o modelo de risco.

## 9. Premissas e limites
Operação inicia sem carteira anterior; volumes variam em torno das referências; impactos da pandemia não serão simulados no MVP. Contratos sem desfecho até 31/12/2025 não são automaticamente churn. Taxas de renovação são parâmetros de geração, não evidência empírica. Relações comportamentais aprendidas em dados sintéticos refletem hipóteses do gerador.

As metas de CAC e SDR e a capacidade dos eventos apresentam tensões com os volumes informados. Não forçar simultaneamente todos os valores: distinguir metas, médias, vendas, presença, reativação e coortes. Atribuição de mídia não pode ser recuperada sem evidência de origem.

## 10. Próxima etapa
MER/DER, granularidade, chaves e cardinalidades; depois dicionário de dados e gerador sintético. Consultar `business_rules.md` para regras e pendências.
