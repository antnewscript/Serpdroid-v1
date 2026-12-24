<p align="center"><img src="icone.png" width="96" alt="Ícone do Serpdroid OS"></p>

# Serpdroid OS

Tela inicial (launcher) para Android, feita por Antônio Ângelo. Não substitui o sistema do celular.

São duas edições:

| Edição | Para quais celulares | Baixar |
|---|---|---|
| **Serpdroid Plus 2.1** | Android 10 ou mais novo | [SerpdroidPlus_v2.1.apk](SerpdroidPlus_v2.1.apk) |
| **Serpdroid Clássico (v14)** | Android 5.1, feito para o Galaxy J1 Mini | [SerpdroidOS_v14.apk](SerpdroidOS_v14.apk) |

## Serpdroid Plus

> A versão 2.1 compila e está assinada, mas **ainda não foi testada em um celular**. Se algo falhar, anote o que você fez e o modelo do aparelho.

### Recursos

- **Tela inicial de verdade:** páginas para os lados, ícones que você arrasta para onde quiser e pastas
- **Gaveta de apps:** deslize para cima para ver todos, com pesquisa
- **Widgets:** deslize para a página da esquerda para ver relógio, clima, bateria e sua nota
- **Painel:** deslize para baixo para ver atalhos e notificações, com foto quando o app envia
- **Personalizar:** foto sua de fundo, cores que acompanham a foto, formato e tamanho dos ícones
- Bloqueio por PIN, bloco de notas, SerpDrive com HTTPS e SerpStore
- NFC, lanterna e outros recursos aparecem conforme o que o aparelho tem
- Pagamento por aproximação feito pela Carteira do Google

### Como usar

| Para | Faça |
|---|---|
| Ver todos os apps | Deslize para cima |
| Colocar um app na tela | Na gaveta, segure o app |
| Mover um ícone | Segure e arraste. Para outra página, passe sobre "‹ Página" ou "Página ›" e solte no lugar |
| Criar pasta | Arraste um app para cima de outro |
| Tirar da pasta | Abra a pasta e segure o app |
| Remover da tela | Arraste até "Remover" |

### Instalar

1. Baixe o APK no celular e abra o arquivo.
2. Se o Android pedir, permita instalar apps dessa fonte.
3. Para usar como tela inicial: **Central > Personalizar > Usar como tela inicial do celular**.

### Liberar notificações

No painel, toque em **Liberar notificações**. No Android 13 ou mais novo, o sistema pode dizer que a configuração é restrita. Nesse caso, abra as informações do app, toque nos três pontinhos, permita as configurações restritas e tente de novo.

### SerpDrive no computador

O celular e o computador precisam estar na mesma rede Wi-Fi. O navegador avisa sobre o certificado porque ele é criado pelo próprio celular: confira se a impressão digital SHA-256 é a mesma que aparece no app antes de continuar.

## Serpdroid Clássico

| Arquivo | Para que serve |
|---|---|
| [SerpdroidOS_v14.apk](SerpdroidOS_v14.apk) | Versão atual, instalação normal |
| [Serpdroid_v14_TWRP.zip](Serpdroid_v14_TWRP.zip) | Versão atual pelo TWRP (necessário para as miniaturas dos apps recentes e para atualizar sozinho) |
| [Serpdroid_TWRP_remover.zip](Serpdroid_TWRP_remover.zip) | Remove o que o TWRP instalou |
| [SerpdroidOS_v7.apk](SerpdroidOS_v7.apk) | Versão anterior |

Recursos: SerpID com PIN, apps em páginas, categorias e pastas, câmera, Wi-Fi com QR Code, SerpDrive, SerpServer (hospeda um site na rede Wi-Fi, com estatísticas, alertas e bloqueio), SerpStore, calculadora, notas, painel de atalhos, notificações, apps recentes e modo desenvolvedor.

Instalar pelo computador, com a Depuração USB ligada:

```
adb install -r SerpdroidOS_v14.apk
```

O Clássico consulta o `update.json` deste repositório a cada 6 horas e ao desbloquear, e avisa quando há versão nova. Você escolhe se atualiza. Instalado pelo TWRP, ele instala sozinho depois do seu "Atualizar"; instalado como app comum, o Android pede um toque em **Instalar**. No Android 5.1 é preciso ter pelo menos a versão 10. O Plus ainda não tem atualização automática.

## Amizade Amigável

Abra em dois celulares no mesmo Wi-Fi e bata um no outro de leve: os dois apitam, vibram e a cobrinha passa de uma tela para a outra. Funciona entre o Clássico e o Plus. No Clássico, abra **Amizade** na lista de apps; no Plus, **Central > Amizade Amigável**. Os aparelhos só trocam um aviso de "bati agora" pela rede local.

## Privacidade

O Serpdroid não tem servidor próprio nem coleta dados: PIN, notas e arquivos ficam no aparelho. No Plus, o nome da cidade que você escolher para o clima é enviado ao [Open-Meteo](https://open-meteo.com). A SerpStore baixa os apps direto dos sites deles.

## Avisos

Projeto pessoal, sem garantia. A SerpStore instala apps de terceiros; no Android 5.1 o download pode falhar por causa de certificados antigos.
