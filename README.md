<p align="center"><img src="icone.png" width="96" alt="Ícone do Serpdroid OS"></p>

# Serpdroid OS

Tela inicial (launcher) leve para Android, feita por Antônio Ângelo para o Galaxy J1 Mini (Android 5.1).
Não substitui o sistema do celular.

## Downloads

| Arquivo | Para que serve |
|---|---|
| [SerpdroidOS_v8.apk](SerpdroidOS_v8.apk) | Versão atual, instalação normal |
| [Serpdroid_v8_TWRP.zip](Serpdroid_v8_TWRP.zip) | Versão atual pelo TWRP (necessário para as miniaturas dos apps recentes) |
| [Serpdroid_TWRP_remover.zip](Serpdroid_TWRP_remover.zip) | Remove o que o TWRP instalou |
| [SerpdroidOS_v7.apk](SerpdroidOS_v7.apk) | Versão anterior |

## Recursos

- SerpID com PIN, apps em páginas, categorias e pastas
- Câmera, Wi-Fi com QR Code, SerpDrive, SerpStore, calculadora e notas
- Painel de atalhos, notificações e tela de apps recentes
- Modo desenvolvedor com prompt de comando

## Instalar

Pelo computador, com a Depuração USB ligada:

```
adb install -r SerpdroidOS_v8.apk
```

## Atualizações

A partir da versão 8, o app consulta o `update.json` deste repositório e avisa quando há versão nova.
Isso só funciona com o repositório **público**.

## Avisos

Projeto pessoal, sem garantia. A SerpStore baixa apps de terceiros; no Android 5.1 o download pode falhar por causa de certificados antigos.
