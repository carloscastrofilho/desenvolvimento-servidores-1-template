|--
| ![w:100](./img/cursos-h/si-c-v.png) | |![w:100](./img/fatec-tq.svg)


# desenvolvimento-servidores-1-template

Repositorio criado para servir como template aos alunos da Disciplina Desenvolvimento de Servidores I, da Fatec Taquaritinga, no 1º Semestre de 2026.


** estrutura do projeto
``` Plaintext
/projeto
├── .github/
│   └── ISSUE_TEMPLATE/        # Onde ficam os modelos de tarefas
├── src/
│   ├── config/                # Configurações (DB, Variáveis de ambiente)
│   ├── controllers/           # Lógica das rotas (HTTP)
│   ├── models/                # Classes e Entidades (POO)
│   ├── routes/                # Definição dos endpoints
│   ├── services/              # Regras de negócio
│   └── app.js                 # Ponto de entrada do servidor
├── tests/                     # Testes de endpoints (como você faz)
├── .env.example               # Exemplo de variáveis de ambiente
├── .gitignore                 # node_modules, .env, etc.
├── docker-compose.yml         # Configuração do DB para os alunos
├── package.json
└── README.md                  # Documentação do projeto (aquele que fizemos)
```
