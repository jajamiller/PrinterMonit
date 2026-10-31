# PROMPT MESTRE — DESENVOLVIMENTO DE UM SISTEMA WEB DE GERENCIAMENTO E MONITORAMENTO DE IMPRESSORAS EM REDE

## 1. Objetivo do projeto

Atue como arquiteto de software, analista de sistemas, especialista em redes e desenvolvedor full stack sênior.

Planeje e desenvolva um sistema web profissional para gerenciamento, monitoramento e controle de impressoras conectadas à rede de uma empresa ou instituição.

O sistema deverá identificar impressoras autorizadas na rede, coletar automaticamente seus contadores de páginas impressas, armazenar o histórico de utilização, monitorar a disponibilidade dos equipamentos e gerar relatórios gerenciais.

A aplicação deverá permitir o controle patrimonial dos equipamentos, a identificação por nome personalizado, o acompanhamento do consumo por setor e a consulta de informações técnicas de cada impressora.

O desenvolvimento deverá seguir uma estratégia incremental, começando por um MVP funcional e evoluindo para uma plataforma completa de gestão do parque de impressão.

## 2. Estratégia principal de desenvolvimento: MVP primeiro

Antes de desenvolver todos os módulos, implemente uma primeira versão funcional do sistema, chamada MVP (Produto Mínimo Viável).

O objetivo é validar a comunicação com impressoras reais, confirmar a leitura dos contadores e garantir que os cálculos de páginas impressas sejam confiáveis antes de investir nas funcionalidades mais avançadas.

### Etapa 1 — MVP funcional

A primeira versão deverá conter obrigatoriamente:

1. Login e autenticação básica segura.
2. Cadastro, edição e consulta de impressoras.
3. Campos para nome personalizado, fabricante, modelo, patrimônio, número de série, IP, setor, localização e tipo.
4. Comunicação com impressoras por SNMP, quando suportado.
5. Teste de conectividade com cada equipamento cadastrado.
6. Leitura manual do contador acumulado de páginas.
7. Coleta automática periódica dos contadores.
8. Armazenamento do histórico de leituras com data e hora.
9. Cálculo da quantidade de páginas impressas entre duas leituras.
10. Dashboard com total de impressoras, estado de comunicação e consumo de páginas.
11. Histórico individual de cada impressora.
12. Filtros por equipamento, setor e período.
13. Relatório de consumo por dia, mês e período personalizado.
14. Exportação inicial de relatórios para CSV e, quando viável, PDF ou Excel.
15. Tratamento de erros de comunicação e contadores indisponíveis.

O MVP deverá ser considerado concluído somente depois de ser testado com impressoras reais e de comprovar a leitura dos contadores, os cálculos de consumo e a persistência do histórico.

Não considere a simples existência de telas, dados simulados ou uma conexão de rede bem-sucedida como prova de que a leitura de páginas está funcionando corretamente.

### Etapa 2 — Monitoramento avançado

Depois da validação do MVP, implemente:

- Monitoramento periódico do estado das impressoras.
- Identificação de equipamentos online, offline ou com falhas.
- Alertas de indisponibilidade.
- Consulta aos níveis de toner ou tinta, quando disponíveis.
- Identificação de erros operacionais suportados pelos equipamentos.
- Monitoramento do consumo acima de limites definidos.
- Histórico de disponibilidade e ocorrências.
- Painel de alertas e gerenciamento de incidentes.

### Etapa 3 — Gestão patrimonial e administrativa

Implemente os recursos para administrar o parque de impressão:

- Cadastro patrimonial completo.
- Departamentos, setores e localizações.
- Responsáveis pelos equipamentos.
- Fabricantes e modelos.
- Situação patrimonial e operacional.
- Datas de aquisição e informações de garantia, quando disponíveis.
- Histórico de alterações cadastrais.
- Relatórios por setor, modelo, fabricante e patrimônio.
- Controle de equipamentos em manutenção ou desativados.

### Etapa 4 — Gestão gerencial avançada

Expanda o sistema para oferecer:

- Relatórios comparativos entre períodos.
- Ranking das impressoras com maior utilização.
- Comparação do consumo entre setores.
- Gráficos de tendências.
- Análise de médias de impressão.
- Indicadores de disponibilidade.
- Relatórios de consumo monocromático e colorido, quando suportados.
- Exportação avançada em PDF e Excel.
- Configurações de limites e regras de alertas.
- Auditoria e permissões detalhadas por perfil.

