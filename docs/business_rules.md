# ERIS | Catálogo de regras de negócio

**Versão:** 1.1 — revisão após modelagem conceitual.

## Produtos
| Produto | Preço | Duração | Condições |
|---|---:|---|---|
| Day Training | R$ 1.000 | 8h–18h | Presencial nacional, CNPJ ativo, 5/mês, cerca de 1.000 participantes |
| INICIAL | R$ 30.000 | 3 dias | Presencial SP, ingresso individual, 1/mês, cerca de 500 participantes |
| BIG | R$ 250.000 | 12 meses | Faturamento anual > R$ 1 milhão e ≥ 10 funcionários |
| Small | R$ 75.000 | 12 meses | Sem mínimo de faturamento ou funcionários |

## Comercial
| ID | Regra |
|---|---|
| COM-01 | Day Training pode ser repetido; seu valor é abatido na compra do INICIAL. INICIAL também tem venda direta. |
| COM-02 | Sócios e funcionários estratégicos podem participar do INICIAL com ingressos individuais; não há preparação obrigatória. |
| COM-03 | BIG e Small são oferecidos após participação no INICIAL; Small pode ser oferecido a não elegíveis ou a quem recusa BIG. |
| COM-04 | Não compradores dos programas permanecem em nutrição por e-mail. |
| COM-05 | BIG permite sócios adicionais por R$ 50 mil cada; Small não permite. |
| COM-06 | Na contratação BIG durante a imersão, cada ingresso elegível gera desconto de R$ 30 mil × 0,5^(posição − 1), independentemente do abatimento Day Training. |
| COM-07 | BIG posterior à imersão e renovação usam preço sem desconto da imersão. Small nunca recebe esse desconto. |
| COM-08 | Comissão comercial de 5% sobre valor da venda. |
| COM-09 | Cliente é reconhecido após participação no INICIAL; o contratante dos programas é a empresa. |
| COM-10 | Comercial coleta faturamento e repassa informações ao CS; transferência ao financeiro é manual. |

Exemplo: três sócios no BIG, valor bruto R$ 350.000, descontos R$ 30.000 + R$ 15.000 + R$ 7.500, líquido R$ 297.500.

## Marketing e funil
| ID | Regra |
|---|---|
| MKT-01 | Aquisição por Instagram, Meta Ads, Google Ads, YouTube, indicações, eventos e conteúdo dos fundadores; sem prospecção ativa. |
| MKT-02 | LP integrada ao CRM; origem do lead se perde nessa integração. |
| MKT-03 | Cadastro: nome, telefone, e-mail, CNPJ, faturamento, segmento, cargo e funcionários. |
| MKT-04 | Todos os leads passam pelo SDR; classificações MQL, SQL, qualificado e desqualificado. |
| MKT-05 | Campanhas regionais por Day Training; cidades escolhidas pela concentração de leads; reativação permitida. |
| MKT-06 | Mídia paga R$ 1 milhão/mês; 5 mil leads/mês; CAC INICIAL < R$ 1.500; ROAS ≥ 5. |
| VEN-01 | Distribuição automática conforme disponibilidade; até três tentativas de contato. |
| VEN-02 | SDR por telefone, closer por videochamada, acompanhamento WhatsApp. |
| VEN-03 | Funil: captação, contato, qualificação, oportunidade, proposta, negociação, venda. CRM mantém histórico. |
| VEN-04 | Meta SDR: 10 reuniões agendadas/dia; closer: 2 vendas a cada 5 reuniões. |
| VEN-05 | Principal perda: falta de qualificação, inclusive cadastro incorreto. |
| VEN-06 | Referências: 10% Day Training → INICIAL; por turma INICIAL, pelo menos 20 BIG, cinco com sócio adicional, e cerca de 30 Small. Três ou mais sócios são raros. |
| VEN-07 | Identificar o responsável atual pelo lead. |

Equipe comercial: 1 diretor, 1 gerente, 2 coordenadores (SDR/closer), 20 SDRs, 10 closers e 1 analista de dados. Marketing interno.

## Entregáveis
| Serviço | BIG | Small | Valor unitário BIG |
|---|---:|---:|---:|
| Encontro trimestral SP | 4 | 0 | R$ 20.000 |
| Imersão complementar | 10 | 5 | R$ 3.000 |
| Mentoria individual | 20 | 10 | R$ 3.000 |
| Consultoria presencial | 2 | 0 | R$ 25.000 |
| Diagnóstico | 1 | 1 | R$ 10.000 |
| Plataforma de vídeos | 12 meses | 0 | R$ 500/mês |
| CS | 12 meses | 12 meses | R$ 14.000/ano |

Total BIG: R$ 250.000. Valores mensais fracionários exigem ajuste de centavos.

