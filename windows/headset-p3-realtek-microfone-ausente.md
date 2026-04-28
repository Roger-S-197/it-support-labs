# Headset P3 com áudio funcionando, mas microfone ausente no Windows 11

## Cenário

Um headset P3 foi conectado em um notebook com Windows 11. O áudio de saída funcionava normalmente, porém o microfone não aparecia em **Sistema > Som > Entrada**.

O problema inicial indicava que o headset era reconhecido apenas como dispositivo de saída, sem habilitar o microfone integrado.

## Sintoma

- Áudio do headset funcionando normalmente.
- Microfone ausente nas opções de entrada do Windows.
- Nenhum microfone adicional aparecia em **Sistema > Som > Entrada**.
- O microfone também não era listado corretamente para seleção em aplicativos.

## Ambiente

- Sistema operacional: Windows 11
- Headset: Havit Gamenote HV-H2232d
- Tipo de conexão: P3 / combo
- Áudio do notebook: Realtek
- Interface analisada: Configurações de Som do Windows e inicialização de aplicativos

## Hipóteses consideradas

- Headset com defeito.
- Entrada P3/combo não identificando corretamente o microfone.
- Microfone desabilitado no Windows.
- Permissão de microfone bloqueada.
- Driver ou serviço de áudio Realtek inativo.
- Necessidade de driver específico do fabricante do headset.

## Verificações realizadas

Foram realizadas as seguintes verificações:

- Conferência em **Sistema > Som > Entrada**.
- Verificação do painel clássico de som via `mmsys.cpl`.
- Checagem de dispositivos desabilitados ou desconectados.
- Revisão das permissões de microfone no Windows.
- Verificação dos aplicativos configurados para iniciar com o Windows.
- Análise do serviço **Realtek HD Audio Universal Service**.

## Causa identificada

O **Realtek HD Audio Universal Service** estava desativado na inicialização do Windows.

Sem esse serviço ativo, o notebook não exibia a opção correta para identificar o dispositivo conectado como **headset com microfone**. Como resultado, o Windows reconhecia o áudio de saída, mas não habilitava o microfone do headset.

## Solução aplicada

O serviço **Realtek HD Audio Universal Service** foi reativado na inicialização do Windows.

Após isso, o headset foi reconectado e o sistema exibiu a opção para selecionar o dispositivo como **headset com microfone**. Depois dessa seleção, o microfone passou a aparecer corretamente nas opções de entrada do Windows.

## Ajustes finais

Após o reconhecimento do microfone, foram ajustados os níveis de entrada para melhorar a captação:

- Volume de entrada: 85%
- Ganho / Boost: +20 dB
- Formato sugerido: 16 bit, 48000 Hz

O volume em 100% gerava captação excessiva de ruídos externos, por isso foi mantido em 85%.

## Resultado

O microfone passou a ser reconhecido pelo Windows e foi validado por teste de gravação.

O problema foi resolvido sem necessidade de instalar driver específico da Havit, pois a causa estava relacionada à detecção do conector P3 pelo serviço de áudio da Realtek.

## Aprendizado

Em notebooks com entrada P3/combo, o funcionamento correto do microfone pode depender do serviço de áudio do fabricante, como Realtek, Waves ou MaxxAudio.

Nem sempre o problema está no headset ou no driver do fabricante do fone. Em alguns casos, o serviço de áudio do notebook é responsável por identificar se o dispositivo conectado é apenas um fone de ouvido ou um headset com microfone.

## Resumo técnico

Headset P3 com áudio funcional, porém microfone ausente no Windows 11. Após validação nas configurações de som, painel `mmsys.cpl`, permissões e inicialização de aplicativos, foi identificado que o serviço Realtek HD Audio Universal Service estava desativado. O serviço foi reativado, o headset reconectado e selecionado como headset com microfone. O microfone foi reconhecido e validado por teste de gravação.
