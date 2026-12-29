# Como o DeepSeek V4.1 Flash 1412 me ajudou a rodar Age of Empires IV a 120 FPS no Mac

*O jogo rodava a 37 FPS, mas o problema não era a placa de vídeo. Era a proteção de código.*

Por Felipe dos Santos, 29 de dezembro de 2026

## Resumo

### Problema

No meu M3 Max, o jogo rodava a cerca de 37 FPS. A GPU precisava de apenas 8 ms de cada quadro de 27 ms. A proteção de código do jogo gerava, de propósito, milhares de exceções de CPU por segundo, e o Rosetta tratava cada uma devagar.

### Correção

Com o DeepSeek como parceiro de análise e programação, reconstruí o código protegido como código comum e desliguei a proteção. Também eliminei a necessidade do cliente Windows do Steam.

### Resultado

Uma escaramuça pequena agora chega a 120 FPS, o limite da tela. Ela carrega em 15 segundos, em vez de 95–163. A grande batalha de Agincourt roda a 85–95 FPS, limitada pela energia do notebook.

**Escopo:** uma cópia que é minha, um único Mac, jogo offline, 1352×845 na qualidade High. Isto é um experimento, não uma versão para Mac com suporte.

## Por que era lento

*Age of Empires IV: Anniversary Edition* não tem versão para Mac. Rodei o jogo de Windows com o Wine, o D3DMetal (a camada da Apple que converte chamadas Direct3D em Metal) e o Rosetta (o tradutor da Apple para código Intel). Em uma escaramuça, ele ficava em 35–38 FPS, ou cerca de 27 ms por quadro. A GPU terminava sua parte em cerca de 8 ms.

O resto era um problema de CPU. A thread principal ficava bloqueada 53% do tempo, quase sempre esperando o Rosetta tratar exceções chamadas **traps**.

Os traps são propositais. A proteção do jogo, Arxan/Aegis, troca instruções reais por instruções inválidas. Cada instrução inválida gera um trap, e um tratador descobre qual instrução deveria ter sido executada. No meu Mac, todo trap tinha de passar pelo Wine e pela única thread de exceções do Rosetta.

**O jogo sem modificações**

| Medição | Valor |
|---|---|
| Thread principal bloqueada | 53% do tempo |
| Traps na thread principal | cerca de 8.500 por segundo |
| Traps em uma thread de proteção | cerca de 6.800 por segundo |
| Custo de cada trap | 22–29 microssegundos |
| Páginas de código criptografadas no arquivo | 9.973 de 22.571 (44%) |

As contagens de traps vêm de uma gravação que deixava o jogo mais lento.

### O que descartei

- **GPU:** Terminava em cerca de 8 ms de um quadro de 27 ms.
- **AVX2:** Só cerca de 1 em cada 4.000 instruções legíveis usava esse recurso.
- **Ajustes:** Versões do Metal, V-sync e opções do Rosetta não trouxeram ganho relevante.
- **Wine:** Acrescentava só 1–3 microssegundos a cada trap.

### Dois problemas menores

O jogo exigia o cliente Windows do Steam. O ponteiro também podia sair da janela, o que atrapalhava a rolagem nas bordas da tela.

## Como corrigi

Só mantive uma mudança depois que ela passou por uma inicialização real do jogo.

### 1. Medir primeiro

Registrei o tempo por quadro, o tempo de GPU, a contagem de traps, as falhas de página e a memória usada pelo Rosetta. Também verifiquei o uso de AVX2 e as configurações gráficas. Os números apontavam para a thread principal e o código de proteção, e o trabalho ficou ali.

### 2. Remover a dependência do Steam

Removi a dependência do cliente Windows do Steam na minha própria cópia offline. Mantive meu perfil, meus saves e o build ID do branch público (`27519645`).

### 3. Mapear a proteção

