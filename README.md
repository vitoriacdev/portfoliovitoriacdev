# Vitória Cavallaro | Portfólio

[Português](README.md) | [English](README.en.md)

Portfólio pessoal de uma estudante de Engenharia de Software com foco em desenvolvimento front-end. É um site de página única com interface bilíngue (português e inglês), temas claro e escuro, galeria de projetos e formulário de contato funcional.

**Site no ar:** (https://vitoriacdev.github.io/portfoliovitoriacdev/)

## Funcionalidades

- **Bilíngue:** alterne entre português (PT) e inglês (EN) sem recarregar a página
- **Temas claro e escuro:** alternados pelo botão `<>` no cabeçalho
- **Responsivo:** funciona em computadores, tablets e celulares
- **Galeria de projetos:** projetos em destaque na página inicial, uma página com todos os projetos e uma página de detalhes para cada projeto (título, descrição, links, desafios e decisões técnicas)
- **Efeitos ao passar o cursor:** os cartões de projeto se expandem ao passar o cursor para revelar ações rápidas
- **Faixa de tecnologias:** faixa infinita com rolagem automática das ferramentas que uso
- **Formulário de contato:** as mensagens são enviadas para meu e-mail pelo [Formspree](https://formspree.io)
- **Página de política de privacidade**
- **Noções básicas de acessibilidade:** HTML semântico, estilos de foco para teclado e suporte à preferência por movimento reduzido

## Desenvolvido com

| Tecnologia | Uso |
| --- | --- |
| HTML5 | Estrutura e conteúdo |
| CSS3 | Layout, temas (variáveis CSS), animações e responsividade |
| JavaScript (puro) | Traduções, renderização de projetos, navegação entre páginas, alternância de tema e envio do formulário |
| Formspree | Backend do formulário de contato |
| GitHub Pages | Hospedagem |

Sem frameworks ou ferramentas de build: apenas HTML, CSS e JavaScript puros.

## Estrutura do projeto

```
.
├── index.html        # Estrutura da página
├── style.css         # Estilos, temas e regras responsivas
├── script.js         # Textos (PT/EN), lista de projetos e lógica do site
├── README.md
├── README.en.md
└── assets/
    └── images/       # Foto de perfil e capturas de tela dos projetos
```

## Executar localmente

1. Clone o repositório:

   ```bash
   git clone https://github.com/vitoriacdev/portfoliovitoriacdev.git
   ```

2. Abra a pasta e clique duas vezes em `index.html`, ou use a extensão **Live Server** do VS Code ("Go Live").

Não é necessário instalar nada.

## Personalização

- **Textos (PT/EN):** edite o objeto `T` no início de `script.js`
- **Projetos:** edite a lista `PR` em `script.js`. Cada projeto aceita nome, ano, tipo, descrição, tecnologias, foto, link do GitHub, link do site, desafios e decisões técnicas
- **Cores:** altere as variáveis CSS nos blocos `:root` no início de `style.css`
- **Formulário de contato:** substitua a URL do Formspree na seção do formulário em `script.js` pelo seu próprio endpoint

## Contato

- **E-mail:** contatovitoriacavallro@gmail.com
- **LinkedIn:** [linkedin.com/in/thamillycavallar0](https://linkedin.com/in/thamillycavallar0/)
- **GitHub:** [@vitoriacdev](https://github.com/vitoriacdev)

## Licença

© 2026 Vitória Cavallaro. Todos os direitos reservados.
