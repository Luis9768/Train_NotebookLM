# 🛡️ Miniguia de Estudos: Cibersegurança e Proteção de APIs com NotebookLM

## 🎯 Contexto e Objetivos
Como desenvolvedor focado na construção de sistemas backend, garantir a proteção dos dados e a integridade da aplicação é tão importante quanto a própria regra de negócio. O objetivo deste caderno temático é consolidar os fundamentos de segurança cibernética e a proteção de APIs REST. Este material serve como um guia prático de consulta rápida, apoiando a rotina de desenvolvimento seguro e complementando o aprendizado intensivo em bootcamps da área.

## 🗂️ Curadoria de Fontes
Para treinar a inteligência artificial do NotebookLM e garantir respostas precisas e técnicas, foram inseridos os seguintes documentos de referência:
1. **[OWASP Top 10](https://owasp.org/www-project-top-ten/)**: Documentação padrão global sobre as 10 vulnerabilidades mais críticas em aplicações web.
2. **[OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/)**: Guia específico sobre as brechas mais comuns no desenvolvimento de APIs.
3. **[Cartilha de Segurança para Internet (CERT.br)](https://cartilha.cert.br/)**: Base conceitual sólida sobre ameaças, malwares e proteção de dados.
4. **[OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)**: Guia rápido e tático de defesa para arquiteturas REST.

## 🛠️ Engenharia de Prompts e "Cicatrizes"

**Teste 1: A Abordagem Genérica (A Cicatriz)**
*   **Prompt utilizado:** "O que é segurança de API e quais os problemas mais comuns?"
*   **Resultado:** A IA gerou um texto muito superficial, focando apenas em conceitos de dicionário, sem utilidade prática para a aplicação no código. Faltou contexto arquitetural.

**Teste 2: A Abordagem Especialista (O Refinamento)**
*   **Prompt utilizado:** "Atuando como um Engenheiro de AppSec (Application Security), analise os documentos fornecidos e liste as 3 vulnerabilidades mais críticas para APIs REST. Para cada uma, explique brevemente o risco e cite uma estratégia prática de mitigação recomendada pela OWASP."
*   **Resultado:** Excelente! A IA cruzou os dados do OWASP API Top 10 com o Cheat Sheet de REST, entregando uma resposta técnica, focada em problemas reais (como BOLA e Injections) e com soluções diretas.

## 📖 Miniguia de Estudo (Consolidado)

### 📝 Resumo Estruturado: O Básico da Defesa de APIs
Com base na curadoria feita no NotebookLM, a segurança de uma API moderna repousa sobre três pilares principais:
*   **Autenticação e Gerenciamento de Sessão:** Nunca confie cegamente nos dados do cliente. É essencial validar a identidade de quem faz a requisição em todos os endpoints, utilizando padrões robustos.
*   **Controle de Acesso em Nível de Objeto (BOLA):** Uma das falhas mais exploradas. Ocorre quando a API não verifica se o usuário autenticado tem, de fato, permissão para acessar ou modificar o ID daquele recurso específico no banco de dados.
*   **Validação de Entrada:** Todo dado externo (payloads, headers, parâmetros de URL) deve ser tratado como ameaça em potencial. A falta de validação é a porta de entrada principal para ataques de Injeção (SQL, NoSQL, Command).

### 📚 Glossário
*   **BOLA (Broken Object Level Authorization):** Vulnerabilidade onde um invasor manipula o ID de um objeto na requisição para acessar dados de outros usuários.
*   **Endpoint:** O ponto de contato (URL) específico onde uma API pode ser acessada por um cliente.
*   **Injection:** Categoria de ataque onde códigos maliciosos são inseridos em campos de entrada para manipular o banco de dados ou o sistema operacional.
*   **AppSec (Application Security):** Processo de desenvolver, adicionar e testar recursos de segurança dentro das próprias aplicações.
*   **Mitigação:** Estratégias e técnicas aplicadas para reduzir a gravidade, impacto ou probabilidade de uma vulnerabilidade ser explorada.

### 🤖 Prompts de Revisão
Para futuras consultas no NotebookLM sobre este caderno, utilize os seguintes prompts:
1. *"Com base na OWASP, quais são os checklists essenciais de segurança antes de subir uma API REST para produção?"*
2. *"Explique o conceito de [INSERIR TERMO DO GLOSSÁRIO] de forma simples e dê um exemplo prático de como evitar isso no código."*
3. *"Quais as diferenças abordadas nas fontes entre proteger uma aplicação web tradicional e uma API?"*
