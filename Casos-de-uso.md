# Casos de uso resumido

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

---

## Criação de Projeto - CDU010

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

---

## Solicitação de Participação em Projeto - CDU012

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

---

## Avaliação de Profissional - CDU014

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


