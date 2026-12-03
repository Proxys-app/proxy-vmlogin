[![proxys.app: Proxy Móvel brasileiro dedicado](assets/banner.png)](https://proxys.app)

# Proxy no VMLogin: configuração do Proxy Móvel brasileiro (proxys.app)

[English](README.en.md)

Como configurar o Proxy Móvel dedicado no VMLogin: dados do perfil virtual, teste de conexão, fuso e idioma coerentes e o que conferir antes do primeiro login.

Roteiro rápido abaixo. O passo a passo completo, com explicações e o que conferir em cada etapa, está no guia: **[Proxy Móvel no VMLogin: passo a passo](https://proxys.app/blog/proxy-no-vmlogin)**.

Os dados do proxy (host, porta, usuário e senha) ficam em **Meu painel → Meus Proxies** depois de ativar o Proxy Móvel.

## Configurando o proxy do perfil

- Tipo: SOCKS5 ou HTTP, o mesmo protocolo que aparece no seu Proxy Móvel.
- Host: o endereço mostrado em Meus Proxies.
- Porta: a porta IPv4. A porta IPv6 é uma segunda saída, com IP diferente da primeira.
- Usuário e senha: as credenciais de autenticação do proxy, copiadas pelo botão do painel para não levar espaço junto.

## Antes do primeiro login

- Fuso horário e idioma pelo IP: horário de Brasília e português do Brasil.
- WebRTC configurado para não revelar o seu IP real (a opção que substitui pelo IP do proxy).
- Um proxy por conta independente, conferido antes de logar: trocar o proxy depois que a conta já foi usada também é uma mudança que a plataforma vê.

## Planos

| Plano | Preço | Banda |
|---|---|---|
| Diário | R$ 24,99 | Ilimitada |
| Semanal | R$ 119,99 | Ilimitada |
| Mensal | R$ 349,99 | Ilimitada, com troca de IP sob demanda |
| Por GB | a partir de R$ 4,99 | Limitada ao total de GB contratado |

Pix ou cartão, liberação em minutos. Preços de dezembro de 2026; os atuais estão sempre em [proxys.app/planos](https://proxys.app/planos).

## Outros repositórios

- **Linguagens:** [Python](https://github.com/Proxys-app/proxy-api-python) · [Node.js](https://github.com/Proxys-app/proxy-api-node) · [PHP](https://github.com/Proxys-app/proxy-api-php) · [Go](https://github.com/Proxys-app/proxy-api-go) · [Java](https://github.com/Proxys-app/proxy-api-java) · [C#](https://github.com/Proxys-app/proxy-api-csharp) · [cURL](https://github.com/Proxys-app/proxy-api-curl)
- **Navegadores antidetect:** [AdsPower](https://github.com/Proxys-app/proxy-adspower) · [BitBrowser](https://github.com/Proxys-app/proxy-bitbrowser) · [DICloak](https://github.com/Proxys-app/proxy-dicloak) · [Dolphin Anty](https://github.com/Proxys-app/proxy-dolphin-anty) · [GeeLark](https://github.com/Proxys-app/proxy-geelark) · [GoLogin](https://github.com/Proxys-app/proxy-gologin) · [HideMyAcc](https://github.com/Proxys-app/proxy-hidemyacc) · [Incogniton](https://github.com/Proxys-app/proxy-incogniton) · [ixBrowser](https://github.com/Proxys-app/proxy-ixbrowser) · [Kameleo](https://github.com/Proxys-app/proxy-kameleo) · [Linken Sphere](https://github.com/Proxys-app/proxy-linken-sphere) · [MoreLogin](https://github.com/Proxys-app/proxy-morelogin) · [Multilogin](https://github.com/Proxys-app/proxy-multilogin) · [Octo Browser](https://github.com/Proxys-app/proxy-octo-browser) · [Undetectable](https://github.com/Proxys-app/proxy-undetectable) · [Vision Browser](https://github.com/Proxys-app/proxy-vision-browser) · [VMLogin](https://github.com/Proxys-app/proxy-vmlogin)
- **Todos os exemplos:** [api-examples](https://github.com/Proxys-app/api-examples)

## Suporte

[suporte@proxys.app](mailto:suporte@proxys.app) · [Telegram](https://t.me/proxysapp_suporte) · [proxys.app](https://proxys.app)

Licença MIT.

VMLogin é marca de seus respectivos donos; este repositório é um guia de configuração da proxys.app.
