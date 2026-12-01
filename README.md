<div align="center">

# Brunow Digital

**Site da Brunow Digital (sistemas, marketing digital e e-commerce), com portal de conteúdo, página de projetos e painel administrativo próprio.**

![PHP](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-sem%20frameworks-F7DF1E?logo=javascript&logoColor=black)
![Apache](https://img.shields.io/badge/Apache%20%2F%20LiteSpeed-mod__rewrite-D22128?logo=apache&logoColor=white)
![No ar](https://img.shields.io/badge/no%20ar-brunowdigital.com-00B5E8)
![Código](https://img.shields.io/badge/código--fonte-privado-555?logo=github)

<img src="screenshots/home.jpg" alt="Página inicial da Brunow Digital" width="900">

</div>

> 🔒 **Repositório de apresentação.** O código-fonte fica em um repositório privado, porque este
> é um projeto comercial em produção ([brunowdigital.com](https://brunowdigital.com)).
> Aqui estão as funcionalidades, a arquitetura e as telas do sistema.

## Sobre o projeto

A Brunow Digital é uma empresa de **desenvolvimento de sistemas, marketing digital e e-commerce**.
O site dela foi feito do zero em PHP, **sem framework**: página institucional, portal de artigos,
página de projetos e um **painel administrativo próprio**, de onde sai todo o conteúdo (textos da
home, especialidades, depoimentos, serviços, projetos, categorias e artigos), com controle de
acesso por níveis de usuário.

## O topo que conta uma trajetória

Conforme a página rola, o arco do logo se desenha, três marcos acendem e três frases entram em
sequência: o problema, a virada e o convite para receber os conteúdos por e-mail. No celular e
para quem prefere menos movimento, o topo já aparece pronto.

<table>
  <tr>
    <td width="33%"><img src="screenshots/home-scroll-1.jpg" alt="Topo da home, primeiro momento"><br><sub>1. O problema</sub></td>
    <td width="33%"><img src="screenshots/home-scroll-2.jpg" alt="Topo da home, segundo momento"><br><sub>2. A virada</sub></td>
    <td width="33%"><img src="screenshots/home.jpg" alt="Topo da home, terceiro momento"><br><sub>3. A trajetória completa</sub></td>
  </tr>
</table>

## Funcionalidades

### Site público
- **Home "trajetória"**: topo animado pelo scroll, apresentação do CEO, seis especialidades,
  últimos artigos, um passo a passo interativo ("segure para traçar"), depoimentos, os três
  pilares de serviço e perguntas frequentes, tudo vindo do banco de dados
- **Projetos**: cartões com imagem, tipo, tecnologias e link para o código no GitHub, cadastrados
  pelo painel
- **Portal de conteúdo**: artigos sobre os três pilares, destaque para o mais recente, filtro por
  categoria, busca com endereço próprio, paginação e URLs amigáveis
  (`/noticias/categoria/titulo-do-artigo`)
- **Página do artigo**: tempo de leitura, barra de progresso, compartilhamento (WhatsApp, LinkedIn,
  Facebook, X e copiar link) e navegação entre artigos
- **Contato**: formulário enviado via AJAX e mapa do Google Maps com busca de endereço
- **Monetização**: anúncios do Google AdSense em posições fixas e rotuladas como "Publicidade"
  (depois da abertura, no meio e no fim do artigo, numa coluna ao lado do texto em telas largas e
  entre os cartões do portal), sem empurrar o texto ao carregar, e `ads.txt` gerado pelo sistema
- **Privacidade (LGPD)**: política de privacidade e aviso de cookies com **Aceitar** e **Recusar**
  do mesmo tamanho, ligado ao modo de consentimento do Google. Sem a escolha, o Analytics mede sem
  gravar cookies e os anúncios não são personalizados; "Preferências de cookies", no rodapé, reabre
  o aviso
- **SEO**: `sitemap.xml` e `robots.txt` gerados a partir do banco, endereço único em HTTPS (sem
  www), link canônico e Open Graph em todas as páginas, artigos com endereço antigo respondendo
  301 para o novo e 404 de verdade (HTTP 404)
- **Desempenho**: imagens servidas em WebP, com cópia gerada automaticamente a cada envio
- **Responsivo e acessível**: do celular ao monitor largo, com menu em tela cheia no celular, foco
  visível, alvos de toque de 44px e respeito à preferência de reduzir movimento

### Painel administrativo
- Login com "lembrar-me" por token seguro e **três níveis de acesso** (Normal, Sub Administrador,
  Administrador)
- Menu lateral que mostra só as telas que cada cargo pode abrir e vira gaveta no celular
- **Início** com atalhos, usuários online, total de visitas e visitas do dia (métricas próprias)
- **CRUD completo** de depoimentos, serviços, slides, categorias, artigos e projetos, com
  ordenação, paginação e confirmação de exclusão em janela própria
- **Editor de texto rico** (TinyMCE) e upload de imagens com redimensionamento e cópia em WebP
- Edição das configurações do site (inclusive o título de cada especialidade) e gestão de
  usuários, com senha forte obrigatória

## Telas

<table>
  <tr>
    <td width="50%"><img src="screenshots/projetos.jpg" alt="Página de projetos"><br><sub>Projetos com tecnologias e link para o GitHub</sub></td>
    <td width="50%"><img src="screenshots/noticias.jpg" alt="Portal de conteúdo"><br><sub>Portal: destaque, busca e categorias</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/noticia.jpg" alt="Página do artigo"><br><sub>Página do artigo com tempo de leitura</sub></td>
    <td width="50%"><img src="screenshots/cookies.jpg" alt="Aviso de cookies"><br><sub>Aviso de cookies (LGPD) na primeira visita</sub></td>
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
    <td width="50%"><img src="screenshots/painel-lista.jpg" alt="Gestão de artigos"><br><sub>Gestão de conteúdo: editar, excluir e reordenar</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/painel-projetos.jpg" alt="Gestão de projetos"><br><sub>Projetos cadastrados pelo painel</sub></td>
    <td width="50%"><img src="screenshots/painel-editor.jpg" alt="Cadastro de artigo"><br><sub>Cadastro de artigo com editor rico</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/painel-confirmar.jpg" alt="Confirmação de exclusão"><br><sub>Confirmação de exclusão em janela própria</sub></td>
    <td width="50%"></td>
  </tr>
</table>

### No celular

<table>
  <tr>
    <td width="33%" align="center"><img src="screenshots/mobile-home.jpg" alt="Home no celular"><br><sub>Home com o topo pronto</sub></td>
    <td width="33%" align="center"><img src="screenshots/mobile-projetos.jpg" alt="Projetos no celular"><br><sub>Projetos</sub></td>
    <td width="33%" align="center"><img src="screenshots/mobile-noticias.jpg" alt="Portal no celular"><br><sub>Portal de conteúdo</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="screenshots/mobile-menu.jpg" alt="Menu do site no celular"><br><sub>Menu do site</sub></td>
    <td width="33%" align="center"><img src="screenshots/mobile-cookies.jpg" alt="Aviso de cookies no celular"><br><sub>Aviso de cookies</sub></td>
    <td width="33%" align="center"><img src="screenshots/painel-mobile.jpg" alt="Menu do painel no celular"><br><sub>Painel com o menu em gaveta</sub></td>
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
- Capas dos artigos desenhadas em HTML/CSS e exportadas em JPG e WebP

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | PHP 8 orientado a objetos, PDO (prepared statements) |
| Banco de dados | MySQL / MariaDB (utf8mb4) |
| Front-end | HTML5, CSS3 (tokens de design, layout responsivo), JavaScript sem frameworks, Font Awesome |
| Servidor | Apache / LiteSpeed com `mod_rewrite`, HTTPS |
| E-mail | PHPMailer via SMTP |
| Editor e imagens | TinyMCE, WideImage, GD (WebP) |
| Integrações | Google Analytics 4 com modo de consentimento, Google Tag Manager, Google AdSense, Google Maps |

## Arquitetura

- **Front controller**: todas as URLs passam por um único ponto de entrada, que resolve a rota
  antes de enviar qualquer HTML (o que permite responder 404 e 301 de verdade) e carrega a página.
  Site público e painel têm roteadores separados.
- **Camada de acesso a dados** com PDO e conexão única (singleton), e helpers genéricos de CRUD no painel.
- **Configuração por ambiente**: URL, banco, SMTP, chaves de APIs e integrações de analytics e
  anúncios ficam num arquivo de ambiente fora do controle de versão. Assim o mesmo código roda
  localmente (sem enviar e-mails nem registrar métricas, com prévia dos espaços de anúncio) e em
  produção.
- **Consentimento antes de tudo**: o estado do consentimento é enviado ao Google antes de carregar
  o Analytics e o AdSense, e a escolha da pessoa vale para as páginas seguintes.
- **Segurança**: senhas com hash, proteção CSRF em todos os formulários do painel, permissões
  conferidas no servidor, consultas com parâmetros vinculados e bloqueio de acesso direto a
  arquivos internos.
- **Formulários assíncronos** (AJAX + JSON) para contato e inscrição por e-mail.
- **Métricas próprias** de visitas únicas e usuários online, além do GA4.

## Autor

**Klaussio Brunow Carvalho**, CEO da Brunow Digital

[![GitHub](https://img.shields.io/badge/GitHub-klaussio-181717?logo=github)](https://github.com/klaussio)
[![Instagram](https://img.shields.io/badge/Instagram-klaussio.brunow-E4405F?logo=instagram&logoColor=white)](https://instagram.com/klaussio.brunow)
[![Site](https://img.shields.io/badge/site-brunowdigital.com-0A0A23)](https://brunowdigital.com)

Quer conversar sobre o projeto ou ver uma demonstração? Entre em contato por um dos canais acima.

---

<sub>© Klaussio Brunow Carvalho. Todos os direitos reservados. As telas do site são capturas do site no ar (com os anúncios escondidos); as do painel, do ambiente de desenvolvimento, com os logins ocultados. Os depoimentos da home aparecem como exemplo.</sub>
