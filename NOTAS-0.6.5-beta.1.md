# Anon Multistream 0.6.5-beta.1

Versão de testes. A versão estável permanece 0.6.4.

## Conexões
- Removida a alternativa de código de dispositivo da interface Twitch; mantido login no navegador e servidor/chave.
- Botão Trocar conta separado da seleção do sinal YouTube. Google solicita seleção de conta.
- Entrar em outro navegador gera um link novo antes da autorização, preservando o vínculo de segurança no navegador escolhido.
- A troca aguarda uma nova autorização, sem reutilizar a conta antiga por engano.
- Removidos os formulários técnicos de credenciais da tela de transmissão. Google/Kick continuam dependendo de credenciais locais previamente configuradas; onboarding geral dessas plataformas não está resolvido nesta beta. Nenhum segredo é distribuído.
- Ícone do campo Plataforma corrigido.

## Teclado auxiliar — somente preparação
- Nova aba em Configurações > Controles > Teclado auxiliar para identificar o dispositivo USB, aprender teclas e salvar vínculos de cena, fonte e mute.
- Não executa ações automaticamente e não bloqueia teclas no jogo. Não é um Stream Deck funcional durante gameplay nesta versão.
- Não instala drivers nem hooks globais. Identificação somente enquanto a tela está visível.

## Preservação e testes
- Pacote derivado da distribuição pública 0.6.4, sem dados pessoais ou credenciais. Logo original mantida. Recursos experimentais de áudio continuam bloqueados.
- Sintaxe JavaScript, testes de troca de conta/navegador, testes de perfis de teclado e compilação pública validados. Login real em outro navegador e captura exclusiva do numérico durante gameplay ainda precisam de validação.
- Atualizações na mesma pasta preservam os dados existentes; migração entre pastas mantém o mecanismo anterior.
