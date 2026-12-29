# Como o DeepSeek V4.1 Flash 1412 me ajudou a rodar Age of Empires IV a 120 FPS no Mac

*De 37 FPS ao limite da tela ao remover um gargalo de CPU, não de placa de vídeo.*

## TL;DR

- **O problema:** *Age of Empires IV: Anniversary Edition* não tem versão nativa para Mac. Em um MacBook Pro com M3 Max, o jogo rodava via Wine, D3DMetal e Rosetta a 36-38 FPS, enquanto a GPU precisava de apenas cerca de 8 ms por quadro. A proteção de código Arxan/Aegis gerava milhares de exceções deliberadas de instrução inválida (traps) por segundo, e o Rosetta tratava cada uma lentamente. O jogo também exigia o cliente Windows do Steam.
- **A correção:** Com o DeepSeek V4.1 Flash 1412 como parceiro de análise e programação, reconstruí o código protegido em texto legível, desativei o runtime do Aegis e removi a dependência do Steam na inicialização.
- **O resultado:** A escaramuça 1 contra 1 testada rodou a 120 FPS, o limite da tela. O carregamento da partida caiu de 95-163 segundos para 15 segundos. A grande batalha de Agincourt rodou a 85-95 FPS e ficou limitada pela energia do notebook, não pelo antigo gargalo de CPU.
- **O escopo:** Uma cópia local própria, um único Mac com M3 Max, jogo offline, a 1352x845 no preset High. Este é um experimento local, não um port para Mac com suporte.

## Ferramentas usadas

| Área | Ferramentas |
|---|---|
| Análise e programação | DeepSeek V4.1 Flash 1412 |
| Mac e runtime | MacBook Pro de 14 polegadas com M3 Max, 36 GB de RAM, macOS 27.3; Wine 11.0; Apple D3DMetal 4.0 beta 4; Rosetta |
| Medição de desempenho | `metalperftrace`; Instruments (`xctrace`); pequenos programas em C que leem clock da GPU, consumo, velocidade das ventoinhas e temperatura |
| Análise de binário | Ghidra; Python com Capstone; dumps de runtime (`run7` e `d_run3`); logs do Wine e do jogo |
| Jogabilidade | `edge.exe`, um pequeno auxiliar do Windows para rolagem nas bordas |

Configuração do teste: janela de 1352x845, sem escala Retina, qualidade High, escala de 100% e V-sync ligado, salvo indicação em contrário. Versão do jogo: 17.1.12465.0.

## O problema

Dois problemas separados impediam o jogo de chegar a 120 FPS.

O primeiro era de desempenho. Uma escaramuça já estabelecida rodava a 35-38 FPS, ou cerca de 27 ms por quadro. A GPU concluía seu trabalho em cerca de 8 ms. A thread principal ficava bloqueada 53% do tempo, principalmente esperando a única thread de exceções do Rosetta tratar traps deliberados de instrução inválida. Em uma gravação que deixava o jogo mais lento, a thread principal gerava cerca de 8.500 traps por segundo, e uma segunda thread de proteção gerava cerca de 6.800. Cada trap custava 22-29 microssegundos através do Wine e do Rosetta.

| Medição no jogo sem modificações | Resultado |
|---|---|
| Taxa de quadros na escaramuça | 35-38 FPS |
| Tempo de GPU por quadro | cerca de 8 ms |
| Thread principal bloqueada | 53% |
| Traps por segundo | cerca de 8.500 na principal, 6.800 na thread de proteção (durante a gravação) |
| Custo por trap com Wine e Rosetta | 22-29 microssegundos |
| Páginas de código criptografadas no arquivo | 9.973 de 22.571 (44%) |

Isto não era um problema de AVX2: apenas cerca de 1 em cada 4.000 instruções legíveis a usava. A GPU tinha folga. Versões do Metal, V-sync e ajustes do Rosetta não trouxeram ganho relevante, e o Wine acrescentava apenas 1-3 microssegundos por trap. O código embaralhado, as páginas que se automodificam e os corpos de função criptografados apontavam para a proteção Arxan/Aegis.

