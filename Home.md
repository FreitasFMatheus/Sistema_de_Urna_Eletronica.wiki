# Sistema de Urna Eletrônica (UE)

## 1. Visão Geral e Objetivos do Projeto

### 1.1. Visão do Produto
O projeto consiste em modelar um sistema de votação eletrônica moderno e seguro, composto por dois módulos principais que operam de forma integrada:

- **UEg (Urna Eletrônica de Gerenciamento):** O módulo central, responsável pelo gerenciamento, configuração, totalização e auditoria das eleições.  
- **UEv (Urna Eletrônica de Votação):** O módulo de ponta, utilizado pelo eleitor para registrar seu voto de forma autônoma e segura.  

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
- Criação de **Diagramas de Casos de Uso (UML)** para ilustrar as interações dos usuários (atores) com os módulos UEg e UEv.  
- Desenvolvimento de **Diagramas de Classes (UML)** detalhados, com atributos, métodos e relacionamentos.  
- Elaboração de **Diagramas de Sequência ou Atividade (UML)** para modelar os fluxos de trabalho mais críticos (ex: processo de votação, sincronização de resultados).  
- Definição da **arquitetura da solução**, incluindo a interface de comunicação entre os módulos UEg e UEv.  

---

## 3. Análise Detalhada dos Requisitos

Esta seção detalha os requisitos iniciais fornecidos, que devem ser a base para um refinamento posterior.

### 3.1. Requisitos Funcionais - Módulo de Gerenciamento (UEg)
- Deve ser capaz de gerenciar até **100 terminais de votação (UEv)** vinculados.  
- Deve possuir uma função para **cadastrar e validar** novos terminais UEv.  
- Deve fornecer as **listas de candidatos e de eleitores** para cada UEv vinculada.  
- Deve **centralizar e totalizar** a quantidade de votos recebida de cada UEv.  
- Deve apresentar os resultados **consolidados e também separados por UEv**.  
- A apresentação dos resultados deve suportar formatos de **tabelas ou gráficos**.  
- Deve contabilizar e reportar o total de **votos brancos e nulos**.  
- Deve identificar e reportar a lista de **eleitores ausentes** (aqueles que estavam na lista, mas não votaram).  
- Deve garantir que os **dados dos candidatos** (cargo, nome, apelido, número, foto) sejam fornecidos de forma idêntica a todas as UEvs.  
- Deve realizar todas as verificações de habilitação e elegibilidade dos eleitores a partir de um **banco de dados corporativo já existente**, utilizado como fonte oficial de verdade.  
  - O módulo de gerenciamento (UEg) acessará este banco para compor e distribuir a lista de eleitores para cada seção/UEv, garantindo consistência e evitando duplicidades.  
  - Durante a votação, a UEv operará com um **recorte assinado dessa lista**, assegurando funcionamento offline e posterior reconciliação dos dados na totalização.  

### 3.2. Requisitos Funcionais - Módulo de Votação (UEv)
- Deve suportar eleições para até **8 cargos distintos** em um mesmo pleito.  
- O fluxo de votação para o eleitor deve incluir as seguintes ações:
  - Confirmar número de inscrição (**autenticação do eleitor**).  
  - Selecionar um candidato (**digitando seu número**).  
  - Confirmar o voto no candidato selecionado.  
  - Possibilidade de corrigir e selecionar um novo candidato antes da confirmação.  
  - Opção para **votar em branco**.  
  - Opção para **anular o voto (voto nulo)**.  
- Após a apuração interna dos votos, a UEv deve solicitar comunicação com a UEg para enviar os resultados totalizados.  

### 3.3. Requisitos Não-Funcionais
- **Segurança e Integridade:** O sistema deve ter um mecanismo robusto para impedir que um mesmo eleitor vote mais de uma vez, seja na mesma UEv ou em UEvs diferentes.  
- **Autonomia Operacional:** Uma vez que a UEv seja autenticada e carregada com os dados da eleição pela UEg, ela deve operar de forma totalmente autônoma, sem necessidade de conexão de rede contínua.  
- **Conectividade:** A conexão de rede entre UEv e UEg só é necessária em dois momentos:  
  1. Para carga inicial e autenticação da urna.  
  2. Para envio dos resultados apurados.  

### 3.4. Entidades do Domínio (Modelo de Dados)
- **Candidato:**  
  - Atributos: Cargo, Nome, Apelido, Número, Fotografia.  
- **Eleitor:**  
  - Atributos: Número do Documento (identificador único), Nome, Fotografia (opcional).  
- **Urna de Votação (UEv):**  
  - Atributos: Identificador Único, Status (Cadastrada, Validada, Em Operação, Finalizada), Lista de Cargos, Lista de Candidatos, Lista de Eleitores.  
- **Voto:**  
  - Atributos: Cargo, Número do Candidato (pode ser nulo ou branco), Timestamp.  