O Aegis tinha duas camadas. A primeira cobria 175.772 pontos em `.text`, a seção que guarda o código do programa. Cada ponto tinha uma instrução inválida no lugar de uma real. Um tratador de exceções decodificava a instrução original a partir de um registro de metadados e a executava em passo único.

A segunda camada criptografava 175 funções inteiras. A cada chamada, um despachante descriptografava a função em um buffer, executava-a e gerava outro trap na saída. Uma thread de vigilância (watchdog) rodava junto com o jogo, e outras verificações confirmavam que ela estava ativa.

### 4. Reconstruir o código offline

Parti de dados capturados com o jogo em execução: os metadados `run7` e o dump de memória `d_run3`. Scripts decodificaram todos os 175.772 registros de trap em instruções x86-64 válidas e as gravaram sobre as inválidas. Eles também descriptografaram todas as 175 funções no próprio lugar.

A validação não encontrou registros inválidos. Dezoito entradas que sobraram em `.pdata`, a tabela de funções, eram dados e tabelas de endereços, não funções. O resultado é código comum, que não precisa de tratador de traps.

### 5. Desligar o runtime da proteção

Modifiquei sete funções de inicialização para retornarem na hora (`ret`, `0xC3`). O tratador de exceções do Aegis nunca é registrado, o watchdog nunca inicia e nada modifica o código enquanto o jogo roda.

A primeira versão travou na inicialização com `RIP = 0` e `RSP = 0`. Uma função auxiliar protegida do runtime C, em `0x409bf9f`, chamava uma verificação em `0x3f5f384`. Essa verificação usava `WaitForSingleObject(handle, 0)` para saber se a thread watchdog estava ativa, com o handle guardado em `0x7cd1188`. O watchdog não existia mais, e a verificação falhava. A função auxiliar então zerava o ponteiro de pilha e saltava para o endereço zero, de propósito.

Um patch de três bytes em `0x3f5f384` faz a verificação passar:

```asm
xor eax, eax    ; 33 C0
ret             ; C3
```

Deixei no lugar uma proteção sem relação com o problema. Ela usa hashes para proteger chamadas de sistema, e o próprio jogo depende dela para fazer essas chamadas.

### 6. Corrigir a rolagem nas bordas e testar o jogo

Um pequeno auxiliar, `edge.exe`, roda ao lado do jogo e verifica o ponteiro cerca de 60 vezes por segundo. Ele age quando o jogo está em primeiro plano, nenhum botão do mouse está pressionado e o ponteiro está a até 32 pontos fora da janela. Então envia ao jogo o pixel mais próximo da borda. Ele nunca move o ponteiro real nem altera arquivos do jogo.

No teste final, iniciei o jogo, cheguei ao menu principal e carreguei *The Battle of Tinchebray* até a partida normal. O `warnings.log` não mostrou trap nem crash da proteção.

## Quem fez o quê

### A parte do DeepSeek

- Ajudou a transformar dumps, desmontagem e logs em um modelo de como as duas camadas funcionam
- Ajudou a escrever e depurar as ferramentas em Python e C, incluindo os scripts de reconstrução e validação
- Ajudou a testar ideias contra os logs de execução
- Ajudou a rastrear o crash na inicialização até a verificação do watchdog e confirmar o patch de três bytes

### A minha parte

- Forneci a cópia do jogo, que é minha
- Forneci as medições
- Tomei a decisão final sobre cada mudança

## Resultados

**Escaramuça pequena, M3 Max, 1352×845, qualidade High**

| Medição | Antes | Depois |
|---|---|---|
| Taxa de quadros | 36–38 FPS | 120 FPS (limite da tela) |
| Tempo para carregar a partida | 95–163 segundos | 15 segundos |
| Falhas de página por segundo | cerca de 43.000 | cerca de 300 |
| Memória mantida pelo Rosetta | 1,8 GB após 7 minutos | cerca de 0,04 GB, sem crescer |

