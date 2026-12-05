# Anon Multistream

Estúdio para Windows x64 com transmissão e gravação horizontal e vertical, Multichat integrado, eventos, alertas, mixer de áudio e diagnóstico de saúde das lives.

Este repositório distribui o aplicativo. O desenvolvimento é mantido em repositório privado.

## Download estável

**[Baixar Anon Multistream para Windows x64](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.4/Anon-Multistream-0.6.4-Setup-x64.exe)** · versão **0.6.4** · aproximadamente **278 MB**.

[Notas da versão e arquivos](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.4) · [SHA-256](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/download/v0.6.4/SHA256SUMS-0.6.4.txt).

Baixe **Setup-x64.exe**. Os arquivos automáticos “Source code” não são o aplicativo.


## Versão de testes 0.6.5-beta.1

[Baixar e consultar a beta](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.5-beta.1): correções de login e troca de conta, link para iniciar autorização em outro navegador e prévia de configuração do teclado auxiliar. **O numérico ainda não executa ações nem bloqueia teclas no jogo.** Google/Kick ainda dependem de credenciais locais previamente configuradas. A 0.6.4 permanece estável.

## Instalar

1. Execute o instalador e siga as instruções.
2. Abra o Anon pelo atalho instalado.
3. Configure suas plataformas, cenas e dispositivos de áudio.

Requer Windows 10/11 x64 e Microsoft Edge WebView2 Runtime. O instalador oferece o runtime oficial quando necessário; essa etapa pode exigir internet. O instalador do Anon ainda não possui certificado de assinatura digital próprio.

Teste seus dispositivos e conexões antes da live.

## Atualizar preservando contas e cenas

Feche o Anon, faça um backup da pasta `data` e execute o novo instalador na mesma pasta da instalação existente. Seus dados são preservados; não é necessário importar novamente uma instalação que já foi migrada.

Quando o destino ainda não contém dados, uma instalação anterior registrada pode ser migrada automaticamente. Para migrar uma versão portátil antiga, marque a opção de importação no instalador e selecione a pasta antiga do aplicativo, que contém `server.js` e `data`. A origem não é alterada. Se o destino já tiver dados, eles recebem backup antes da substituição. Caches temporários são ignorados, com suporte a caminhos longos.

Credenciais protegidas pelo Windows podem exigir novo login em outro usuário ou computador. Mídias externas continuam dependendo dos caminhos originais.

## Novidades da 0.6.4