---

### 4. Casos de Uso
Atores:

<img width="696" height="267" alt="image" src="https://github.com/user-attachments/assets/edbdf969-7822-4535-9ba9-1a82c4ce4379" />


Eleitor – interage com o terminal de votação (UEv) para autenticar e registrar seu voto.

Adm (Administrador/Mesário) – gerencia urnas, candidatos e eleitores, prepara e encerra a eleição, totaliza e valida resultados (via UEg).

Banco de dados da Entidade -  de onde vem as informações necessárias para identificação de cada candidato/ eleitor

Nota: a nomenclatura UEg e UEv nos campos abaixo são apenas para identificação e guia visual para o processo de desenvolvimento, todas elas contam apenas como um sistema único e singular que é desenvolvido durante o projeto, a separação da nomenclatura de UEg e UEv é apenas um guia e deve ser lida apenas como "Sistema".

## UEg Casos:

UC-G01 – Cadastrar UEv

Descrição: O administrador cadastra uma nova urna de votação. O Sistema UE (UEg) valida e armazena o registro, atribuindo um identificador único.

<img width="1028" height="340" alt="image" src="https://github.com/user-attachments/assets/52b45822-09b6-4084-889d-706ba27872c1" />


UC-G02 – Cadastrar Candidatos

Descrição: O administrador informa dados do candidato vindo do banco de dados descrito em UC-DB02 (cargo, nome, apelido, número, fotografia). O Sistema UE (UEg) valida e salva o registro, preparando a lista para envio às urnas de votação.

<img width="860" height="287" alt="image" src="https://github.com/user-attachments/assets/ad045326-e9f4-4aca-bbac-bd20ae5174a5" />


UC-G03 – Cadastrar Eleitores

Descrição: O administrador importa/verifica a lista de eleitores a partir do banco de dados existente descrito em UC-DB02. O Sistema UE (UEg) valida os documentos e vincula os eleitores ao pleito.

<img width="832" height="282" alt="image" src="https://github.com/user-attachments/assets/6a69668e-fd82-4730-9877-28eca81461a8" />


UC-G04 – Preparar Eleição

Descrição: O administrador reúne listas de candidatos e eleitores, gera pacotes assinados e envia para as urnas de votação. Cada UEv é marcada como pronta para operar.

<img width="819" height="258" alt="image" src="https://github.com/user-attachments/assets/918a3ee7-d0ad-41ec-b6b2-09f7d73ac9ca" />


UC-G05 – Receber Resultados

Descrição: Após o encerramento da votação, cada UEv transmite o boletim de resultados. O Sistema UE (UEg) recebe, valida as assinaturas e integra os dados.

<img width="864" height="287" alt="image" src="https://github.com/user-attachments/assets/98de47cb-9f2d-4211-8848-6aef490eb8b2" />


UC-G06 – Totalizar Votos

Descrição: O administrador solicita a totalização. O Sistema UE (UEg) soma os boletins de todas as urnas, contabiliza votos válidos, brancos, nulos e ausentes, e gera relatórios consolidados para ser enviado para banco de dados da empresa descrito em UC-DB03.

<img width="855" height="271" alt="image" src="https://github.com/user-attachments/assets/0d372b59-9b08-4aec-989f-281100f131d6" />


UC-G07 – Encerrar Votação

Descrição: Ao final do período de votação, o administrador comanda o encerramento. O Sistema UE (UEg) bloqueia novas autenticações, solicita os boletins de cada UEv e consolida os resultados para envio e auditoria.

<img width="846" height="280" alt="image" src="https://github.com/user-attachments/assets/cf6d465c-5175-4740-9ae6-3e1ed5650ffe" />



## UEv casos:

UC-V01 – Autenticar Eleitor

Descrição: O eleitor informa seu número de inscrição e realiza validação biométrica. Se os dados forem válidos, o Sistema UE (UEv) habilita o eleitor para votar.

<img width="761" height="266" alt="image" src="https://github.com/user-attachments/assets/e286abaa-65ba-4895-89ea-b2f04a83ccb9" />


UC-V02 – Registrar Voto

Descrição: O eleitor digita o número do candidato, confirma sua escolha e o Sistema UE (UEv) registra o voto.

<img width="782" height="272" alt="image" src="https://github.com/user-attachments/assets/72c5070b-f2d6-4237-809a-446bdcf7b8f8" />


UC-V03 – Corrigir Voto (extensão de Registrar Voto)

Descrição: Antes de confirmar, o eleitor pode corrigir sua escolha. O Sistema UE (UEv) apaga a seleção anterior e permite uma nova entrada.

<img width="796" height="253" alt="image" src="https://github.com/user-attachments/assets/aa37f322-6729-4617-a920-b811d5b8367c" />


UC-V04 – Votar em Branco (extensão de Registrar Voto)

