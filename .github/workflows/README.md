IGaming Notificações - Projeto Android de Simulação

Conteúdo:
- Projeto Android mínimo com uma Activity que exibe campos para Nome, Valor, Status, Descrição e um botão para gerar notificações do sistema (simuladas).
- Workflow GitHub Actions incluído em .github/workflows/build-apk.yml que instala Gradle via apt e compila o APK (assembleDebug).

Como usar (pelo celular - upload dos arquivos no GitHub):
1. Crie um repositório no GitHub e faça upload de todos os arquivos e pastas deste projeto (não envie apenas o zip).
2. Confirme que o arquivo .github/workflows/build-apk.yml está presente.
3. Na aba Actions do repositório, selecione "Build Android APK (Debug)" e clique em "Run workflow".
4. Quando o build terminar com sucesso, faça download do artifact "app-debug-apk" e instale no seu celular.

Observações:
- O workflow usa 'gradle' instalado pelo apt (pode demorar). Se o workflow falhar, envie os logs aqui que eu ajudo a corrigir.
- Este app é apenas para SIMULAÇÃO. Sempre mantém a marca "SIMULAÇÃO – NÃO É PAGAMENTO REAL" visível.
