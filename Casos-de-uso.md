# Casos de uso resumidos
## Cadastro de Profissional - CDU001

**Pré-requisito:** Ter uma conta no sistema

**Ator principal:** Profissional de TI

**Interessados:**
- Profissional de TI deseja se cadastrar no sistema

**Garantia de sucesso:** Profissional de TI cria uma conta no sistema

**Fluxo Principal:**
1. Profissional de TI acessa a funcionalidade de Cadastro
2. Profissional de TI preenche seus dados, incluindo nome, e-mail e senha
3. Sistema verifica a validade dos dados informados
4. Sistema cria a conta para o Profissional de TI

**Fluxo Alternativo:**
- Dados informados são inválidos
  - Sistema exibe uma mensagem de erro e pede que o Profissional de TI corrija os campos inválidos



## Criação de Projeto - CDU002

**Pré-requisito:** Estar logado no sistema

**Ator principal:** Contratante

**Interessados:**
- Contratante deseja criar um novo projeto

**Garantia de sucesso:** Contratante cria um novo projeto no sistema

**Fluxo Principal:**
1. Contratante acessa a funcionalidade de Criação de Projeto
2. Contratante preenche os detalhes do projeto, incluindo título, descrição, requisitos e prazo
3. Sistema verifica a validade dos dados informados
4. Sistema cria o projeto no sistema

**Fluxo Alternativo:**
- Dados informados são inválidos
  - Sistema exibe uma mensagem de erro e pede que o Contratante corrija os campos inválidos



## Solicitação de Participação em Projeto - CDU003

**Pré-requisito:** Estar logado no sistema

**Ator principal:** Profissional de TI

**Interessados:**
- Profissional de TI deseja se candidatar a um projeto existente

**Garantia de sucesso:** Profissional de TI envia uma solicitação de participação em um projeto

**Fluxo Principal:**
1. Profissional de TI navega pela lista de projetos disponíveis
2. Profissional de TI seleciona um projeto de interesse
3. Profissional de TI envia uma solicitação de participação no projeto
4. Contratante recebe a solicitação e pode aceitá-la ou recusá-la

**Fluxo Alternativo:**
- Contratante recusa a solicitação
  - O sistema notifica o Profissional de TI sobre a recusa



## Avaliação de Profissional - CDU004

**Pré-requisito:** Estar logado no sistema

**Ator principal:** Contratante

**Interessados:**
- Contratante deseja avaliar um profissional que participou de seu projeto

**Garantia de sucesso:** Contratante avalia o profissional

**Fluxo Principal:**
1. Contratante acessa a funcionalidade de Avaliação de Profissional
2. Contratante seleciona o projeto no qual o profissional participou
3. Contratante fornece uma avaliação e feedback sobre o profissional
4. Sistema registra a avaliação

**Fluxo Alternativo:**
- Contratante não fornece avaliação ou feedback
  - O sistema permite que a avaliação seja opcional


---

# Casos de uso informal
## Caso de Uso Informal 1: Cadastro de Profissional

**Objetivo:** Permitir que profissionais de TI se cadastrem na plataforma.

**Ator Principal:** Profissional de TI.

**Descrição:**
- O profissional de TI acessa a função de cadastro.
- Ele preenche seus dados, incluindo nome, e-mail e senha.
- O sistema verifica a validade dos dados informados.
- O sistema cria a conta para o profissional de TI.




### Caso de Uso Informal 2: Criação de Projeto

**Objetivo:** Permitir que contratantes criem projetos na plataforma.

**Ator Principal:** Contratante.

**Descrição:**
- O contratante acessa a função de criação de projeto.
- Ele preenche os detalhes do projeto, incluindo título, descrição, requisitos e prazo.
- O sistema verifica a validade dos dados informados.
- O sistema cria o projeto na plataforma.




### Caso de Uso Informal 3: Solicitação de Participação em Projeto

