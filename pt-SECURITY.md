**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | Português | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

<!--
  ======================================================================
   VD GOOGLE  ::  your Google services, read on-device
   RCS, Google Wallet and Play Integrity attestations, read on-device via root.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Google
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Google.4803837/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](pt-SECURITY) · [العربية](pt-SECURITY) · [Čeština](pt-SECURITY) · [Deutsch](pt-SECURITY) · [Español](pt-SECURITY) · [فارسی](pt-SECURITY) · [Français](pt-SECURITY) · [हिन्दी](pt-SECURITY) · [Bahasa Indonesia](pt-SECURITY) · [Italiano](pt-SECURITY) · [日本語](pt-SECURITY) · [한국어](pt-SECURITY) · [Nederlands](pt-SECURITY) · [Polski](pt-SECURITY) · Português · [Русский](pt-SECURITY) · [Svenska](pt-SECURITY) · [ไทย](pt-SECURITY) · [Türkçe](pt-SECURITY) · [Українська](pt-SECURITY) · [Tiếng Việt](pt-SECURITY) · [中文](pt-SECURITY)

---

# Política de segurança

O VD Google é uma ferramenta de privacidade. Ele roda como root e lê estado sensível,
então relatos de segurança são levados a sério.

## Relatando uma vulnerabilidade

Por favor, relate problemas de segurança **em privado**, não em uma issue pública:

- E-mail **vd.priv8@pm.me**.
- Descreva o problema, a versão afetada e como reproduzi-lo.
- Se tratar de exposição de dados, descreva a classe do problema, você não precisa anexar
  um exploit funcional.

Você receberá uma resposta o mais rápido possível. Por favor, dê um prazo razoável para
corrigir o problema antes de qualquer divulgação pública.

## O que conta como problema de segurança

Por causa do que o VD Google promete, estes são especialmente importantes:

- Qualquer coisa que faria o aplicativo alcançar a rede ou enviar quaisquer dados para
  fora do dispositivo.
- Qualquer coisa que vazaria dados pessoais para uma **exportação** (um número de
  telefone, credencial, conteúdo de mensagem, nome de contato ou uma impressão digital
  ligada a uma identidade).
- Qualquer coisa que permita que a única ação de higienização altere o estado sem
  confirmação ou sem ser registrada.

## O que não é um problema de segurança

- Uma leitura que parece "errada" mas é a verdade honesta (por exemplo, linhas de RCS do
  lado da operadora aparecendo como Não enquanto o RCS roda no backend do Google). Veja o
  [guia do usuário](pt-USER-GUIDE).
- A ausência de um veredito do Play Integrity. Esse veredito não está no dispositivo e o
  VD Google não vai inventá-lo.

## Versões suportadas

Apenas a versão lançada mais recente é suportada. Por favor, reproduza na build mais
recente antes de relatar.

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VD171. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
