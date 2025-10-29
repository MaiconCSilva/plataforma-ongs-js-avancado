# Plataforma de ONGs (JS Avançado)

*Aluno*: Maicon Cavalcante  
*Entrega*: 3 — JavaScript Avançado (SPA, Templates, Validação, localStorage)  
*Tecnologias*: HTML, CSS puro, JavaScript (ES Modules)

## Estrutura
- index.html — ponto de entrada
- css/style.css — estilos
- js/ — arquivos JavaScript modulares:
  - app.js — inicialização
  - router.js — roteamento (hash)
  - templates.js — templates HTML em funções
  - formValidation.js — validação de formulário e feedback
  - storage.js — abstração de localStorage
- img/ — imagens (opcional)

## Como usar / Instalar
> Recomenda-se servir o projeto com um servidor local (os módulos ES não funcionam em alguns navegadores via file://).

Opções rápidas:

*Python 3*:
```bash
# no diretório do projeto
python -m http.server 5500
# abrir http://localhost:5500
