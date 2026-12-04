# Avisos de atualização no Discord

O workflow `.github/workflows/discord-release.yml` publica avisos após uma release pública ser publicada. Não anuncia pushes ou conteúdo do repositório privado.

Configure, em Settings → Secrets and variables → Actions deste repositório, os secrets:

- `DISCORD_MULTISTREAM_WEBHOOK`: webhook restrito ao canal Multistream.
- `DISCORD_MULTICHAT_WEBHOOK`: webhook restrito ao canal Multichat.

Crie os webhooks em cada canal do Discord com uma conta autorizada. Guarde as URLs apenas nos secrets; não as coloque em commits, issues ou mensagens. Sem um secret configurado, o respectivo canal não recebe mensagens.

Os avisos não mencionam `@everyone`. O texto de Multichat deixa claro que a versão é do componente integrado ao Multistream. Versões independentes do Multichat precisam de seu próprio fluxo de release.

A publicação da 0.6.3 ocorreu antes da inclusão deste workflow. Os avisos iniciais foram publicados manualmente nos dois canais. Os dois webhooks e secrets foram configurados em 04/12/2026. Nas próximas releases, o workflow confirma servidor e canal antes de publicar. O botão Run workflow apenas verifica as integrações, sem enviar mensagens.
