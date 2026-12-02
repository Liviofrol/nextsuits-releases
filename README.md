# TriaJus: instaladores

Este repositório guarda só os instaladores do aplicativo da TriaJus para Windows e macOS, publicados automaticamente pelo CI. O código-fonte não está aqui.

**Última versão:** https://github.com/Liviofrol/triajus-releases/releases/latest

- **Windows (10 e 11, 64 bits):** baixe `TriaJus-Setup-<versão>.exe`.
- **macOS (Apple Silicon e Intel):** baixe `TriaJus-<versão>-universal.dmg`.

Não é preciso baixar os outros arquivos. O `.blockmap`, o `latest.yml` e o `.zip` são usados nas atualizações. Os dois arquivos "Source code" são criados automaticamente pelo GitHub em toda versão e não contêm o aplicativo.

## Por que o computador diz que o aplicativo não é reconhecido

Os instaladores da TriaJus não têm assinatura de código, nem da Microsoft (Azure) nem da Apple. Sem ela, o Windows e o macOS não reconhecem quem publicou o aplicativo e mostram um aviso ao baixar, instalar ou abrir pela primeira vez. O aviso não quer dizer que o sistema achou vírus, só que não identificou o autor. Ainda não compramos essas licenças porque as versões para Windows e macOS são gratuitas, e cada licença custa cerca de US$ 100 por ano. Essa assinatura não tem relação com o seu certificado digital A1, que continua necessário para entrar no Jus.br. Baixe o instalador só da página de versões deste repositório e siga os passos do seu sistema para passar pelo aviso.

## Windows

1. Se o navegador avisar que o arquivo não é baixado com frequência, escolha manter o arquivo. No Edge, clique em "..." ao lado do download e depois em "Manter", "Mostrar mais" e "Manter mesmo assim".
2. Abra o arquivo baixado. O Windows mostra "O Windows protegeu o computador". Clique em "Mais informações", que mostra "Editor desconhecido", e depois em "Executar assim mesmo".
3. A instalação é de um clique, só para o seu usuário, sem pedir senha de administrador.
4. As próximas versões são instaladas automaticamente pelo próprio aplicativo.

## macOS

1. Abra o arquivo baixado e arraste o aplicativo para a pasta Aplicativos.
2. Abra o aplicativo. Na primeira vez, o macOS avisa que não pôde verificar o aplicativo e não o abre. Feche o aviso sem mover o aplicativo para o Lixo.
3. Vá em Ajustes do Sistema > Privacidade e Segurança, role até o fim, clique em "Abrir Mesmo Assim" ao lado do nome do aplicativo e confirme com a sua senha. Até o macOS 14 (Sonoma), basta clicar no aplicativo com o botão direito (ou Control + clique) e escolher "Abrir".
4. No macOS, as atualizações ainda não são automáticas: para atualizar, baixe e instale a versão mais recente da mesma forma.

Ainda não há versão para Linux.

## English

Installers for the TriaJus desktop app, published by CI. No source code here. Windows: `TriaJus-Setup-<version>.exe`. macOS: `TriaJus-<version>-universal.dmg`. Both are unsigned (no Microsoft or Apple code-signing license yet, since the app is free), so Windows and macOS warn on first launch. Follow the steps above. The "Source code" archives on each release are GitHub's automatic snapshot of this README-only repo, not the app.
