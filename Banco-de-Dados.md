# Banco de Dados

## Introdução

No projeto **FeedBadger**, utilizamos um banco de dados **relacional**, especificamente o **PostgreSQL**, para armazenar e gerenciar os dados do sistema de feedback. A escolha por um banco relacional nos permitiu garantir integridade, consistência e estrutura clara para as informações do projeto.

---

## Banco Relacional — PostgreSQL

### Por que usamos PostgreSQL?

O PostgreSQL é um banco de dados relacional poderoso e robusto que oferece:

- Estrutura organizada em tabelas com relacionamentos claros.
- Suporte a integridade referencial e transações ACID.
- Linguagem SQL avançada para consultas complexas.
- Escalabilidade e suporte a extensões, como JSONB.

### Como usamos no FeedBadger?

No FeedBadger, o PostgreSQL é responsável por armazenar dados estruturados como:

- Usuários e seus perfis.
- Feedbacks positivos ou negativos.
- Registros de sessões e autenticação.
- Relações entre usuários (quem avaliou quem).

### Aprendizado prático

Durante o desenvolvimento, consolidamos conceitos de:

- Modelagem relacional e normalização de dados.
- Criação de tabelas, chaves primárias e estrangeiras.
- Consultas SQL para leitura, inserção e atualização de dados.
- Mecanismos de segurança e controle de acesso.

---

## Conclusão

O uso do banco de dados relacional PostgreSQL no FeedBadger foi fundamental para garantir a organização, integridade e eficiência no armazenamento das informações, proporcionando uma base sólida para o sistema de feedback.

