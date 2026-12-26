# Devlog do Serpdroid OS

<p align="center"><img src="icone.png" width="140" alt="Ícone do Serpdroid OS"></p>

Como um celular antigo ganhou uma tela inicial nova. Com pressa? Vá direto ao [resumo](#resumo).

Projeto de **Antônio Ângelo**, feito junto com o Claude (IA da Anthropic), que escreveu o código a partir das ideias e dos testes dele.

## O começo (22/12)

O ponto de partida foi um **Samsung Galaxy J1 Mini (SM-J105B)**: Android 5.1.1, 768 MB de RAM e 8 GB de espaço. A ideia era fazer ele parecer um celular novo, sem trocar o sistema.

O Android é o sistema do celular. A tela inicial (o *launcher*) é só um app dele, e dá para trocar por outra. O Serpdroid é isso: **não é uma ROM** e não apaga o Android.

Com tão pouca memória, as regras foram: Kotlin, telas nativas do Android e nada de biblioteca pesada. E uma regra que valeu o projeto inteiro: **nada de função falsa**. Se um botão está na tela, ele faz o que diz.

## Os primeiros tropeços

- Compilar no computador deu erro atrás de erro, e o primeiro teste nem abriu.
- Veio um instalador para o TWRP (o *recovery* do aparelho), refeito até funcionar.
- O Android recusou uma instalação por `VERSION_DOWNGRADE`, que é tentar instalar uma versão mais antiga por cima.

## Atualizando sozinho (23 e 24/12)

O APK passou a morar neste GitHub, com um arquivo `update.json` dizendo qual é a versão mais nova. Para provar que funcionava, saiu a **versão 9: uma atualização que não mudava nada**.

Não funcionou. O Android 5.1 é velho demais para conhecer o certificado que protege o site. A versão 10 passou a levar os [certificados da Let's Encrypt](https://letsencrypt.org/certificates/) junto, com a verificação continuando ligada.

```mermaid
flowchart LR
  G[GitHub: update.json] --> C{Versão mais nova?}
  C -- sim --> P[Baixa o APK]
  P --> I[Instala]
  C -- não --> N[Fica como está]
```

## O celular virou servidor

O **SerpDrive** passa arquivos pelo navegador, na rede Wi-Fi. O **SerpServer** hospeda um site direto do J1, com estatísticas, alertas de acesso estranho e botão de bloquear.

## Serpdroid Plus

Para celulares com Android 10 ou mais novo nasceu a segunda edição, com páginas, gaveta de apps, widgets, painel de atalhos e personalização. No caminho, o Play Protect barrou a instalação por causa do acesso às notificações. A saída foi publicar também uma **versão direta**, sem esse acesso.

## Amizade Amigável (24/12)

Bata um celular no outro, confira o código e os dois dizem "Sim". O primeiro amigo transforma o ícone em **SerpFriends**, com chat, ligação de voz, fotos, barrinhas de quem está falando e figurinhas com som. **Vídeo ficou de fora de propósito**, por segurança.

```mermaid
sequenceDiagram
  participant A as Celular A
  participant B as Celular B
  A->>B: toque (mesmo Wi-Fi)
  Note over A,B: os dois conferem o código
  A->>B: Sim
  B->>A: Sim
  A->>B: mensagens e voz cifradas, sem servidor
```

Na mesma leva vieram o telefone (que mostra "Sem rede" sem chip), os toques, o **teclado próprio**, o termômetro e o Termux.

## Cara de celular novo (25 e 26/12)

- **Publicado (v18 e Plus 2.6):** tela de "Olá" em várias línguas, perfil com PIN e foto, teclado redesenhado, atualização automática e botão de resetar.
- **Publicado (v20 e Plus 2.8):** papéis de parede com fotos, app de Configurações, ajuda contra o aviso "DiagMonAgent parou" (um app da Samsung), tela para mandar feedback (o envio direto ainda será ligado) e atualização de teste só para o celular de quem desenvolve.

## Tudo o que ele tem

| Área | O que tem |
|---|---|
| Tela inicial | Páginas, pastas, categorias, pesquisa, painel de atalhos, apps recentes |
| Segurança | PIN, bloqueio após erros, mensagens e voz cifradas |
| Apps próprios | Câmera com leitor de QR, Wi-Fi, SerpDrive, SerpServer, SerpStore, calculadora, notas, termômetro, telefone |
| Amigos | Toque para adicionar, chat, ligação de voz, figurinhas |
| Teclado | Temas, emojis, voz, colar, tradução PT/EN |
| Sistema | Tela de Olá, atualização, reset, anotação de erros |

Alguns recursos existem só em uma das edições ou dependem do aparelho.

## O que foi usado, com os links

**Serviços pela internet**

- [Open-Meteo](https://open-meteo.com): a API do clima.
- [MyMemory](https://mymemory.translated.net): a API de tradução do teclado.
- [Google Apps Script](https://developers.google.com/apps-script): vai receber o feedback (ainda não ligado).

**Ferramentas e bibliotecas**

- [Kotlin](https://kotlinlang.org) e [ZXing](https://github.com/zxing/zxing) (QR Code)
- [TWRP](https://twrp.me)

**Apps da SerpStore, feitos por outras pessoas**

- [Markor](https://github.com/gsantner/markor), [Material Files](https://github.com/zhanghai/MaterialFiles), [KeePassDX](https://github.com/Kunzisoft/KeePassDX) e [Termux](https://github.com/termux/termux-app), com downloads do [F-Droid](https://f-droid.org) e do GitHub

**Imagem**

- Papel de parede "Aurora": tommyvideo, no [Pixabay](https://pixabay.com)

## Feedback

Por enquanto, mande pela aba [Issues](https://github.com/antnewscript/Serpdroid-v1/issues). Ela é pública: não escreva senha, telefone nem nada pessoal.

Está vindo um envio de dentro do app, para um painel com senha. A imagem abaixo é uma **prévia com mensagens de exemplo**:

<p align="center"><img src="docs/site-feedback.png" width="320" alt="Prévia do painel de feedback, com mensagens de exemplo"></p>

## Resumo

O Serpdroid OS é uma tela inicial para Android que começou para dar vida nova a um Galaxy J1 Mini. Tem duas edições (Clássico, para Android 5.1, e Plus, para Android 10 ou mais novo), apps próprios, amigos por toque com chat e voz, teclado e atualização pelo GitHub. Não tem servidor próprio; o que sai do aparelho está descrito no [README](README.md#privacidade). É um projeto pessoal, sem garantia, e várias telas ainda não foram testadas em muitos aparelhos.
