<p align="center">
  <img src="docs/emberlauncher/icone-512.png" width="88" alt="Símbolo laranja do EmberLauncher com um detalhe lilás sobre fundo escuro.">
</p>

<h1 align="center">EmberLauncher</h1>

<p align="center">Organize seus apps em gavetas e pastas e personalize a tela inicial do Android com o launcher da DKLabs.</p>

<p align="center"><strong>2.2.0 Pé de Moleque</strong> · Android 8.0 ou superior</p>

![A marca EmberLauncher ao lado de duas telas do app com gavetas, relógio e widgets.](docs/emberlauncher/arte-destaque-1024x500.png)

## O que você pode fazer

- **Organizar apps em gavetas e pastas.** Reordene as gavetas, redimensione os cartões e arraste um app sobre outro para criar uma pasta que abre na própria gaveta.
- **Encontrar apps e pastas.** Pesquise pelo nome ou use o índice alfabético para percorrer os apps instalados.
- **Personalizar a tela de widgets.** Escolha imagens e cores para os blocos do relógio, confira a recomendação de contraste e adicione widgets compatíveis.
- **Mudar a aparência.** Defina as cores das gavetas e use pacotes de ícones compatíveis instalados no aparelho.
- **Salvar sua organização.** Exporte um backup em JSON para restaurar pastas, favoritos, ordem das gavetas, tamanho dos cartões e preferências de aparência.

## Capturas de tela

<p align="center">
  <img src="docs/emberlauncher/01-gavetas.png" width="224" alt="Tela do EmberLauncher com os apps em gavetas coloridas, um índice alfabético e uma barra de busca.">
  <img src="docs/emberlauncher/02-pastas.png" width="224" alt="Pasta aberta dentro da gaveta, com os aplicativos agrupados e o nome da pasta em destaque.">
  <img src="docs/emberlauncher/03-widgets.png" width="224" alt="Tela de widgets do EmberLauncher, com relógio em dois painéis e botão para abrir a tela inicial.">
</p>

<p align="center">
  <img src="docs/emberlauncher/04-busca.png" width="224" alt="Resultados de busca do EmberLauncher com uma pasta encontrada pelo nome.">
  <img src="docs/emberlauncher/05-backup.png" width="224" alt="Menu de backup com as opções de salvar e restaurar a organização das gavetas e dos cartões.">
</p>

## Primeiros passos

A versão 2.2.0 foi preparada para o Google Play. Se você recebeu um convite para participar do teste interno, use o link de adesão para instalar o app.

1. Abra o EmberLauncher e deslize o bloco inferior da tela de widgets para cima.
2. Abra **Sistema → Configurações → Tela inicial padrão** e selecione **EmberLauncher**.
3. Em **Todos os apps**, toque em um cartão para abrir o app. Segure e solte para ver o menu de ações. Os atalhos desse menu dependem dos apps instalados e ficam disponíveis quando o EmberLauncher é a tela inicial padrão.
4. Arraste um cartão sobre outro para criar uma pasta. Você pode encontrá-la pela busca e usar **Desfazer** após mover um app.
5. Em **Sistema → Configurações → Backup da organização**, salve um arquivo JSON. Para recuperar suas configurações, escolha **Restaurar backup**, selecione o arquivo e confirme a restauração.

Se você usa o APK de desenvolvimento e vai migrar para a versão do Google Play, exporte o JSON para Downloads antes de desinstalar o APK. A assinatura é diferente. Após a instalação pelo Google Play, restaure o backup e configure novamente as imagens e os widgets no aparelho.

## Sobre a versão 2.2.0

| Campo | Detalhe |
| --- | --- |
| Versão | 2.2.0 Pé de Moleque |
| Código de versão | 9 |
| Pacote Android | `com.dklabs.emberlauncher` |
| Android mínimo | Android 8.0 (API 26) |
| Android alvo | Android 16 (API 36) |
| Ficha do Google Play | Português (Brasil) · Personalização |

O kit de publicação fornece o Android App Bundle (AAB) assinado para envio ao Play Console, os textos e artes da ficha e o roteiro de teste. Na faixa de teste interno, confira a abertura de apps, a criação de pastas, a busca e o fluxo de backup e restauração.

## Privacidade

O EmberLauncher funciona sem conta, anúncios ou ferramentas de análise de uso. As preferências e a organização ficam no aparelho. Ao acionar a busca na web, o texto pesquisado segue para o Google por meio do navegador. A política completa também está disponível no app em **Sistema → Configurações → Sobre → Política de privacidade**. [Leia a política de privacidade](docs/privacidade.md).

## Inspiração, licença e suporte

A interface tem como referência o [Lumen OS 2](https://github.com/dosty340-max/lumen-os-2).

Este repositório contém a licença [Apache 2.0](LICENSE). Para dúvidas e suporte, fale com a DKLabs pelo e-mail <ember@dksocial.space>.