O segundo problema era de acesso. O wrapper iniciava o jogo pelo cliente Windows do Steam, que o jogo exigia. A rolagem nas bordas também precisou de correção, porque o ponteiro podia sair da janela do jogo.

## Passos da correção

O DeepSeek V4.1 Flash 1412 foi o parceiro de análise e programação do início ao fim. Ele ajudou a ler desmontagens e dumps de memória, escrever e depurar ferramentas em Python e C, testar hipóteses contra logs de runtime e rastrear o crash final na inicialização. Eu forneci a cópia do jogo que possuo, as medições e as decisões finais de seguir ou não. Toda mudança precisava passar por um teste real de inicialização.

1. **Meça primeiro e descarte causas falsas.** Confirme o tempo por quadro, o tempo de GPU, a contagem de traps, a taxa de falhas de página e o uso de memória pelo Rosetta. Verifique o uso de AVX2 e as configurações gráficas. Isso manteve o trabalho focado na thread principal e no código de proteção.

2. **Remova o Steam do caminho de inicialização.** Removi a dependência do cliente Windows do Steam na minha própria cópia offline, mantendo meu perfil, meus saves e o build ID do branch público (`27519645`).

3. **Mapeie as duas camadas do Aegis.** A primeira camada tinha 175.772 locais de trap em `.text`, cada um com uma instrução inválida no lugar do código real. Um manipulador de exceções vetorizado decodificava a instrução original a partir dos metadados e a executava em passo único. A segunda camada tinha 175 corpos de função criptografados. Um despachante descriptografava cada corpo para um buffer a cada chamada, executava-o e gerava um trap na saída. O runtime também iniciava uma thread de trabalho/watchdog e fazia verificações de atividade.

   *Ajuda do DeepSeek:* ele ajudou a transformar os dumps, a desmontagem e os logs neste modelo de funcionamento da proteção.

4. **Reconstrua `.text` offline.** Use os metadados do `run7` e o dump de runtime `d_run3`. Decodifique todos os 175.772 registros de trap em instruções x86-64 válidas e grave-as sobre os locais de trap. Descriptografe todos os 175 corpos de função no próprio lugar. A validação encontrou zero locais de registro inválidos. Dezoito entradas `.pdata` restantes eram dados e tabelas RVA, não funções. O resultado é código comum, que não precisa de manipulador de trap.

   *Ajuda do DeepSeek:* ele ajudou a escrever e iterar os scripts de reconstrução e validação.

5. **Desative o runtime do Aegis.** Modifique os sete pontos de entrada dos inicializadores estáticos para um único `ret` (`0xC3`). O manipulador de exceções do Aegis nunca é registrado, a thread watchdog nunca inicia e o runtime nunca modifica o código.

   A primeira build ainda travava com `RIP = 0` e `RSP = 0`. A causa era um auxiliar protegido da CRT em `0x409bf9f`. Ele chamava `0x3f5f384`, que verificava se o handle da thread watchdog em `0x7cd1188` estava ativo com `WaitForSingleObject(handle, 0)`. Sem o watchdog, a verificação falhava e um stub de fail-fast zerava o ponteiro de pilha e saltava para o endereço zero. A correção foi um único patch de três bytes em `0x3f5f384`:

   ```asm
   xor eax, eax    ; 33 C0
   ret             ; C3
   ```

   Uma proteção não relacionada, baseada em hash para chamadas de sistema, permaneceu no lugar porque os próprios wrappers de chamadas de sistema do jogo a utilizam.

   *Ajuda do DeepSeek:* ele ajudou a rastrear esse crash desde o stub de fail-fast até a verificação de atividade do watchdog e a confirmar o patch mínimo.

