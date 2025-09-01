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

## 4. Casos de Uso


Atores:

<img width="865" height="271" alt="image" src="https://github.com/user-attachments/assets/f0cd6b88-46a0-4370-a709-ecd7a9974a3a" />


UC-G01 – Cadastrar UEv

Descrição: O administrador cadastra uma nova urna de votação (UEv) no sistema. O UEg valida e armazena o registro, atribuindo um identificador único.

<img width="1200" height="275" alt="image" src="https://github.com/user-attachments/assets/ae09d533-af2e-49e3-aaaa-dc115ae0432c" />


UC-G02 – Cadastrar Candidatos

Descrição: O administrador informa dados do candidato (cargo, nome, apelido, número, fotografia). O UEg valida e salva o registro, preparando a lista para envio às UEv.

<img width="782" height="245" alt="image" src="https://github.com/user-attachments/assets/bfa592e6-c0cd-411d-bc24-29309c483f0d" />


UC-G03 – Cadastrar Eleitores

Descrição: O administrador importa/verifica a lista de eleitores a partir do banco de dados corporativo existente. O UEg valida os documentos e vincula os eleitores à eleição.

<img width="1288" height="349" alt="image" src="https://github.com/user-attachments/assets/3ede86f7-a07e-4930-bd4d-05a6634a2839" />

UC-G04 – Preparar Eleição

Descrição: O administrador reúne listas de candidatos e eleitores, gera pacotes assinados e envia para as UEv. Cada UEv é marcada como validada e pronta para operar.

<img width="1286" height="309" alt="image" src="https://github.com/user-attachments/assets/08399ddc-a771-4212-8081-7be08061dbf6" />

UC-G05 – Receber Resultados

Descrição: Após o encerramento da votação, a UEv transmite o boletim de resultados. O UEg recebe, valida a assinatura e integra os dados.

<img width="749" height="248" alt="image" src="https://github.com/user-attachments/assets/d654fcd4-d12f-4395-9069-3433a9c8cef7" />

UC-G06 – Totalizar Votos

Descrição: O administrador solicita a totalização. O UEg soma os boletins de todas as UEv, contabiliza votos válidos, brancos, nulos e ausentes, e gera relatórios consolidados.

<img width="1452" height="400" alt="image" src="https://github.com/user-attachments/assets/c9feab8e-beda-475d-a3a4-0c4d4f00575a" />

UC-V01 – Autenticar Eleitor

Descrição: O eleitor informa seu número de inscrição e realiza validação biométrica. Se os dados forem válidos, a UEv habilita o eleitor para votar.

<img width="1342" height="321" alt="image" src="https://github.com/user-attachments/assets/cb51fe56-ec07-4c7a-afbe-3f84a3bf33bc" />

UC-V02 – Votar em Candidato

Descrição: O eleitor digita o número do candidato, confirma sua escolha e o sistema registra o voto.

<img width="580" height="185" alt="image" src="https://github.com/user-attachments/assets/964115e7-ae64-48fc-afde-7a10389ce361" />

UC-V03 – Corrigir Voto

Descrição: Antes de confirmar, o eleitor pode corrigir sua escolha. A UEv apaga o voto anterior e permite uma nova seleção.

<img width="554" height="186" alt="image" src="https://github.com/user-attachments/assets/91315ee8-001f-40e6-82b8-efe3250d63b7" />

UC-V04 – Votar em Branco

Descrição: O eleitor escolhe a opção “Branco” e a UEv registra o voto em branco.

<img width="538" height="192" alt="image" src="https://github.com/user-attachments/assets/ec5e4975-59f5-4e89-a52d-042fd81cfcf7" />

UC-V05 – Votar Nulo

Descrição: O eleitor digita um número inválido, confirma, e a UEv registra o voto nulo.

<img width="535" height="187" alt="image" src="https://github.com/user-attachments/assets/1b28ed44-5c4c-4e7c-aa2f-780a3b9697cd" />

UC-V06 – Encerrar Votação

Descrição: Ao final do período de votação, a UEv encerra a coleta de votos, apura internamente e gera o boletim que será enviado ao UEg.

<img width="572" height="179" alt="image" src="https://github.com/user-attachments/assets/2285318b-e111-44b2-88c6-66afcdfaedf6" />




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