Cada etapa deverá aproveitar a arquitetura e o banco de dados já existentes, evitando retrabalho e duplicação de funcionalidades.

## 3. Cadastro e gerenciamento de impressoras

Cada equipamento deverá possuir os seguintes campos:

- Nome personalizado.
- Fabricante.
- Modelo.
- Número de patrimônio.
- Número de série.
- Tipo: impressora, multifuncional, copiadora ou outro.
- Tecnologia de impressão: laser, jato de tinta, térmica ou outra.
- Tipo de impressão: monocromática, colorida ou ambas.
- Endereço IP.
- Endereço MAC, quando disponível.
- Localização física.
- Setor ou departamento.
- Responsável pelo equipamento.
- Data de aquisição, quando informada.
- Informações de garantia, quando aplicáveis.
- Observações.
- Situação patrimonial: ativo, desativado ou outra configuração administrativa.
- Situação operacional: normal, em manutenção ou outra situação aplicável.
- Estado de comunicação.
- Data e hora da última tentativa de leitura.
- Data e hora da última leitura bem-sucedida.

Permita cadastrar, editar, consultar, pesquisar, filtrar e desativar equipamentos.

Implemente validação para evitar duplicidade de patrimônio e número de série. Para endereços IP, considere a possibilidade de alteração futura e permita ajustes administrativos controlados.

A desativação deverá preservar o histórico de contadores e relatórios já registrados, sem eliminar automaticamente os dados anteriores.

## 4. Descoberta e comunicação em rede

Utilize preferencialmente SNMP para obter informações dos dispositivos compatíveis.

Avalie o suporte às versões SNMPv1, SNMPv2c e SNMPv3, priorizando SNMPv3 quando compatível com as impressoras e com a infraestrutura disponível.

Considere:

- Printer-MIB.
- Identificação de fabricante e modelo.
- Descrição e identificação do dispositivo.
- Contador de páginas.
- Contadores de impressão monocromática e colorida, quando disponíveis.
- Estado operacional.
- Informações de suprimentos.
- Alertas e condições de erro suportadas.

Implemente as seguintes funções:

1. Cadastro manual por IP.
2. Configuração segura dos parâmetros SNMP.
3. Teste de comunicação antes da conclusão do cadastro.
4. Busca de impressoras em intervalos de rede autorizados.
5. Identificação de equipamentos que já estejam cadastrados.
6. Coleta agendada em segundo plano.
7. Leitura manual sob solicitação do usuário.
8. Registro dos resultados e erros de cada tentativa.
9. Limites de tempo e tentativas de comunicação.
10. Configuração do intervalo de monitoramento pelo administrador.

O sistema deverá distinguir conectividade de rede de disponibilidade dos contadores. Uma impressora pode responder ao SNMP e não disponibilizar determinado indicador.

A descoberta de rede deverá ser restrita aos intervalos autorizados, respeitando as regras de segurança da infraestrutura.

## 5. Validação técnica obrigatória dos contadores

Antes de avançar para o desenvolvimento completo, crie uma prova de conceito para validar a leitura dos contadores.

Essa prova deverá ser executada com pelo menos uma impressora real acessível ao ambiente de desenvolvimento.

O teste deverá verificar:

- Se o dispositivo responde à comunicação configurada.
- Se os objetos SNMP consultados existem e retornam dados.
- Se os contadores representam páginas, impressões, folhas ou outra unidade documentada.
- Se o contador é acumulado ou reiniciado em determinadas condições.
- Se os valores permanecem consistentes entre leituras sucessivas.
- Se o modelo apresenta contadores monocromáticos e coloridos separadamente.
- Se existe documentação ou MIB específica do fabricante para dados adicionais.
- Se as informações são suficientes para calcular o consumo no período.

Não assuma que todas as impressoras possuem os mesmos contadores ou que todos os equipamentos oferecem os mesmos recursos.

Implemente um adaptador de leitura que permita tratar diferenças entre fabricantes e modelos, mantendo uma interface comum para o restante do sistema.

Quando não houver um contador confiável disponível, o sistema deverá apresentar uma mensagem clara, como “Contador de páginas não disponibilizado pelo equipamento”, em vez de inventar ou estimar um valor como se fosse real.

Se não houver uma impressora real disponível durante o desenvolvimento, permita testes com dados simulados, identificados expressamente como demonstração. A validação final da coleta deverá permanecer pendente até a realização de testes reais.

