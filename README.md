<div align="center">

# Brunow Digital

**Portal de conteúdo sobre marketing digital e renda extra, com painel administrativo próprio.**

![PHP](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-3.7-0769AD?logo=jquery&logoColor=white)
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

## Funcionalidades

### Site público
- **Home dinâmica**: banner rotativo, captura de e-mail, apresentação do autor, seis especialidades
  animadas, depoimentos e serviços, tudo vindo do banco de dados
- **Portal de notícias**: listagem paginada, filtro por categoria, busca por título e URLs amigáveis
  (`/noticias/categoria/titulo-do-artigo`)
- **Página do artigo**: compartilhamento (Facebook, X, WhatsApp, LinkedIn) e navegação entre artigos
- **Contato**: mapa interativo do Google Maps com busca de endereço e formulário enviado via AJAX
- **Monetização**: blocos do Google AdSense inseridos automaticamente ao longo dos artigos
- **Responsivo**: layout adaptado para celular, com menu mobile

### Painel administrativo
- Login com "lembrar-me" e **três níveis de acesso** (Normal, Sub Administrador, Administrador)
- **Dashboard** com usuários online, total de visitas e visitas do dia (métricas próprias)
- **CRUD completo** de depoimentos, serviços, slides, categorias e notícias, com ordenação e paginação
- **Editor de texto rico** (TinyMCE) e upload de imagens (slides redimensionados automaticamente)
- Edição das configurações do site e gestão de usuários do painel

## Telas

<table>
  <tr>
    <td width="50%"><img src="screenshots/noticias.jpg" alt="Portal de notícias"><br><sub>Portal de notícias: busca, categorias e paginação</sub></td>
    <td width="50%"><img src="screenshots/noticia.jpg" alt="Página do artigo"><br><sub>Página do artigo</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/contato.jpg" alt="Contato com mapa"><br><sub>Contato com Google Maps e formulário AJAX</sub></td>
    <td width="50%"><img src="screenshots/painel-login.jpg" alt="Login do painel"><br><sub>Login do painel administrativo</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/painel-dashboard.jpg" alt="Dashboard do painel"><br><sub>Dashboard com métricas de acesso</sub></td>
    <td width="50%"><img src="screenshots/painel-editor.jpg" alt="Cadastro de notícia"><br><sub>Cadastro de notícia com editor rico</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/painel-lista.jpg" alt="Gestão de conteúdo"><br><sub>Gestão de conteúdo: editar, excluir e reordenar</sub></td>
    <td width="50%" align="center">
      <img src="screenshots/mobile-noticias.jpg" alt="Notícias no celular" width="45%">
      <img src="screenshots/mobile-menu.jpg" alt="Menu mobile" width="45%"><br>
      <sub>Versão mobile: notícias e menu</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Ver a página inicial completa</b></summary>
<br>
<img src="screenshots/home-completa.jpg" alt="Página inicial completa">
</details>

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | PHP 8 orientado a objetos, PDO (prepared statements) |
| Banco de dados | MySQL / MariaDB (utf8mb4) |
| Front-end | HTML5, CSS3 (layout responsivo), jQuery, Font Awesome |
| Servidor | Apache com `mod_rewrite` |
| E-mail | PHPMailer via SMTP |
| Editor e imagens | TinyMCE, WideImage |
| Integrações | Google Maps, Google Tag Manager, Google Analytics 4, Google AdSense |

## Arquitetura

- **Front controller**: o `.htaccess` direciona todas as URLs para um único ponto de entrada, que
  resolve a rota e carrega a página. Site público e painel têm roteadores separados.
- **Camada de acesso a dados** com PDO e conexão única (singleton), e helpers genéricos de CRUD no painel.
- **Configuração por ambiente**: URL, banco, SMTP, chaves de APIs e integrações de analytics/anúncios
  ficam num arquivo de ambiente fora do controle de versão. Assim o mesmo código roda localmente
  (sem enviar e-mails nem registrar métricas) e em produção.
- **Formulários assíncronos** (AJAX + JSON) para contato e newsletter.
- **Métricas próprias** de visitas únicas e usuários online, além do GTM/GA4.

## Autor

**Klaussio Brunow Carvalho**

[![GitHub](https://img.shields.io/badge/GitHub-klaussio-181717?logo=github)](https://github.com/klaussio)
[![Instagram](https://img.shields.io/badge/Instagram-klaussio.brunow-E4405F?logo=instagram&logoColor=white)](https://instagram.com/klaussio.brunow)
[![Site](https://img.shields.io/badge/site-brunowdigital.com-0A0A23)](https://brunowdigital.com)

Quer conversar sobre o projeto ou ver uma demonstração? Entre em contato por um dos canais acima.

---

<sub>© Klaussio Brunow Carvalho. Todos os direitos reservados. As imagens são capturas do sistema em ambiente de desenvolvimento.</sub>
