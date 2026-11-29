# Academia DEVFullStack

Portal para quem estuda programação da interface ao banco de dados, do iniciante ao avançado.

🌐 **Site:** [https://academiadevfullstack.vercel.app/](https://academiadevfullstack.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/AcademiaDevFullStack](https://github.com/JorgeRamalho/AcademiaDevFullStack)

## Sobre

A Academia DEVFullStack é um portal para quem quer aprender a ligar a tela, a API e o banco de dados. O aluno escolhe um pilar — MERN, MEAN, LAMP ou .NET — e segue aulas do iniciante ao avançado, com exercícios corrigidos na hora. O diferencial é que o próprio portal serve de exemplo: a interface em React conversa com uma API em Node.js, e o SQLite guarda cadastro, tentativas e sessões de estudo.

## Funcionalidades

- Trilhas MERN, MEAN, LAMP e .NET, com módulos e aulas do iniciante ao avançado
- Exercícios ilustrados de escolha, preenchimento e ordenação, corrigidos pela API
- Cadastro e entrada do aluno, com senha protegida por scrypt e progresso salvo no banco
- Sala de foco com ciclo de 25 minutos, plano de estudo e registro das sessões
- Mapa das ferramentas por camada: interface, lógica, dados e infraestrutura
- Consulta do modelo relacional em SQLite e documentação do portal

## Tecnologias

- HTML, CSS e JavaScript
- React, TypeScript e React Router
- Vite
- Node.js e Express
- SQLite
- Playwright, nos testes de ponta a ponta

## Como executar

É necessário o Node.js 22 ou mais recente.

```bash
git clone https://github.com/JorgeRamalho/AcademiaDevFullStack.git
cd AcademiaDevFullStack
npm install
npm run dev
```

O comando `npm run dev` sobe a interface e a API juntas. A interface abre em `http://127.0.0.1:5173` e a API em `http://127.0.0.1:4000`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `client/` | Interface em React e TypeScript |
| `server/` | API em Express e banco SQLite |
| `e2e/` | Testes de ponta a ponta |
| `docs/` | Documentação da organização do repositório |

A organização das pastas está em [docs/ORGANIZACAO.md](docs/ORGANIZACAO.md).

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