- Login Twitch no navegador com PKCE e conta conectada identificada.
- YouTube com seleção de sinal horizontal/vertical e importação local de credenciais Google.
- Kick com login no navegador e configuração local de credenciais.
- Destinos de mesma chave e formato reaproveitados, preservando qualidade e principal.
- Cancelamento de autorizações e diagnóstico de erros de login.
- [Termos de Uso](https://anonstudioofficial.github.io/Anon-Multistream-Downloads/termos.html) e [Política de Privacidade](https://anonstudioofficial.github.io/Anon-Multistream-Downloads/privacidade.html) publicados.

**Disponibilidade dos logins:** Twitch inclui um Client ID público. Google e Kick ainda requerem configuração avançada de credenciais locais; nenhum segredo acompanha o instalador. A liberação geral do login Google depende da configuração e verificação do projeto. Contas e cenas existentes são preservadas ao atualizar. Instagram, TikTok e Restream mantêm os métodos manuais.

Validação: 33 testes automatizados selecionados, compilação pública, bloqueio de flags experimentais antigas e instalador isolado com migração, backup, atualização e desinstalação preservando dados. O usuário validou Twitch, YouTube (horizontal/vertical) e Kick na instalação de testes; acesso universal para terceiros ainda não foi validado.

## Novidades da 0.6.3

- Modelos de alertas por evento: aparência, imagem/GIF, som, duração, teste e importação/exportação de pacotes. Logos e pacotes pessoais não acompanham o instalador.
- Controle de repetição de presentes e compartilhamentos, com fila e intervalos configuráveis.
- Áudio dos alertas agrupado por nome, com Pix separado e opção de reativar captura após desligar todas as fontes.
- Tipografia independente para Chat, Eventos e Chat overlay; personalização desligada por padrão.
- Cabeçalho adaptado ao vertical, textos centralizados, botão da live compacto e mais espaço para participantes do Discord.
- Correções de reinício dos distribuidores, chat do YouTube com cabeçalhos maiores e badge AO VIVO do Instagram.
- Canvases no painel, importação de cenas verticais legadas por dimensões e aplicação de áudio global sem reiniciar vídeo.
- Configurações preservadas nas atualizações. Quando o destino não possui dados, o instalador pode copiar automaticamente a instalação anterior detectada.

Compilação pública, bloqueio de flags experimentais antigas, testes de lógica e instalador isolado verificados. Os modelos de alerta ainda requerem conferência visual e de áudio no uso real. O JSON original do beta tester para Aitum não estava disponível; a compatibilidade foi implementada por dimensões. Benchmark da gameplay ainda não está implementado, sem garantia de impacto zero no FPS do jogo.

### Ajustes da 0.6.1

- Botão Gerenciar redundante removido; engrenagens e menu de três pontos preservados.
- Botão Fechar nas demais páginas de configurações.
- Selo Gravação local removido quando parado; indicador REC preservado.
- Rodapé sem tooltip e diagnóstico apenas pelo seu atalho.
- DeepFilterNet3, Adaptive e Audio Matrix retirados da interface pública e bloqueados, inclusive com flags antigas; sem artefatos neurais no instalador.

### Recursos consolidados da 0.6.0

- Consolida a RC3 e as correções validadas em uso.
- Mixers compactos, cores por canal, mute e escuta A/B; logo original preservada.
- Janelas respeitam o monitor de origem, inclusive vertical.
- Perfil de voz, Voice AI e Manual abrem caminhos separados. Gaming e Ambiente ruidoso usam RNNoise; Personalizado preserva seus ajustes.
- Anon Audio Recorder em **Configurações → Áudio → Avançado**. Recursos experimentais de áudio ficam restritos à cópia separada de testes.
- Comando local **salvar clipe** funciona com o jogo em foco. Ative o buffer e a opção de voz. O comando isolado “clipar” não é suportado pelo modelo. Reconhecimento local, sem envio da fala.
- Teste de destino individual em **Configurações → Transmissão → ⋮ → Testar somente este destino**. Trata-se de transmissão real; ao parar, a seleção normal retorna.
- Extras do painel começam desativados em instalações novas; preferências existentes são preservadas.
- 113 testes passaram; instalador validado com migração, backup, atualização e desinstalação preservando dados em ambiente isolado.

Para separar o jogo do restante do computador, use o áudio da fonte capturada no canal JOGO e evite capturar o mesmo som novamente pelo Áudio do PC. TTS e notificações têm envio e escuta independentes nas propriedades.

Gravações acompanham os 30 ou 60 FPS do motor; 120 FPS não foi adicionado. Redução de ruído pode deixar passar teclado e impactos durante a fala. O atraso da escuta local depende do dispositivo e do caminho de áudio. Melhorias dos filtros e compartilhamento de tela ficam para próximas revisões.

[Beta.19 anterior](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.0-beta.19) · [RC3 histórica](https://github.com/AnonStudioOfficial/Anon-Multistream-Downloads/releases/tag/v0.6.0-rc.3).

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

## Documentos oficiais e contato

[Site oficial](https://anonstudioofficial.github.io/Anon-Multistream-Downloads/) · [Termos de Uso](https://anonstudioofficial.github.io/Anon-Multistream-Downloads/termos.html) · [Privacidade](https://anonstudioofficial.github.io/Anon-Multistream-Downloads/privacidade.html)

Responsável: Qualidade Limitada — equipe Anon Studio. Contato: tugavb@outlook.com.
