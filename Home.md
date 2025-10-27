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



---

## UEg Casos

<img width="482" height="521" alt="image" src="https://github.com/user-attachments/assets/2ae0dc6a-5eba-4f27-986a-7f32d9e4617a" />

**UC-G01 – Cadastrar UEv**  
Descrição: O administrador cadastra uma nova urna de votação. O Sistema UE (UEg) valida e armazena o registro, atribuindo um identificador único.

**UC-G02 – Cadastrar Candidatos**  
Descrição: O Administrador cadastra os candidatos da eleição consultando o banco de dados da empresa, que contém as informações oficiais dos funcionários que podem concorrer (cargo, nome, apelido, número, fotografia). O Sistema UE (UEg) recebe esses dados fornecidos pelo Administrador, valida as informações do candidato e registra o candidato como apto a participar da eleição. Ao final, o Sistema UE prepara a lista consolidada de candidatos para envio às urnas de votação (UEv).

**UC-G03 – Cadastrar Eleitores**  
Descrição: O Administrador cadastra os eleitores autorizados a votar importando e verificando a lista de funcionários a partir do banco de dados da empresa. O Sistema UE (UEg) valida os documentos e dados de identificação recebidos, confirma quais funcionários estão habilitados a votar e vincula cada eleitor ao pleito e à urna correspondente. Esse vínculo impede que um mesmo funcionário vote mais de uma vez.

**UC-G04 – Preparar Eleição**  
Descrição: O administrador reúne listas de candidatos e eleitores, gera pacotes assinados e envia para as urnas de votação. Cada UEv é marcada como pronta para operar.

**UC-G05 – Receber Resultados**  
Descrição: Após o encerramento da votação, cada UEv transmite o boletim de resultados. O Sistema UE (UEg) recebe, valida as assinaturas e integra os dados.

**UC-G06 – Totalizar Votos**  
Descrição: O Administrador solicita a totalização dos resultados da eleição. O Sistema UE (UEg) soma os boletins recebidos de todas as urnas de votação (UEv), contabiliza votos válidos, votos em branco, votos nulos e ausentes, e gera um relatório consolidado com o resultado final da eleição. Esse resultado consolidado é então enviado de volta para o banco de dados da empresa, para registro institucional do processo, sem expor a relação entre cada eleitor individual e seu voto.

**UC-G07 – Encerrar Votação**  
Descrição: Ao final do período de votação, o administrador comanda o encerramento. O Sistema UE (UEg) bloqueia novas autenticações, solicita os boletins de cada UEv e consolida os resultados para envio e auditoria.


---

## UEv Casos

<img width="1126" height="492" alt="image" src="https://github.com/user-attachments/assets/321fdc30-a2ec-4800-9d40-79807e15125d" />

**UC-V01 – Autenticar Eleitor**  
Descrição: O eleitor informa seu número de inscrição e realiza validação biométrica. Se os dados forem válidos, o Sistema UE (UEv) habilita o eleitor para votar.

**UC-V02 – Registrar Voto**  
Descrição: O eleitor digita o número do candidato, confirma sua escolha e o Sistema UE (UEv) registra o voto.

**UC-V03 – Corrigir Voto (extensão de Registrar Voto)**  
Descrição: Antes de confirmar, o eleitor pode corrigir sua escolha. O Sistema UE (UEv) apaga a seleção anterior e permite uma nova entrada.

**UC-V04 – Votar em Branco (extensão de Registrar Voto)**  
Descrição: O eleitor seleciona a opção “Branco” e o Sistema UE (UEv) registra o voto em branco.

**UC-V05 – Votar Nulo (extensão de Registrar Voto)**  
Descrição: O eleitor digita um número inválido, confirma, e o Sistema UE (UEv) registra o voto nulo.


**UC-V06 – Enviar votos para UEg**  
Descrição: A UEv ao receber a confirmação de eleição finalizada deve enviar os votos a UEg.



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

<img width="654" height="2410" alt="image" src="https://github.com/user-attachments/assets/2589868c-fe00-4601-b52c-4b358ad994a5" />

---



## 9.Diagrama de Sequência:



## UEg Casos:

UC-G01 – Cadastrar UEv

<img width="489" height="532" alt="image" src="https://github.com/user-attachments/assets/213e9e4e-1e4a-48c0-822c-410de6d6dd88" />

UC-G02 – Cadastrar Candidatos

<img width="980" height="487" alt="image" src="https://github.com/user-attachments/assets/55ca7e7e-f5ae-4e15-9901-72ae69321658" />