Descrição: O eleitor seleciona a opção “Branco” e o Sistema UE (UEv) registra o voto em branco.

<img width="765" height="257" alt="image" src="https://github.com/user-attachments/assets/4abdbe6a-9fe9-459d-a5a3-dcf97b531350" />


UC-V05 – Votar Nulo (extensão de Registrar Voto)

Descrição: O eleitor digita um número inválido, confirma, e o Sistema UE (UEv) registra o voto nulo.

<img width="783" height="287" alt="image" src="https://github.com/user-attachments/assets/049dcb6b-b2d0-4795-ab1e-0ba891366bba" />

---

## Banco de dados casos:

UC-DB01 - Enviar dados de Eleitores:

Descrição: O Banco de dados envia para o sistema os identificadores e dados de cada eleitor complementado UC-G03.

<img width="907" height="315" alt="image" src="https://github.com/user-attachments/assets/9623a67b-52e6-4daa-a504-fc7adb7be902" />


UC-DB02 - Enviar dados de Candidatos:

Descrição: O Banco de dados envia para o sistema os identificadores e dados de cada candidato complementado UC-G02.

<img width="907" height="315" alt="image" src="https://github.com/user-attachments/assets/6f0e802e-6836-4332-b9f8-55320e95a782" />


UC-DB03 - Recebe dados da Eleição:

Descrição: O Banco de dados recebe os dados da eleição como resultado numero de votos em cada candidato, numero de votos em branco, basicamente os registros gerados em UC-G06

<img width="907" height="315" alt="image" src="https://github.com/user-attachments/assets/3a1d70bc-fcfc-4571-bfb2-491d0a913cb1" />





---

## 5. Arquitetura da Solução Proposta

A arquitetura será baseada em um modelo **Cliente-Servidor Distribuído**.

- **Servidor (UEg):** Atua como o cérebro da operação. É uma aplicação central que gerencia os dados mestres (candidatos, eleitores) e as configurações das urnas. Recebe e consolida os resultados.  
- **Cliente (UEv):** Atua como um terminal de ponta inteligente e autônomo. Recebe sua configuração inicial do servidor, opera de forma offline durante todo o período de votação e, ao final, envia um "boletim de urna" (os resultados totalizados) de volta ao servidor.  

### Fluxo de Interação Principal
1. **Preparação:** O administrador do sistema (via UEg) cadastra candidatos, eleitores e as UEvs.  
2. **Carga e Autenticação:** Antes do dia da eleição, cada UEv é conectada à UEg. A UEg valida a UEv e envia a carga de dados necessária: a lista de eleitores daquela seção e a lista completa de candidatos para todos os cargos.  
3. **Votação (Offline):** Durante a eleição, a UEv funciona de forma desconectada. Ela autentica os eleitores com base na sua lista local e armazena cada voto de forma segura internamente.  
4. **Encerramento e Apuração:** Ao final do período de votação, a UEv encerra o recebimento de votos e realiza a apuração interna.  
5. **Transmissão de Resultados:** A UEv se conecta novamente à UEg para transmitir o seu boletim de resultados.  
6. **Totalização Final:** A UEg recebe os boletins de todas as UEvs, totaliza os votos, contabiliza ausências e gera os relatórios e gráficos finais.  

---

## 6. Fases do Projeto (Plano de Execução)

O projeto será dividido nas seguintes fases, focadas na modelagem:

- **Fase 1: Elicitação e Detalhamento de Requisitos (Duração: 1 semana)**  
  - Atividades: Realizar sessões de brainstorming para expandir os requisitos iniciais. Definir atores do sistema (Eleitor, Administrador/Mesário). Detalhar cada funcionalidade em formato de estórias de usuário ou casos de uso textuais. Validar as regras de negócio (ex: como um voto nulo é registrado?).  
  - Entregável: Documento de Especificação de Requisitos.  

- **Fase 2: Modelagem de Casos de Uso (Duração: 1 semana)**  
  - Atividades: Criar os Diagramas de Casos de Uso (UML) para os módulos UEg e UEv, mostrando as interações dos atores com o sistema.  
  - Entregável: Diagramas de Casos de Uso.  

- **Fase 3: Modelagem Conceitual e Estática (Duração: 2 semanas)**  
  - Atividades: Desenvolver o Diagrama de Classes (UML) do domínio. Detalhar atributos, métodos e os relacionamentos (associação, agregação, herança) entre as classes. Definir a cardinalidade (ex: 1 UEg para N UEv).  
  - Entregável: Diagrama de Classes detalhado.  

- **Fase 4: Modelagem Dinâmica e de Comportamento (Duração: 1 semana)**  
  - Atividades: Escolher os 3 fluxos mais críticos do sistema (ex: "Realizar Votação", "Sincronizar Resultados", "Cadastrar UEv") e modelá-los utilizando Diagramas de Sequência (UML) para mostrar a interação entre os objetos ao longo do tempo.  
  - Entregável: Diagramas de Sequência.  