**Objetivo:** Permitir que profissionais de TI solicitem participação em projetos existentes.

**Ator Principal:** Profissional de TI.

**Descrição:**
- O profissional de TI navega pela lista de projetos disponíveis.
- Ele seleciona um projeto de seu interesse.
- Ele envia uma solicitação de participação no projeto.
- O contratante recebe a solicitação e pode aceitá-la ou recusá-la.


### Caso de Uso Informal 4: Avaliação de Profissional

**Objetivo:** Permitir que contratantes avaliem profissionais que participaram de seus projetos.

**Ator Principal:** Contratante.

**Descrição:**
- O contratante acessa a função de avaliação de profissionais.
- Ele seleciona o projeto no qual o profissional participou.
- Ele fornece uma avaliação e feedback sobre o profissional.
- O sistema registra a avaliação.


---

# Casos de uso completo

## Caso de Uso Completo 1: Cadastro de Profissional - CDU008

**Pré-requisito:** Ter uma conta no sistema

**Ator Principal:** Profissional de TI

**Interessados:**
- Profissional de TI deseja se cadastrar no sistema

**Garantia de sucesso:** Profissional de TI cria uma conta no sistema

**Fluxo Principal:**
1. Profissional de TI acessa a funcionalidade de Cadastro.
2. Profissional de TI preenche seus dados, incluindo nome, e-mail e senha.
3. Sistema verifica a validade dos dados informados.
4. Sistema cria a conta para o Profissional de TI.

**Fluxo Alternativo:**
- Dados informados são inválidos
  - Sistema exibe uma mensagem de erro e pede que o Profissional de TI corrija os campos inválidos.

---

### Caso de Uso Completo 2: Criação de Projeto - CDU010

**Pré-requisito:** Estar logado no sistema

**Ator Principal:** Contratante

**Interessados:**
- Contratante deseja criar um novo projeto

**Garantia de sucesso:** Contratante cria um novo projeto no sistema

**Fluxo Principal:**
1. Contratante acessa a funcionalidade de Criação de Projeto.
2. Contratante preenche os detalhes do projeto, incluindo título, descrição, requisitos e prazo.
3. Sistema verifica a validade dos dados informados.
4. Sistema cria o projeto no sistema.

**Fluxo Alternativo:**
- Dados informados são inválidos
  - Sistema exibe uma mensagem de erro e pede que o Contratante corrija os campos inválidos.

---

### Caso de Uso Completo 3: Solicitação de Participação em Projeto - CDU012

**Pré-requisito:** Estar logado no sistema

**Ator Principal:** Profissional de TI

**Interessados:**
- Profissional de TI deseja se candidatar a um projeto existente

**Garantia de sucesso:** Profissional de TI envia uma solicitação de participação em um projeto

**Fluxo Principal:**
1. Profissional de TI navega pela lista de projetos disponíveis.
2. Profissional de TI seleciona um projeto de interesse.
3. Profissional de TI envia uma solicitação de participação no projeto.
4. Contratante recebe a solicitação e pode aceitá-la ou recusá-la.

**Fluxo Alternativo:**
- Contratante recusa a solicitação
  - O sistema notifica o Profissional de TI sobre a recusa.

---

### Caso de Uso Completo 4: Avaliação de Profissional - CDU014

**Pré-requisito:** Estar logado no sistema

**Ator Principal:** Contratante

**Interessados:**
- Contratante deseja avaliar um profissional que participou de seu projeto

**Garantia de sucesso:** Contratante avalia o profissional

**Fluxo Principal:**
1. Contratante acessa a funcionalidade de Avaliação de Profissional.
2. Contratante seleciona o projeto no qual o profissional participou.
3. Contratante fornece uma avaliação e feedback sobre o profissional.
4. Sistema registra a avaliação.

**Fluxo Alternativo:**
- Contratante não fornece avaliação ou feedback
  - O sistema permite que a avaliação seja opcional.