UC-G03 – Cadastrar Eleitores

<img width="795" height="416" alt="image" src="https://github.com/user-attachments/assets/454271e9-e3f7-4e9e-9bdf-967cd3c85a2a" />

UC-G04 – Preparar Eleição

<img width="740" height="458" alt="image" src="https://github.com/user-attachments/assets/83388d9a-7fd3-4b24-860c-2867e432dfa2" />

UC-G05 – Receber Resultados

<img width="721" height="445" alt="image" src="https://github.com/user-attachments/assets/c28eab17-ce09-4f2b-a73c-0f8b9cf4dea7" />

UC-G06 – Totalizar Votos

<img width="752" height="458" alt="image" src="https://github.com/user-attachments/assets/d4be1745-f586-496a-a6f0-e56155ac2084" />

UC-G07 – Encerrar Votação

<img width="651" height="416" alt="image" src="https://github.com/user-attachments/assets/7ebda57a-3ad0-421c-884b-78d57ed48b43" />



---

## 10. UEv casos:

UC-V01 – Autenticar Eleitor

<img width="516" height="533" alt="image" src="https://github.com/user-attachments/assets/6bfa220a-559b-4f91-88d9-d9ecb441804d" />

UC-V02 – Registrar Voto

<img width="597" height="445" alt="image" src="https://github.com/user-attachments/assets/9ba474ef-2fb6-4fa4-9151-1e6049292169" />

UC-V03 – Corrigir Voto (extensão de Registrar Voto)

<img width="597" height="445" alt="image" src="https://github.com/user-attachments/assets/26bfc602-2782-4283-a964-0a8609510639" />

UC-V04 – Votar em Branco (extensão de Registrar Voto)

<img width="552" height="316" alt="image" src="https://github.com/user-attachments/assets/2545ee8c-7d8f-4a34-90ee-f0bbc8e4e796" />

UC-V05 – Votar Nulo (extensão de Registrar Voto)

<img width="601" height="462" alt="image" src="https://github.com/user-attachments/assets/ed6d24f3-d9ec-40dd-9aa6-f34748d7d449" />

UC-V06 – Enviar resultado para UEg

<img width="538" height="331" alt="image" src="https://github.com/user-attachments/assets/bc5bb03b-a304-4a64-81ad-c9918e038abb" />



---
## 11. Banco de dados casos:

UC-DB01 - Enviar dados de Eleitores:

<img width="622" height="368" alt="image" src="https://github.com/user-attachments/assets/bf7b40be-fafb-4dee-a76b-deaf842ce061" />

UC-DB02 - Enviar dados de Candidatos:

<img width="703" height="363" alt="image" src="https://github.com/user-attachments/assets/e73ad758-d42e-4153-9cd8-bf969c5b4104" />

UC-DB03 - Recebe dados da Eleição:

<img width="674" height="331" alt="image" src="https://github.com/user-attachments/assets/37744bd5-4b0d-45de-8ba7-a698c5453e87" />

---

## 12. Diagrama de Estados

### UEg Ciclo de vida da eleição (POV UEg)

<img width="630" height="1148" alt="image" src="https://github.com/user-attachments/assets/c81fefb6-71be-40c7-bf36-d13d93f58b26" />

### UEv Seção de votação do eleitor (POV UEv)

<img width="663" height="1161" alt="image" src="https://github.com/user-attachments/assets/b3d42940-dd4f-499a-9ca9-6b2b42a4e207" />


---

## 13. Diagrama de Atividades:

### Diagrama de Atividades – Fluxo de Votação (UEv)
Mostra a interação entre Eleitor e Sistema UEv durante o processo de votação, cobrindo UC-V01 a UC-V05.

<img width="1211" height="1867" alt="image" src="https://github.com/user-attachments/assets/82a39e6e-8c2b-4496-95c6-d208109389a6" />


### Diagrama de Atividades – Encerramento e Apuração (UEg)
Mostra a interação entre Administrador, Sistema UEg, Sistema UEv e banco de dados institucional no fechamento da eleição, cobrindo UC-G07, UC-V06, UC-G05 e UC-G06.

<img width="551" height="1150" alt="image" src="https://github.com/user-attachments/assets/75dea017-dc49-4133-8f61-cca609b9c76b" />



## 14. Diagrama de Componentes – Sistema de Urna Eletrônica

<img width="1300" height="679" alt="image" src="https://github.com/user-attachments/assets/9e727de4-6fae-40dd-a27a-321984d407fc" />

