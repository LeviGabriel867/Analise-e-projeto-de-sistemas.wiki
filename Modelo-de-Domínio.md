# Projeto: Plataforma de Interação para Programadores Iniciantes

## Visão Geral

Esta plataforma tem como objetivo conectar contratantes do ramo de TI a programadores em início de carreira, proporcionando oportunidades de contribuição voluntária em projetos reais. Ao participar e contribuir, os programadores têm a chance de expandir seus portfólios e, potencialmente, serem notados por empresas de tecnologia.

## Modelo de Domínio

### Categorias

1. **Usuários:**
   - Contratantes
   - Programadores
   - Administradores

2. **Projetos:**
   - Descrição
   - Requisitos
   - Prazo
   - Orçamento
   - Estado (Em andamento, Concluído, Pendente)

3. **Perfil do Programador:**
   - Habilidades técnicas
   - Experiência
   - Projetos anteriores
   - Certificações

4. **Perfil do Contratante:**
   - Descrição da empresa
   - Projetos anteriores
   - Avaliações de programadores contratados

5. **Interações:**
   - Propostas
   - Mensagens
   - Avaliações

### Classes de Domínio Candidatas

1. **Usuário:**
   - Atributos: ID, Nome, Email, Senha, Tipo (Contratante, Programador, Administrador)

2. **Projeto:**
   - Atributos: ID, Descrição, Requisitos, Prazo, Orçamento, Estado, Contratante (referência para Usuário), Programador (referência para Usuário, opcional)

3. **Perfil do Programador:**
   - Atributos: ID, Habilidades técnicas, Experiência, Projetos anteriores, Certificações, Usuário (referência para Usuário)

4. **Perfil do Contratante:**
   - Atributos: ID, Descrição da empresa, Projetos anteriores, Avaliações de programadores contratados, Usuário (referência para Usuário)

5. **Interações:**
   - Atributos: ID, Mensagem, Data, Remetente (referência para Usuário), Destinatário (referência para Usuário), Proposta (referência para Projeto, opcional), Avaliação (referência para Projeto, opcional)

### Relacionamentos

1. Um Projeto é criado por um Contratante.
2. Um Projeto pode ser atribuído a um Programador.
3. Um Usuário pode ter um Perfil de Programador ou Contratante (ou ambos).
4. Uma Proposta é enviada por um Programador para um Projeto.
5. Uma Mensagem pode ser enviada entre Usuários.
6. Uma Avaliação é feita por um Usuário para um Projeto.

### Multiplicidade

- Um Contratante pode criar vários Projetos.
- Um Projeto pertence a um único Contratante.
- Um Projeto pode ser atribuído a um único Programador (ou nenhum, se estiver pendente).
- Um Programador pode ter vários Perfis de Projeto.
- Uma Mensagem é enviada por um Remetente e é destinada a um Destinatário.
- Uma Avaliação é feita por um Usuário para cada Projeto.

## Contribuindo

Sinta-se à vontade para contribuir para o desenvolvimento deste projeto. Seja através de sugestões, correções de bugs ou novas funcionalidades, sua ajuda é valiosa.

Para começar, siga os passos abaixo:

1. Faça um fork deste repositório.
2. Clone o fork para sua máquina local.
3. Crie uma branch para suas alterações.
4. Faça suas modificações e commit.
5. Envie um pull request.

Vamos construir juntos uma comunidade que impulsiona o crescimento profissional de programadores iniciantes!

