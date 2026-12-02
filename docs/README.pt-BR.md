![<alt-text>](../UI.png)

[English](../README.md) | **Português (Brasil)**

# Como usar

1. Instale a extensão Tampermonkey no seu navegador.
2. Abra o userscript no [repositório do projeto](https://github.com/batatinhafcbatatinha-pixel/ForumPostDownloader/blob/main/dist/build.user.js), copie o conteúdo e adicione ao Tampermonkey.
3. Nas configurações do Tampermonkey, defina **Configuration Mode** como **Advanced**.
4. Defina **Download Mode** como **Browser API**.
5. Abra um tópico acompanhado no seu fórum e aguarde enquanto o script varre todas as páginas. Quando a varredura terminar, as opções de download aparecerão.

# Opção de servidor de arquivos

A opção de servidor de arquivos evita que o script baixe arquivos que já existem no seu computador.

O comportamento depende da configuração **Sort within Thread**:

- **Sort by Date:** O script verifica todos os arquivos do tópico. Arquivos existentes são ignorados e os que não estão no seu computador são baixados. Se o script encontrar 20 arquivos duplicados, ele pula o tópico atual e passa para o próximo.
- **Sort by Reaction Score:** O script também verifica quais arquivos já existem, mas não pula o tópico ao encontrar duplicados. Ele tenta processar todos os arquivos do tópico.

## Configurando o servidor de arquivos

1. Clone ou baixe `media_sync_server.py`.
2. Abra um terminal e execute o script com a pasta onde o seu navegador salva os arquivos baixados. Por exemplo:

   ```powershell
   python media_sync_server.py --root "C:\Users\user\Downloads\"
   ```

3. Mantenha o servidor em execução antes de começar a baixar para ativar o filtro de duplicados. Se o servidor não estiver disponível, os downloads continuam sem verificar o índice local de arquivos.

## Observações

- Este script funciona com o SimpCity e o SocialMediaGirls.
- Se você mudar um filtro, clique no botão de download novamente para reiniciar o processo. O script passará a usar os filtros atualizados.