6. **Restaure a rolagem nas bordas e verifique o caminho completo.** Execute `edge.exe` ao lado do jogo. Cerca de 60 vezes por segundo, quando o jogo está em primeiro plano, nenhum botão do mouse está pressionado e o ponteiro está a até 32 pontos fora da janela, ele envia ao jogo o pixel mais próximo da borda. Ele nunca move o ponteiro real nem altera os arquivos do jogo. Verifique a inicialização, o menu principal e *The Battle of Tinchebray* em uma partida normal. O `warnings.log` não pode mostrar trap nem crash anti-tamper.

### Resultado

| Medição | Sem modificações | Depois da correção |
|---|---|---|
| Escaramuça pequena | 36-38 FPS | 120 FPS (limite da tela) |
| Carregamento dessa partida | 95-163 segundos | 15 segundos |
| Falhas de página por segundo | cerca de 43.000 | cerca de 300 |
| Memória mantida pelo Rosetta | 1,8 GB após 7 minutos | cerca de 0,04 GB, sem crescimento |

A comparação não é perfeitamente controlada: a build sem Steam e o executável reconstruído chegaram juntos. Mesmo assim, o resultado corresponde ao diagnóstico anterior. Remover o decodificador movido a exceções do caminho crítico eliminou a espera.

A grande batalha de Agincourt mostrou um limite diferente. Rodou a 85-95 FPS, com as duas threads principais abaixo de 45% de uso. A GPU ficou ocupada 99% do tempo, mas manteve entre cerca de 930 e 1.140 MHz, enquanto o consumo total do notebook ficou em torno de 55-72 W com as duas ventoinhas na velocidade máxima. O limite seguinte era o orçamento sustentado de energia do notebook, não a antiga sobrecarga de traps.

## Capturas

Três clipes curtos mostram o jogo rodando com o HUD de desempenho da Metal visível. O HUD faz parte da captura e não foi adicionado na pós-produção.

- [Centro da base](assets/captures/aoe4-gameplay-fps-pan-01.mp4) - 11 segundos, 1352x844, 60 fps.
- [Panorâmica ampla](assets/captures/aoe4-gameplay-fps-pan-02.mp4) - 11 segundos.
- [Aldeão em movimento](assets/captures/aoe4-gameplay-fps-worker-03.mp4) - 11 segundos.

Os clipes foram gravados a 1352x845 em uma tela virtual de Compartilhamento de Tela de 60 Hz, por isso o HUD marca cerca de 60 FPS. O teste de 120 FPS rodou na tela interna de 120 Hz. Os clipes não têm áudio.

A aba Gráficos tem rolagem, então três capturas de tela cobrem a página inteira:

- [Tela e preset de imagem](assets/captures/aoe4-graphics-settings-01-display.png)
- [Detalhes de qualidade](assets/captures/aoe4-graphics-settings-02-quality.png)
- [Cadência de quadros](assets/captures/aoe4-graphics-settings-03-performance.png)

A tela de configurações mostra "NVIDIA GeForce RTX 4090" porque o wrapper de compatibilidade fornece um ID de dispositivo falso; o HUD mostra a M3 Max real. A resolução 1920x1080 listada vem das configurações salvas, enquanto o lançador abre uma janela de 1352x845.

## Conclusão

Age of Empires IV não precisava de uma GPU mais rápida neste Mac. Precisava da camada de proteção fora do caminho crítico e da dependência do Steam fora da inicialização. O DeepSeek V4.1 Flash 1412 ajudou a transformar as medições em scripts, patches e um ciclo de testes repetível, das duas camadas do Aegis até a correção de três bytes no watchdog.

A escaramuça testada subiu de cerca de 37 FPS para 120 FPS, e o carregamento caiu de 95-163 segundos para 15 segundos. Esses 120 FPS valem para a partida pequena a 1352x845 no High; a grande batalha rodou a 85-95 FPS sob um limite de energia. Este foi um experimento offline em uma cópia local própria, e sessões longas, saves profundos de campanha e multiplayer continuam sem teste. Mesmo com esses limites, mostra quanto um parceiro de IA pode contribuir quando cada ideia está atrelada a medições reais, binários reais e testes repetidos.
