# Anon Multistream

Estúdio para Windows x64 com transmissão e gravação horizontal e vertical, Multichat integrado, eventos, alertas, mixer de áudio e diagnóstico de saúde das lives.

Este repositório distribui o aplicativo. O desenvolvimento é mantido em repositório privado.

## Download

**[Baixar o instalador do Anon Multistream para Windows x64](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.0-beta.17/Anon-Multistream-0.6.0-beta.17-Setup-x64.exe)** · versão **0.6.0-beta.17** · aproximadamente **237 MB**.

[Notas da versão e arquivos](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.0-beta.17) · [SHA-256 do instalador](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.0-beta.17/SHA256SUMS-beta17.txt).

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

## Novidades da beta.17

- Menu rápido Xbox reorganizado com ícones, separadores e as ações de captura e áudio.
- Configurações de Áudio com abas Canais, Dispositivos globais e Avançado no padrão visual roxo.
- Temperatura de CPU/GPU e utilização do motor GPU de codificação no rodapé e no relatório, quando disponíveis.
- Leitura direta opcional da temperatura de CPUs compatíveis, incluindo Ryzen.
- Mantidas as correções de importação de dados e de contraste do instalador da beta.16.

### Temperatura da CPU

Abra **Configurações → Saúde das lives → Temperatura da CPU → Configurar sensores**. Instale o componente opcional **PawnIO 2.2.0** e clique em **Ativar leitura**, confirmando as solicitações do Windows.

A leitura usa **Libre Hardware Monitor 0.9.6** em um processo isolado. O Anon continua com privilégios normais. O driver não é instalado automaticamente; é necessário ativar o leitor novamente ao reabrir o Anon. Sensores sem suporte ou sem leitura válida aparecem como **N/D**, nunca como zero.

“Enc Anon” indica o uso do motor identificado pelo driver como VideoEncode do processo nativo; não mede watts nem inclui o jogo ou FFmpeg. Quando o driver só expõe vídeo combinado, esse dado não é apresentado como encoder exclusivo.

## Xbox Remote Play experimental

Adicione uma fonte Xbox para conectar seu console, jogar em uma janela separada e usar imagem e áudio nas cenas. O áudio pode ser direcionado a um canal do mixer. O modo Automático é recomendado; a janela de qualidade recebida mostra resolução, FPS, bitrate, perdas e decodificação quando disponíveis.

Esta integração não é oficial Microsoft. A qualidade depende do console e da rede; o acesso fora da rede local depende das condições da conexão.

## Gravação local

O botão **Gravar** permite gravar horizontal, vertical ou ambos em arquivos MKV separados, sem iniciar uma live. Em **Configurações → Gravação**, escolha pasta, nome, encoder, qualidade e canais de áudio. Os modos disponíveis dependem do encoder.

## Privacidade

O instalador não contém contas, chaves, cookies ou cenas pessoais. Após o uso, a pasta `data` contém informações privadas: compartilhe o instalador original, nunca sua pasta de uso.

## Reportar problemas

Abra uma Issue com a versão, os passos para reproduzir e o comportamento esperado. Não envie credenciais, cookies, chaves de transmissão, URLs pareadas nem sua pasta de dados.
