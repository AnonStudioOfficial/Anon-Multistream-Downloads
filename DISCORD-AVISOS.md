# Avisos de atualização no Discord

Este repositório publica avisos **somente no canal anon-multistream**. Uma release do Multistream não deve anunciar uma nova versão do aplicativo Multichat separado.

O workflow `.github/workflows/discord-release.yml` roda após uma release pública ser publicada e usa apenas o secret `DISCORD_MULTISTREAM_WEBHOOK`. Antes de postar, confirma o servidor e o canal autorizados. O botão Run workflow faz somente a verificação da integração, sem publicar mensagens.

O aplicativo Multichat separado precisa receber as alterações adaptadas no próprio projeto, ter sua própria versão/instalador e um workflow no repositório dele, conectado exclusivamente ao canal anon-multichat. O webhook e o secret de Multichat não são usados pelo workflow deste repositório.

Os avisos não mencionam `@everyone`. URLs de webhook ficam somente nos secrets, nunca em commits, issues ou mensagens.

Os avisos iniciais da 0.6.3 foram publicados manualmente nos dois canais antes desta correção de escopo. As próximas releases deste repositório serão anunciadas apenas no Multistream.