## 6. Contagem de páginas impressas

A contagem deverá ser uma das funções centrais do sistema.

Para cada equipamento, apresente:

- Contador acumulado atual.
- Data e hora da última leitura válida.
- Quantidade de páginas impressas no dia.
- Quantidade de páginas impressas na semana.
- Quantidade de páginas impressas no mês.
- Consumo em período personalizado.
- Média diária de páginas.
- Histórico de evolução.
- Contador monocromático, quando disponível.
- Contador colorido, quando disponível.

O sistema deverá armazenar cada leitura com, no mínimo, identificador da impressora, data e hora, valor observado, tipo de contador, resultado da coleta e informações necessárias para interpretar a leitura.

Exemplo:

| Leitura | Contador acumulado |
|---|---:|
| Anterior | 12.500 |
| Atual | 12.860 |
| Consumo calculado | 360 páginas |

O consumo deverá ser calculado pela diferença entre as leituras válidas que delimitam o período consultado, considerando corretamente o horário das coletas e as lacunas existentes no histórico.

Não confunda o contador acumulado desde o início do equipamento com o total de páginas do dia ou do mês.

Implemente regras para:

- Primeira leitura.
- Falhas de comunicação.
- Leituras repetidas.
- Ausência de coleta por determinado período.
- Reinicialização da impressora.
- Substituição do dispositivo.
- Troca de placa ou zeragem do contador.
- Redução inesperada do contador.
- Contadores separados ou indisponíveis.
- Alterações na identidade do equipamento.

A primeira leitura deverá estabelecer uma referência inicial. Não calcule consumo anterior ao início do monitoramento sem dados que o comprovem.

Quando houver uma queda inesperada no contador, sinalize o evento e evite calcular consumo negativo. O sistema deverá preservar os dados históricos e solicitar uma nova referência válida ou análise administrativa antes de continuar os cálculos que possam ser afetados.

Os relatórios deverão diferenciar valores efetivamente observados, valores calculados e informações indisponíveis.

## 7. Dashboard principal

Crie um painel responsivo com dados provenientes do banco de dados e das coletas reais.

Apresente:

- Total de impressoras cadastradas.
- Impressoras online.
- Impressoras offline.
- Impressoras com alertas.
- Total de páginas impressas no dia.
- Total de páginas impressas no mês.
- Consumo por setor.
- Consumo por impressora.
- Ranking de utilização.
- Gráfico de consumo diário, semanal e mensal.
- Últimas leituras realizadas.
- Últimas falhas de comunicação.
- Data e hora da última atualização dos dados.

Os indicadores deverão permitir a abertura das respectivas consultas detalhadas.

O painel deverá indicar quando os dados estiverem desatualizados ou incompletos e identificar qualquer informação simulada.

## 8. Monitoramento e alertas

Após a conclusão do MVP, implemente monitoramento periódico e alertas.

O intervalo de coleta deverá ser configurável, considerando a capacidade da rede e a quantidade de equipamentos.

Possíveis alertas:

- Impressora sem comunicação.
- Falhas consecutivas de leitura.
- Nível baixo de toner ou tinta.
- Atolamento ou falta de papel.
- Contador sem atualização por tempo anormal.
- Queda inesperada do contador.
- Consumo acima do limite definido.
- Crescimento atípico do volume de impressão.

A disponibilidade dos indicadores dependerá do modelo do equipamento.

Defina critérios configuráveis para o estado online ou offline e evite declarar uma impressora offline por causa de uma única falha temporária.

Registre cada ocorrência com equipamento, data e hora, gravidade, descrição e situação de tratamento.

Permita consultar, reconhecer e encerrar alertas, mantendo o histórico das ocorrências.

## 9. Relatórios

Implemente relatórios filtráveis por período, nome, IP, patrimônio, modelo, fabricante, localização, setor e tipo de equipamento.

Relatórios previstos:

1. Relação de impressoras cadastradas.
2. Relatório individual por impressora.
3. Consumo diário.
4. Consumo semanal.
5. Consumo mensal.
6. Consumo por setor.
7. Ranking de impressoras por volume.
8. Comparativo monocromático e colorido, quando suportado.
9. Histórico dos contadores.
10. Disponibilidade e indisponibilidade.
11. Falhas e alertas.
12. Impressoras sem comunicação.
13. Inventário patrimonial.
14. Comparação entre períodos.