| ID | Regra |
|---|---|
| ENT-01 | Onboarding em até 7 dias após fechamento; liberação dos entregáveis após conclusão. |
| ENT-02 | Encontros BIG trimestrais em SP, participação esperada de todos; ausência perde o encontro. |
| ENT-03 | Mentorias individuais; especialidades definidas pelo diretor responsável pelo diagnóstico. |
| ENT-04 | Qualquer colaborador vinculado à empresa pode usar ingressos complementares. |
| ENT-05 | Diagnóstico único por empresa, sem multiplicação por sócio. |
| ENT-06 | Sócio adicional BIG acrescenta 5 ingressos, 10 mentorias e 1 consultoria, sem encontros adicionais; inclusão durante vigência proporcional ao tempo restante em preço e quantidade. |
| ENT-07 | Consumo antecipado permite compra adicional ou upsell; saldo não transfere para renovação. |
| ENT-08 | Preços de referência dos entregáveis usados para compras adicionais, cancelamentos e créditos de upsell. |
| ENT-09 | Registrar sessões de visualização dos conteúdos educacionais. |
| ENT-10 | Visualizações devem estar associadas a um direito de acesso válido. |
| ENT-11 | Consumo de vídeos não reduz a quantidade de meses de acesso contratados. |
| ENT-12 | Movimentações decorrentes de aditivos devem preservar sua origem. |
| ENT-13 | Registrar presença e ausência nos encontros esperados. |

## Contratos e financeiro
| ID | Regra |
|---|---|
| CTR-01 | Uma empresa possui no máximo um contrato ativo; empresas distintas exigem contratos próprios. |
| CTR-02 | BIG renova após quatro encontros frequentados ou 12 meses, o que ocorrer primeiro; Small tem vigência anual. |
| CTR-03 | Upsell Small → BIG encerra contrato anterior e inicia novo; valor integral se tudo consumido, crédito de saldo não consumido caso contrário, conforme tabela. |
| CTR-04 | Cancelamento sem multa: comparar valor consumido pela tabela com pagamentos; cobrar diferença ou devolver excedente. |
| CTR-05 | Indicação gera crédito na próxima renovação: INICIAL R$ 3 mil, Small R$ 6 mil, BIG R$ 10 mil. |
| CTR-06 | Pix, boleto e cartão; parcelamento até 12 vezes. |
| CTR-07 | Benefícios decorrentes de indicações devem possuir origem rastreável. |

## Customer Success
| ID | Regra |
|---|---|
| CS-01 | Equipe: 1 gerente, 2 coordenadores (um por programa), 10 CSMs BIG e 5 Small. |
| CS-02 | Contato semanal com clientes. |
| CS-03 | NPS trimestral; CSAT após cada entregável consumido. |
| CS-04 | CS responsável pela renovação; meta 50% em ambos. |
| CS-05 | Taxas de referência simuladas: BIG 35%, Small 40%. |
| CS-06 | Motivos de não renovação: baixa percepção de valor, dificuldades financeiras, falta de tempo e baixo engajamento. |
| CS-07 | Referência de expansão Small: 5 a 10 upsells após um ano, denominador ainda não definido. |
| CS-08 | Acompanhar mensalmente a percepção de valor. |
| CS-09 | Avaliar a intenção de renovação nos últimos 90 dias de contrato. |
| CS-10 | Registrar objetivos empresariais e acompanhar sua evolução. |
| CS-11 | Registrar reclamações e acompanhar sua resolução. |

## Decisões de implementação e pendências
Não exigem nova rodada de discovery; registrar decisões quando implementadas.

| Tema | Tratamento inicial proposto (não confirmado) |
|---|---|
| Tabela Small | Imersões R$ 15 mil, mentorias R$ 30 mil, diagnóstico R$ 10 mil, CS R$ 20 mil/ano; total R$ 75 mil. CS tem valor diferente do BIG. |
| Proporcionalidade de sócios | Definir base temporal e arredondamento de quantidades inteiras; preservar histórico de alterações. |
| Indicação | Definir acumulação por indicado, teto e validade dos créditos. |
| Cancelamento | Definir teto da cobrança, tratamento de serviços contínuos e descontos; não presumir que valor de tabela e líquido são iguais. |
| Upsell | Definir saldo valorizado, tratamento de adicionais e serviços contínuos. |
| Renovação | Separar oportunidade de renovação, contrato renovado, upsell e churn; não contar contrato vigente como perdido. |
| Funil | Definir evento de venda ganha, elegibilidade efetiva, no-show e reativação. |
| CAC/ROAS | Definir custos, coorte e atribuição; não inventar origem ausente. |
| Dados sintéticos | Introduzir duplicidades, nulos, divergências e formatos inconsistentes nas fontes, preservando referência limpa para testes. |
| Calendário | Sem carteira anterior a 2020 e sem choque pandêmico no MVP; eventos e pagamentos posteriores ao corte não observados. |

