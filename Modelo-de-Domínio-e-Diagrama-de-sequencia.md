**Representação textual da estrutura essencial do sistema**

### Categorias

1. **Usuários:**
   - Contratantes
   - Programadores

2. **Projetos:**
   - Descrição
   - Requisitos
   - Prazo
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
   - Atributos: ID, Nome, Email, Senha, Tipo (Contratante, Programador)

2. **Projeto:**
   - Atributos: ID, Descrição, Requisitos, Prazo, Estado, Contratante (referência para Usuário), Programador (referência para Usuário, opcional)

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

---

## Diagrama de sequencia

### Diagrama cadastro_profissional_cdu001

![cd 001](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/131823993/49068d93-61ca-41d9-91f5-b2181a1163ba)

### Diagrama criacao_de_projeto_cdu002

![cd 002](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/131823993/2378d9f2-43fb-480e-9c80-48ad43824dae)

### Diagrama solicitacao_de_participacao_de_projeto_cdu003

![CD 003](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/131823993/1811a818-f30a-4a73-b3e7-9f4bd6ab619b)


### Diagrama avaliacao_de_profissional_cdu004

![CDU 004](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/131823993/df1867fd-726e-47e6-aeb6-197703293651)