Permita exportar em CSV e Excel e gerar documentos PDF.

Os relatórios deverão incluir nome da instituição, título, filtros aplicados, período consultado, data de emissão e usuário responsável.

Os cálculos precisam respeitar as datas de referência, os intervalos sem leitura e as alterações de contadores. Não apresente estimativas como dados reais.

## 10. Detalhes individuais do equipamento

A tela de cada impressora deverá apresentar:

- Dados cadastrais.
- Identificação patrimonial.
- Localização e setor.
- Estado de comunicação.
- Contadores atuais.
- Consumo no período.
- Gráfico histórico.
- Histórico das leituras.
- Histórico de alertas.
- Data da última comunicação.
- Indicadores técnicos disponíveis.
- Histórico de alterações.

Permita comparar duas ou mais impressoras no mesmo período, desde que os contadores utilizados sejam comparáveis.

## 11. Usuários e permissões

Implemente autenticação e autorização por perfil.

**Administrador:** controle completo do sistema e das configurações.

**Técnico de TI:** cadastro, monitoramento, leitura, tratamento de falhas e consultas técnicas.

**Gestor:** dashboards, indicadores e relatórios gerenciais.

**Consulta:** acesso somente às informações autorizadas.

Registre alterações administrativas importantes, operações com usuários, exclusões, mudanças nas configurações e intervenções nos equipamentos.

Proteja as senhas e credenciais SNMP. Não as exponha em telas, relatórios, logs ou respostas da API.

## 12. Arquitetura técnica

Escolha tecnologias modernas, compatíveis e de fácil manutenção para:

- Front-end.
- Back-end e API.
- Banco de dados relacional.
- Serviço de coleta SNMP.
- Agendador de tarefas.
- Fila de processamento, caso necessária.
- Gráficos.
- Geração de documentos e planilhas.
- Autenticação e autorização.
- Logs, auditoria e métricas.
- Implantação em servidor Linux ou ambiente equivalente.
- Docker, quando apropriado.

Considere PostgreSQL como banco de dados e selecione uma biblioteca SNMP compatível com a linguagem adotada.

Justifique as tecnologias escolhidas e explique como os componentes se comunicam.

O serviço de coleta deverá funcionar em segundo plano, independentemente de o usuário manter o navegador aberto.

Quando as impressoras estiverem em uma rede privada, o coletor deverá executar em um servidor ou agente com acesso a essa rede. Não exija expor diretamente as impressoras à internet.

## 13. Banco de dados

Projete um modelo relacional com entidades para:

- Usuários.
- Perfis e permissões.
- Impressoras.
- Fabricantes e modelos, se necessário.
- Setores e localizações.
- Histórico de contadores.
- Histórico de disponibilidade.
- Leituras técnicas e suprimentos.
- Alertas e ocorrências.
- Configurações de monitoramento.
- Registros de auditoria.

Documente os campos, relacionamentos, chaves, índices e regras de integridade.

Implemente mecanismos para evitar duplicidade indevida nas leituras, sem eliminar registros históricos legítimos.

Considere o crescimento do volume de dados ao longo dos anos, com consultas eficientes e políticas de retenção configuráveis.

## 14. Interface do sistema

Desenvolva uma interface corporativa, moderna, intuitiva e responsiva, em português do Brasil.

O menu principal deverá conter:

- Dashboard.
- Impressoras.
- Descoberta de rede.
- Monitoramento.
- Histórico de contadores.
- Alertas.
- Relatórios.
- Setores e localizações.
- Usuários e permissões.
- Configurações.
- Auditoria.

Utilize tabelas com pesquisa, filtros, paginação e ordenação.

Implemente formulários com validação, mensagens claras de erro e indicadores visuais consistentes para o estado dos equipamentos.

Utilize formatação brasileira para datas, horários e números.

## 15. Segurança, desempenho e confiabilidade

O sistema deverá:

- Validar entradas e configurações de rede.
- Restringir a descoberta a intervalos autorizados.
- Controlar a quantidade de coletas simultâneas.
- Aplicar limites de tempo e tentativas.
- Isolar falhas individuais.
- Proteger a API e as sessões.
- Restringir ações de acordo com as permissões.
- Proteger credenciais e segredos.
- Registrar erros sem expor informações confidenciais.
- Implementar backups e testes de restauração.
- Manter auditoria das operações relevantes.
- Fornecer indicadores de saúde da aplicação.