A comparação não é perfeitamente controlada, porque a versão sem Steam e o programa reconstruído chegaram quase juntos. Mesmo assim, o resultado confere com o diagnóstico: quando os traps sumiram, a espera sumiu também.

### O próximo limite é a energia

A grande batalha de Agincourt rodou a 85–95 FPS. As duas threads principais ficaram abaixo de 45% de uso, ou seja, o antigo gargalo de CPU sumiu. A GPU ficou ocupada 99% do tempo, mas seu clock se manteve entre cerca de 930 e 1.140 MHz. O notebook consumiu cerca de 55–72 W, com as duas ventoinhas na velocidade máxima. O limite agora é a energia que o notebook consegue sustentar.

## Capturas

**Estes clipes mostram cerca de 60 FPS, não 120.** Gravei tudo pelo Compartilhamento de Tela, que usa uma tela virtual de 60 Hz. Medi os 120 FPS em testes anteriores, na tela interna de 120 Hz do Mac. O painel de desempenho é o HUD da Metal, da Apple, ao vivo, e não um efeito adicionado depois. Os clipes não têm som.

- [Centro da base](assets/captures/aoe4-gameplay-fps-pan-01.mp4): Início da escaramuça: a câmera percorre o centro da base enquanto o HUD da Metal mostra cerca de 60 FPS.
- [Panorâmica ampla](assets/captures/aoe4-gameplay-fps-pan-02.mp4): Uma panorâmica mais ampla pelo centro da base, campos, rocha e água, com o HUD da Metal visível.
- [Aldeão em movimento](assets/captures/aoe4-gameplay-fps-worker-03.mp4): Um aldeão é selecionado e enviado para atravessar a base enquanto o HUD da Metal permanece em cerca de 60 FPS.

### Configurações gráficas

- [Tela e preset de imagem](assets/captures/aoe4-graphics-settings-01-display.png): Janela (Windowed), 1920×1080, escala de gameplay em 100%, qualidade de imagem High, HDR desligado.
- [Detalhes de qualidade](assets/captures/aoe4-graphics-settings-02-quality.png): Animação, Sombras, Oclusão de ambiente, Detalhe de textura, Detalhe de geometria, Anti-aliasing e Física estão todos em High.
- [Cadência de quadros](assets/captures/aoe4-graphics-settings-03-performance.png): Detalhes em High, V-Sync ligado, limite de taxa de quadros ilimitado, qualidade de filme em 4K HDR.

O jogo lista uma NVIDIA GeForce RTX 4090 porque a camada de compatibilidade informa um ID de dispositivo falso. A GPU real é a M3 Max, como mostra o HUD. A resolução 1920×1080 vem das configurações salvas; a janela era de 1352×845.

## Conclusão

Age of Empires IV não precisava de uma GPU mais rápida neste Mac. Precisava parar de gerar traps.

O DeepSeek V4.1 Flash 1412 ajudou a transformar medições em scripts, patches e um ciclo de testes que eu podia repetir. Isso funcionou porque eu podia conferir cada ideia com uma medição, um binário real ou mais uma inicialização.

Os 120 FPS valem só para uma partida pequena a 1352×845 no High. Não testei sessões longas, saves avançados de campanha nem multiplayer.

## Ambiente de teste

- **Mac:** MacBook Pro de 14 polegadas, M3 Max, 36 GB de memória, macOS 27.3
- **Jogo:** Versão 17.1.12465.0, em janela de 1352×845 sem escala Retina. Qualidade High, escala de 100% e V-sync ligado, salvo indicação em contrário.
- **Compatibilidade:** Wine 11.0, Apple D3DMetal 4.0 beta 4, Rosetta
- **Desempenho:** `metalperftrace`, Instruments (`xctrace`) e pequenos programas em C que leem clock da GPU, consumo, velocidade das ventoinhas e temperatura
- **Análise de binário:** Ghidra, Python com Capstone, dumps de execução e os logs do Wine e do jogo
- **Parceiro de IA:** DeepSeek V4.1 Flash 1412
