# Sistema de Urna Eletrônica (UE)

## 1. Visão Geral e Objetivos do Projeto

### 1.1. Visão do Produto
O projeto consiste em modelar um sistema de votação eletrônica moderno e seguro, composto por dois módulos principais que operam de forma integrada:

- **UEg (Urna Eletrônica de Gerenciamento):** Módulo central, responsável pelo gerenciamento, configuração, totalização e auditoria das eleições.  
- **UEv (Urna Eletrônica de Votação):** Módulo de ponta, utilizado pelo eleitor para registrar seu voto de forma autônoma e segura.  

A arquitetura prevê que um único módulo de gerenciamento (**UEg**) possa suportar e gerenciar um grande número de terminais de votação (**UEv**).

### 1.2. Objetivos Estratégicos
- **Primário:** Desenvolver um modelo de software orientado a objetos completo, detalhado e coeso que represente todas as funcionalidades, entidades e regras de negócio do sistema UE.  
- **Secundário:** Criar uma arquitetura de solução que garanta segurança, autonomia operacional para os terminais de votação e integridade dos dados eleitorais.  
- **Terciário:** Produzir uma documentação clara e abrangente que permita a qualquer equipe de desenvolvimento compreender e implementar o sistema com o mínimo de ambiguidades.  

---

## 2. Escopo do Projeto

### 2.1. Inclusões (O que faremos)
- Levantamento, análise e detalhamento de todos os requisitos funcionais e não-funcionais do sistema.  
- Modelagem das entidades do domínio (**Eleitor, Candidato, Urna, Voto, etc.**).  
- Criação de **Diagramas de Casos de Uso (UML)** para ilustrar as interações dos usuários com os módulos **UEg** e **UEv**.  
- Desenvolvimento de **Diagramas de Classes (UML)** detalhados, com atributos, métodos e relacionamentos.  
- Elaboração de **Diagramas de Sequência ou Atividade (UML)** para modelar fluxos críticos (ex: processo de votação, sincronização de resultados).  
- Definição da **arquitetura da solução**, incluindo a interface de comunicação entre os módulos **UEg** e **UEv**.  

---

## 3. Análise Detalhada dos Requisitos

### 3.1. Requisitos Funcionais - Módulo de Gerenciamento (UEg)
- Gerenciar até **100 terminais de votação (UEv)** vinculados.  
- Cadastrar e validar novos terminais UEv.  
- Fornecer listas de **candidatos e eleitores** para cada UEv vinculada.  
- Centralizar e totalizar a quantidade de votos recebida de cada UEv.  
- Apresentar os resultados **consolidados e separados por UEv**.  
- Suportar resultados em **tabelas ou gráficos**.  
- Contabilizar e reportar votos **brancos e nulos**.  
- Identificar e reportar **eleitores ausentes**.  
- Garantir consistência dos dados de candidatos em todas as UEvs.  
- Realizar verificações de habilitação e elegibilidade a partir de um **banco de dados corporativo oficial**, assegurando operação offline da UEv e posterior reconciliação dos dados.  

### 3.2. Requisitos Funcionais - Módulo de Votação (UEv)
- Suportar até **8 cargos distintos** em um mesmo pleito.  
- Fluxo de votação do eleitor:
  1. Confirmar número de inscrição (autenticação).  
  2. Selecionar candidato (digitando número).  
  3. Confirmar voto.  
  4. Corrigir antes da confirmação (opcional).  
  5. Votar em branco.  
  6. Anular voto (nulo).  
- Após apuração interna, enviar resultados para UEg.  

### 3.3. Requisitos Não-Funcionais
- **Segurança e Integridade:** Impedir que um mesmo eleitor vote mais de uma vez.  
- **Autonomia Operacional:** UEv deve operar offline após configuração inicial.  
- **Conectividade:** Necessária apenas para:
  1. Carga inicial e autenticação.  
  2. Envio de resultados.  

### 3.4. Entidades do Domínio (Modelo de Dados)
- **Candidato:** Cargo, Nome, Apelido, Número, Fotografia.  
- **Eleitor:** Documento (ID único), Nome, Fotografia (opcional).  
- **Urna de Votação (UEv):** ID único, Status, Lista de Cargos, Lista de Candidatos, Lista de Eleitores.  
- **Voto:** Cargo, Número do Candidato (ou nulo/branco), Timestamp.  

---

## 4. Arquitetura da Solução Proposta

A arquitetura será baseada em **Cliente-Servidor Distribuído**:

- **Servidor (UEg):** Gerencia candidatos, eleitores, urnas e resultados.  
- **Cliente (UEv):** Terminal autônomo. Recebe configuração inicial, opera offline e envia boletim ao final.  

### Fluxo de Interação Principal
1. **Preparação:** Cadastro de candidatos, eleitores e UEvs.  
2. **Carga e Autenticação:** UEg valida e envia listas para UEv.  
3. **Votação (Offline):** UEv autentica eleitores e armazena votos.  
4. **Encerramento:** UEv encerra votação e apura votos.  
5. **Transmissão de Resultados:** UEv envia boletim de urna à UEg.  
6. **Totalização Final:** UEg totaliza, contabiliza ausências e gera relatórios.  

---

## 5. Fases do Projeto (Plano de Execução)

- **Fase 1 – Elicitação e Detalhamento (1 semana):** Sessões de brainstorming, definição de atores, regras de negócio.  
  - *Entregável:* Documento de Especificação de Requisitos.  

- **Fase 2 – Modelagem de Casos de Uso (1 semana):** Diagramas de Casos de Uso (UML).  
  - *Entregável:* Diagramas de Casos de Uso.  

- **Fase 3 – Modelagem Conceitual e Estática (2 semanas):** Diagrama de Classes (UML) com atributos, métodos e relacionamentos.  
  - *Entregável:* Diagrama de Classes detalhado.  

- **Fase 4 – Modelagem Dinâmica (1 semana):** Diagramas de Sequência dos 3 fluxos críticos.  
  - *Entregável:* Diagramas de Sequência.  

- **Fase 5 – Consolidação e Revisão (1 semana):** Revisão de todos os artefatos e documentação final.  
  - *Entregável:* Documento de Modelagem da Solução consolidado.  

---

## 6. Premissas, Restrições e Recomendações

- **Premissa:** As equipes responsáveis pelos módulos UEg e UEv manterão comunicação constante para garantir que a interface de integração entre os dois seja bem definida e consistente.

- **Restrição:** O foco exclusivo é na modelagem. Nenhum protótipo funcional será desenvolvido.

- **Recomendação:** Sugere-se a criação de um ator "Mesário" ou "Administrador da Seção" para a UEv, responsável por iniciar e encerrar a votação no terminal. Este é um exemplo de requisito que deve ser detalhado.

- **Recomendação:** Para garantir a unicidade do voto, a UEg deve ser a fonte da verdade para a lista de eleitores. Uma vez que um eleitor vota em qualquer UEv e o resultado é sincronizado, a UEg deve ser capaz de invalidar futuras tentativas de voto daquele eleitor em outras urnas (cenário de contingência). A operação offline da UEv torna este um desafio complexo a ser bem modelado.