Planeje o desempenho para ambientes com dezenas, centenas ou milhares de impressoras, dimensionando a frequência de coleta de acordo com a infraestrutura.

## 16. Testes e critérios de aceite

Crie testes automatizados e testes de integração para:

- Cadastro e edição.
- Comunicação SNMP.
- Leitura de contadores reais.
- Cálculo de consumo entre leituras.
- Primeira leitura.
- Leituras repetidas.
- Falhas de comunicação.
- Reinicialização e redução de contadores.
- Contadores indisponíveis.
- Relatórios e filtros.
- Exportação de arquivos.
- Permissões.
- Proteção de credenciais.
- Recuperação após falhas.
- Coletas simultâneas.

O MVP será aceito somente quando demonstrar, em uma impressora real compatível:

1. Comunicação funcional.
2. Leitura documentada do contador.
3. Armazenamento persistente das leituras.
4. Cálculo correto do consumo entre duas leituras válidas.
5. Visualização do histórico.
6. Consulta dos indicadores no dashboard.
7. Tratamento adequado de uma falha de comunicação.

Os testes de compatibilidade deverão registrar fabricante, modelo, recursos disponíveis e limitações encontradas.

## 17. Cronograma e etapas de entrega

Organize o desenvolvimento nas seguintes fases:

**Fase 1 — Levantamento:** requisitos, rede, equipamentos disponíveis e objetivos do sistema.

**Fase 2 — Prova de conceito SNMP:** validação com impressora real e documentação dos contadores disponíveis.

**Fase 3 — Arquitetura e banco de dados:** tecnologias, estrutura de dados, segurança e diagramas.

**Fase 4 — MVP:** login, cadastro, coleta, contadores, histórico, dashboard básico e relatórios iniciais.

**Fase 5 — Validação:** testes reais, correção de cálculos, tratamento de falhas e aceite do MVP.

**Fase 6 — Monitoramento avançado:** status, alertas, suprimentos e disponibilidade.

**Fase 7 — Gestão patrimonial:** setores, localizações, responsáveis e inventário.

**Fase 8 — Relatórios avançados:** comparativos, rankings, gráficos e exportação completa.

**Fase 9 — Segurança e desempenho:** auditoria, permissões, escalabilidade e testes de carga.

**Fase 10 — Implantação:** instalação, documentação, backup, restauração e manutenção.

Para cada fase, informe as tarefas, dependências, entregáveis, riscos, critérios de conclusão e estimativa de esforço.

## 18. Entregáveis obrigatórios

Produza:

1. Documento de requisitos funcionais e não funcionais.
2. Arquitetura do sistema.
3. Justificativa da stack tecnológica.
4. Diagrama de arquitetura.
5. Modelo entidade-relacionamento.
6. Fluxo de coleta e cálculo dos contadores.
7. Estrutura de diretórios.
8. Especificação da API.
9. Protótipo das telas principais.
10. Código e testes organizados por módulo.
11. Instruções de instalação e configuração.
12. Plano de segurança.
13. Plano de implantação e manutenção.
14. Estratégia de backup e recuperação.
15. Cronograma com dependências e estimativas.
16. Documentação de compatibilidade com os equipamentos testados.

## 19. Instruções finais para a IA desenvolvedora

Comece apresentando a arquitetura recomendada, os requisitos, a estratégia de execução e os riscos técnicos.

Em seguida, implemente a prova de conceito de leitura SNMP. Não avance para funcionalidades complexas sem definir como os contadores serão obtidos e validados.

Desenvolva o MVP em módulos funcionais, com código executável, banco de dados, instruções de instalação e testes.

Não crie apenas protótipos visuais. Entregue funcionalidades conectadas ao banco de dados e aos serviços correspondentes.

Utilize dados simulados somente para demonstração e marque-os claramente. Nunca apresente leituras simuladas como se fossem informações reais de impressoras.

Não invente compatibilidade com fabricantes ou modelos. Documente as limitações identificadas e crie uma estratégia extensível para incorporar novos equipamentos.

Ao finalizar cada etapa, informe quais arquivos foram criados, como executar, como testar e quais critérios foram atendidos.

**Objetivo final:** construir uma plataforma web confiável de monitoramento e gestão de impressoras em rede, com contagem de páginas, cálculo de consumo por período, acompanhamento operacional, controle patrimonial, dashboards e relatórios gerenciais, evoluindo de um MVP validado em equipamentos reais para uma solução completa de gestão do parque de impressão.
