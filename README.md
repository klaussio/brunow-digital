<div align="center">

# Brunow Digital

**Portal de conteúdo sobre marketing digital e renda extra, com painel administrativo próprio.**

![PHP](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-sem%20frameworks-F7DF1E?logo=javascript&logoColor=black)
![Apache](https://img.shields.io/badge/Apache-mod__rewrite-D22128?logo=apache&logoColor=white)
![Código](https://img.shields.io/badge/código--fonte-privado-555?logo=github)

<img src="screenshots/home.jpg" alt="Página inicial da Brunow Digital" width="900">

</div>

> 🔒 **Repositório de apresentação.** O código-fonte fica em um repositório privado, porque este
> é um projeto comercial de produção ([brunowdigital.com](https://brunowdigital.com)).
> Aqui estão as funcionalidades, a arquitetura e as telas do sistema.

## Sobre o projeto

A Brunow Digital é um site institucional com portal de notícias, feito do zero em PHP, **sem
framework**. Todo o conteúdo do site (textos da home, especialidades, depoimentos, serviços,
categorias e artigos) é gerenciado por um **painel administrativo próprio**, com controle de acesso
por níveis de usuário.

O site e o painel ganharam um visual novo: movimento guiado pelo scroll, paleta tirada do logo e uma
única ação em todas as páginas, receber os novos conteúdos por e-mail.

## O topo que conta uma trajetória

Conforme a página rola, o arco do logo se desenha, três marcos acendem e três frases entram em
sequência até o convite para receber os conteúdos por e-mail. No celular e para quem prefere menos
movimento, o topo já aparece pronto.

<table>
  <tr>
    <td width="33%"><img src="screenshots/home-scroll-1.jpg" alt="Topo da home, primeiro momento"><br><sub>1. A promessa fácil</sub></td>
    <td width="33%"><img src="screenshots/home-scroll-2.jpg" alt="Topo da home, segundo momento"><br><sub>2. O caminho claro</sub></td>
    <td width="33%"><img src="screenshots/home.jpg" alt="Topo da home, terceiro momento"><br><sub>3. A trajetória completa</sub></td>
  </tr>
</table>

## Funcionalidades

### Site público
- **Home "trajetória"**: topo animado pelo scroll, apresentação do autor, seis frentes de conteúdo,
  últimos artigos, um passo a passo interativo ("segure para traçar"), depoimentos, serviços e
  perguntas frequentes, tudo vindo do banco de dados
- **Uma só ação**: todas as chamadas levam à inscrição por e-mail
- **Portal de notícias**: destaque para o mais recente, filtro por categoria, busca com endereço
  próprio, paginação e URLs amigáveis (`/noticias/categoria/titulo-do-artigo`)
- **Página do artigo**: tempo de leitura, barra de progresso, compartilhamento (WhatsApp, LinkedIn,
  Facebook, X e copiar link) e navegação entre artigos
- **Contato**: formulário enviado via AJAX e mapa do Google Maps com busca de endereço
- **Monetização**: blocos do Google AdSense inseridos automaticamente ao longo dos artigos
- **Responsivo e acessível**: do celular ao monitor largo, com menu em tela cheia no celular, foco
  visível, alvos de toque de 44px e respeito à preferência de reduzir movimento

### Painel administrativo
- Login com "lembrar-me" por token seguro e **três níveis de acesso** (Normal, Sub Administrador,
  Administrador)
- Menu lateral que mostra só as telas que cada cargo pode abrir e vira gaveta no celular
- **Início** com atalhos, usuários online, total de visitas e visitas do dia (métricas próprias)
- **CRUD completo** de depoimentos, serviços, slides, categorias e notícias, com ordenação,
  paginação e confirmação de exclusão em janela própria
- **Editor de texto rico** (TinyMCE) e upload de imagens (slides redimensionados automaticamente)
- Edição das configurações do site e gestão de usuários, com senha forte obrigatória

## Telas

<table>
  <tr>
    <td width="50%"><img src="screenshots/noticias.jpg" alt="Portal de notícias"><br><sub>Portal: destaque, busca e categorias</sub></td>
    <td width="50%"><img src="screenshots/noticia.jpg" alt="Página do artigo"><br><sub>Página do artigo com tempo de leitura</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/contato.jpg" alt="Contato"><br><sub>Contato com formulário AJAX</sub></td>
    <td width="50%"><img src="screenshots/contato-mapa.jpg" alt="Mapa da página de contato"><br><sub>Mapa do Google Maps com busca de endereço</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/erro-404.jpg" alt="Página 404"><br><sub>Página 404: a trajetória que não leva a lugar nenhum</sub></td>
    <td width="50%"><img src="screenshots/painel-login.jpg" alt="Login do painel"><br><sub>Login do painel administrativo</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/painel-dashboard.jpg" alt="Início do painel"><br><sub>Início do painel com atalhos e métricas de acesso</sub></td>
    <td width="50%"><img src="screenshots/painel-lista.jpg" alt="Gestão de notícias"><br><sub>Gestão de conteúdo: editar, excluir e reordenar</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/painel-confirmar.jpg" alt="Confirmação de exclusão"><br><sub>Confirmação de exclusão em janela própria</sub></td>
    <td width="50%"><img src="screenshots/painel-editor.jpg" alt="Cadastro de notícia"><br><sub>Cadastro de notícia com editor rico</sub></td>
  </tr>
</table>

### No celular

<table>
  <tr>
    <td width="25%" align="center"><img src="screenshots/mobile-home.jpg" alt="Home no celular"><br><sub>Home com o topo pronto</sub></td>
    <td width="25%" align="center"><img src="screenshots/mobile-noticias.jpg" alt="Notícias no celular"><br><sub>Portal de notícias</sub></td>
    <td width="25%" align="center"><img src="screenshots/mobile-menu.jpg" alt="Menu do site no celular"><br><sub>Menu do site</sub></td>
    <td width="25%" align="center"><img src="screenshots/painel-mobile.jpg" alt="Menu do painel no celular"><br><sub>Painel com o menu em gaveta</sub></td>
  </tr>
</table>

<details>
<summary><b>Ver a página inicial completa</b></summary>
<br>
<img src="screenshots/home-completa.jpg" alt="Página inicial completa">
</details>

## Design e movimento

- Paleta tirada do logo (azul royal e ciano sobre azul-tinta) e tipografia Sora, Manrope e
  JetBrains Mono
- Animações feitas só com `transform` e `opacity`, pausadas quando a aba fica escondida
- Topo estático no celular, no tablet em pé e para quem ativa "reduzir movimento" no sistema
- Entradas suaves ao rolar, linhas que se desenham e barras de rolagem personalizadas no site e
  no painel

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | PHP 8 orientado a objetos, PDO (prepared statements) |
| Banco de dados | MySQL / MariaDB (utf8mb4) |
| Front-end | HTML5, CSS3 (tokens de design, layout responsivo), JavaScript sem frameworks, Font Awesome |
| Servidor | Apache com `mod_rewrite` |
| E-mail | PHPMailer via SMTP |
| Editor e imagens | TinyMCE, WideImage |
| Integrações | Google Maps, Google Tag Manager, Google Analytics 4, Google AdSense |

## Arquitetura

- **Front controller**: o `.htaccess` direciona todas as URLs para um único ponto de entrada, que
  resolve a rota antes de enviar qualquer HTML (o que permite responder 404 de verdade) e carrega a
  página. Site público e painel têm roteadores separados.
- **Camada de acesso a dados** com PDO e conexão única (singleton), e helpers genéricos de CRUD no painel.
- **Configuração por ambiente**: URL, banco, SMTP, chaves de APIs e integrações de analytics/anúncios
  ficam num arquivo de ambiente fora do controle de versão. Assim o mesmo código roda localmente
  (sem enviar e-mails nem registrar métricas) e em produção.
- **Segurança**: senhas com hash, proteção CSRF em todos os formulários do painel, permissões
  conferidas no servidor e consultas com parâmetros vinculados.
- **Formulários assíncronos** (AJAX + JSON) para contato e newsletter.
- **Métricas próprias** de visitas únicas e usuários online, além do GTM/GA4.

## Autor

**Klaussio Brunow Carvalho**

[![GitHub](https://img.shields.io/badge/GitHub-klaussio-181717?logo=github)](https://github.com/klaussio)
[![Instagram](https://img.shields.io/badge/Instagram-klaussio.brunow-E4405F?logo=instagram&logoColor=white)](https://instagram.com/klaussio.brunow)
[![Site](https://img.shields.io/badge/site-brunowdigital.com-0A0A23)](https://brunowdigital.com)

Quer conversar sobre o projeto ou ver uma demonstração? Entre em contato por um dos canais acima.

---

<sub>© Klaussio Brunow Carvalho. Todos os direitos reservados. As imagens são capturas do sistema em ambiente de desenvolvimento; os logins de acesso foram ocultados.</sub>