- **Fase 5: Consolidação e Revisão (Duração: 1 semana)**  
  - Atividades: Revisar todos os artefatos produzidos para garantir consistência e qualidade. Preparar a documentação final do modelo.  
  - Entregável: Documento de Modelagem da Solução consolidado.  

---

## 7. Premissas, Restrições e Recomendações

- **Premissa:** As equipes responsáveis pelos módulos UEg e UEv manterão comunicação constante para garantir que a interface de integração entre os dois seja bem definida e consistente.  
- **Restrição:** O foco exclusivo é na modelagem. Nenhum protótipo funcional será desenvolvido.  
- **Recomendação:** Sugere-se a criação de um ator "Mesário" ou "Administrador da Seção" para a UEv, responsável por iniciar e encerrar a votação no terminal. Este é um exemplo de requisito que deve ser detalhado.  
- **Recomendação:** Para garantir a unicidade do voto, a UEg deve ser a fonte da verdade para a lista de eleitores. Uma vez que um eleitor vota em qualquer UEv e o resultado é sincronizado, a UEg deve ser capaz de invalidar futuras tentativas de voto daquele eleitor em outras urnas (cenário de contingência). A operação offline da UEv torna este um desafio complexo a ser bem modelado.  


---

## 8. Diagrama de Classes:

<img width="1327" height="766" alt="image" src="https://github.com/user-attachments/assets/5127f63d-a2c2-46aa-a50a-9d022ebff7d7" />




---



## 9.Diagrama de Sequência:



## UEg Casos:

UC-G01 – Cadastrar UEv

<img width="554" height="435" alt="image" src="https://github.com/user-attachments/assets/e31bcf3f-c6b2-4403-85ef-26b4df30e4eb" />

UC-G02 – Cadastrar Candidatos

<img width="987" height="475" alt="image" src="https://github.com/user-attachments/assets/6ca338b5-844a-47db-a13d-265a044c652e" />

UC-G03 – Cadastrar Eleitores

<img width="767" height="424" alt="image" src="https://github.com/user-attachments/assets/27f53d05-b854-4f71-bbbe-3079cbd4dbc0" />

UC-G04 – Preparar Eleição

<img width="742" height="493" alt="image" src="https://github.com/user-attachments/assets/9ee3e4ad-5d1e-4433-9c12-217c855c2f4d" />

UC-G05 – Receber Resultados

<img width="656" height="445" alt="image" src="https://github.com/user-attachments/assets/97525cfc-77a9-432c-9210-a0fd05f94cac" />

UC-G06 – Totalizar Votos

<img width="703" height="492" alt="image" src="https://github.com/user-attachments/assets/cf92aa3e-3b54-4ec7-b3a4-af9119eb450d" />

UC-G07 – Encerrar Votação

<img width="645" height="443" alt="image" src="https://github.com/user-attachments/assets/c380d8be-88ff-4310-a559-658e52024893" />



---
## UEv casos:

UC-V01 – Autenticar Eleitor

<img width="524" height="522" alt="image" src="https://github.com/user-attachments/assets/793a6363-08f1-46b7-9391-777bda8ae184" />

UC-V02 – Registrar Voto

<img width="596" height="445" alt="image" src="https://github.com/user-attachments/assets/eeb6590d-ce28-4329-bd11-a91ee18251bb" />

UC-V03 – Corrigir Voto (extensão de Registrar Voto)

<img width="615" height="440" alt="image" src="https://github.com/user-attachments/assets/523c2a68-d3a1-45cc-90fa-c36eca54dd4e" />

UC-V04 – Votar em Branco (extensão de Registrar Voto)

<img width="540" height="332" alt="image" src="https://github.com/user-attachments/assets/376beda7-294d-4228-8a07-26cc2b0e3d89" />

UC-V05 – Votar Nulo (extensão de Registrar Voto)

<img width="562" height="477" alt="image" src="https://github.com/user-attachments/assets/360c2dc0-b009-4577-ad4e-ee255f5b53b7" />



---
## Banco de dados casos:

UC-DB01 - Enviar dados de Eleitores:

<img width="622" height="368" alt="image" src="https://github.com/user-attachments/assets/bf7b40be-fafb-4dee-a76b-deaf842ce061" />

UC-DB02 - Enviar dados de Candidatos:

<img width="703" height="363" alt="image" src="https://github.com/user-attachments/assets/e73ad758-d42e-4153-9cd8-bf969c5b4104" />

UC-DB03 - Recebe dados da Eleição:

<img width="674" height="331" alt="image" src="https://github.com/user-attachments/assets/37744bd5-4b0d-45de-8ba7-a698c5453e87" />

