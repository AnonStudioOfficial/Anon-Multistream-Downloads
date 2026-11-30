# Anon Multistream

Estúdio para Windows x64 com transmissão e gravação horizontal e vertical, Multichat integrado, eventos, alertas, mixer de áudio e diagnóstico de saúde das lives.

Este repositório distribui o aplicativo. O desenvolvimento é mantido em repositório privado.

## Candidata RC3 para testes

**[Baixar Anon Studio Audio RC3 para Windows x64](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.0-rc.3/Anon-Multistream-0.6.0-rc.3-Setup-x64.exe)** · aproximadamente **249 MB**.

[Notas e limitações da RC3](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.0-rc.3) · [SHA-256](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.0-rc.3/SHA256SUMS-rc3.txt).

Esta candidata inclui o **Anon Audio Recorder** em Configurações → Áudio → Avançado, ajustes na renovação da Twitch, logo original, navegação dos participantes do Discord e indicação de vídeo combinado quando o driver não separa o encoder. Ainda não é uma atualização estável: o instalador usa pasta e atalho próprios e preserva a beta.19. Feche outras versões antes de testar; importar dados é opcional e cria backup.

Para evitar áudio de jogo duplicado, mantenha apenas uma captura. Com **Áudio do PC** ativo, desligue **Capturar áudio** na fonte do jogo. O envio continua pelo mixer do Anon. Escuta pós-mixer do jogo em saída isolada ainda não está implementada. Estalos do dispositivo físico e aparência do widget real continuam em validação.

## Download estável

**[Baixar o instalador do Anon Multistream para Windows x64](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.0-beta.19/Anon-Multistream-0.6.0-beta.19-Setup-x64.exe)** · versão **0.6.0-beta.19** · aproximadamente **237 MB**.

[Notas da versão e arquivos](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.0-beta.19) · [SHA-256 do instalador](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.0-beta.19/SHA256SUMS-beta19.txt).

Baixe o arquivo **Setup-x64.exe**. Os arquivos automáticos “Source code” não são o aplicativo.

## Instalar

1. Execute o instalador e siga as instruções.
2. Abra o Anon pelo atalho instalado.
3. Configure suas plataformas, cenas e dispositivos de áudio.

Requer Windows 10/11 x64 e Microsoft Edge WebView2 Runtime. O instalador oferece o runtime oficial quando necessário; essa etapa pode exigir internet. O instalador do Anon ainda não possui certificado de assinatura digital próprio.

Esta é uma versão **Beta**: teste vídeo, áudio e conexões antes da live.

## Atualizar preservando contas e cenas

Feche o Anon, faça um backup da pasta `data` e execute o novo instalador na mesma pasta da instalação existente. Seus dados são preservados; não é necessário importar novamente uma instalação que já foi migrada.

Para migrar uma versão portátil antiga, marque a opção de importação no instalador e selecione a pasta antiga do aplicativo, que contém `server.js` e `data`. A origem não é alterada. Se o destino já tiver dados, eles recebem backup antes da substituição. Caches temporários são ignorados, com suporte a caminhos longos.

Credenciais protegidas pelo Windows podem exigir novo login em outro usuário ou computador. Mídias externas continuam dependendo dos caminhos originais.

## Novidades da beta.19

- Menus e janelas de opções mais compactos, com proporções e espaçamentos uniformes.
- Logo de fundo do chat removida; menu Xbox padronizado.
- Cabeçalho unificado e novas telas de saúde das lives e opções auxiliares.
- Extras Discord, Xbox, Likes, Views, Gravar e Clipar começam ocultos em instalações novas; ative em **Painéis**.
- Eventos Anon e métricas de hardware também são opcionais. O rodapé básico mantém saúde, tempo de live, FPS e taxa de envio.
- Preferências já salvas são preservadas.
- Menos recálculos de layout no rodapé, sem interromper as leituras.
- 968 verificações direcionadas da revisão passaram; migração com backup e preservação dos dados mantidas.

A Audio Matrix/Fase 9 permanece em avaliação separada e não está incluída neste instalador.

### Temperatura da CPU

Abra **Configurações → Saúde das lives → Temperatura da CPU → Configurar sensores**. Instale o componente opcional **PawnIO 2.2.0** e clique em **Ativar leitura**, confirmando as solicitações do Windows.

A leitura usa **Libre Hardware Monitor 0.9.6** em um processo isolado. O Anon continua com privilégios normais. O driver não é instalado automaticamente. A preferência fica salva em **Painéis → Métricas → Temperatura da CPU**: quando habilitada e com o PawnIO instalado, a leitura volta ao abrir o Anon. O Windows ainda pode pedir autorização. Sensores sem suporte ou sem leitura válida aparecem como **N/D**, nunca como zero.

“Enc Anon” indica o uso do motor identificado pelo driver como VideoEncode do processo nativo; não mede watts nem inclui o jogo ou FFmpeg. Quando o driver só expõe vídeo combinado, esse dado não é apresentado como encoder exclusivo.

## Xbox Remote Play experimental

Ative o botão Xbox em **Painéis** para conectar seu console, jogar em uma janela separada e usar imagem e áudio nas cenas. O áudio pode ser direcionado a um canal do mixer. O modo Automático é recomendado; a janela de qualidade recebida mostra resolução, FPS, bitrate, perdas e decodificação quando disponíveis.

Esta integração não é oficial Microsoft. A qualidade depende do console e da rede; o acesso fora da rede local depende das condições da conexão.

## Gravação local

Ative **Gravar** em **Painéis** para exibir o botão. Ele permite gravar horizontal, vertical ou ambos em arquivos MKV separados, sem iniciar uma live. Em **Configurações → Gravação**, escolha pasta, nome, encoder, qualidade e canais de áudio. Os modos disponíveis dependem do encoder.

## Privacidade

O instalador não contém contas, chaves, cookies ou cenas pessoais. Após o uso, a pasta `data` contém informações privadas: compartilhe o instalador original, nunca sua pasta de uso.

## Reportar problemas

Abra uma Issue com a versão, os passos para reproduzir e o comportamento esperado. Não envie credenciais, cookies, chaves de transmissão, URLs pareadas nem sua pasta de dados.
