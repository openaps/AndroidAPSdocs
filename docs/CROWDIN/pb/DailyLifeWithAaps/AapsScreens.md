# Telas do AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## A tela principal

![Tela principal](../images/main/Home_Homescreen.png)

Esta é a primeira tela que você vê quando abre o **AAPS**, e ela contém a maior parte das informações de que você vai precisar no dia a dia.

### Seção A - Barra superior

* O **menu** (☰) à esquerda abre o menu de navegação com **Histórico de tratamentos**, **Navegador do histórico**, **Estatísticas**, **Assistente de perfil**, **Manutenção**, **Assistente de Configuração**, **Configuração** e outros.
* A **barra de pesquisa** encontra configurações, diálogos e documentação. Basta começar a digitar (veja [Pesquisa global](../DailyLifeWithAaps/GlobalSearch.md)).
* O ícone **Configurações** (engrenagem) à direita abre todas as [configurações](../SettingUpAaps/Preferences.md).

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* **Puxe para baixo** no topo da tela para mostrá-la de novo, **empurre para cima** para ocultá-la. Ela fica visível enquanto uma pesquisa está aberta.
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* O menu só abre com o botão de menu. Deslizar a partir da borda esquerda da tela não o abre; assim você pode arrastar o gráfico para trás no tempo sem abrir o menu por engano.

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. Só os gráficos rolam abaixo deles.

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### Seção B - Bloco de status

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### Glicose atual

A última leitura de glicose do seu CGM aparece no círculo grande à esquerda, junto com a diferença em relação à leitura anterior (delta) e a idade da leitura. When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

Quando chega uma nova leitura, um anel cinza fino dentro do anel da glicose cresce em sentido horário a partir do topo enquanto o **AAPS** calcula. Quando ele está completo, IOB, COB e as previsões estão atualizados com essa leitura.

A cor do valor de glicose mostra o estado em relação à [faixa](#Preferences-range-for-visualization) definida.

* verde = na faixa-alvo
* vermelho = abaixo da faixa
* amarelo = acima da faixa

![Círculo de glicose na faixa-alvo, verde](../images/main/Home_Delta.png) ![Círculo de glicose acima da faixa, amarelo](../images/main/Home_Delta_high.png) ![Círculo de glicose abaixo da faixa, vermelho](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Status do loop

![Status do loop](../images/main/main_loop_status.png)

The running mode of the loop is shown in two places:

* **Around the BG circle**: an arrow of dashes runs up the left side of the circle, in the color of the mode. When the loop does not run (suspended, disconnected or disabled), a pause mark replaces the head of the arrow. While **AAPS** calculates after a new reading, a light moves along the arrow.
* **At the start of the profile pill**: in [closed loop](#KeyAapsFeatures-ClosedLoop) the pill shows nothing more than your profile, because the BG circle already shows the loop. In any other mode you see the name of the mode, its remaining time if it has one, and a [scene](../DailyLifeWithAaps/Scenes.md) badge if a scene started it. A suspended loop or a disconnected pump is shown on a colored background.

The colors of the running modes:

1. Green = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red = loop disabled (not working permanently)
5. Red, with a pause mark = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown in the pill
6. Grey, with a pause mark = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown in the pill

In closed loop, a small triangle at the lower end of the arrow around the BG circle shows the state of [SMB](#Open-APS-features-super-micro-bolus-smb). It is the same triangle as the SMBs in the graph:

* **filled** triangle: SMB is on and can be given now
* **outlined** triangle: SMB is on in your settings, but something does not allow it now (for example an objective not reached yet, or a pump that cannot give SMBs)
* **no** triangle: SMB is off

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. O conteúdo do diálogo depende do estado atual:

* Enquanto o loop está **em funcionamento** (fechado, aberto ou LGS), você pode trocar o modo de operação (Loop Fechado, Suspensão por glicose baixa, Loop Aberto ou Desativar loop), **suspender** o loop ou **desconectar** a bomba por um tempo escolhido.
* Enquanto o loop está **desativado**, você pode ativá-lo de novo escolhendo um modo de operação, ou desconectar a bomba.
* Enquanto o loop está **suspenso**, você pode **continuar** o loop, desconectar a bomba ou escolher uma nova duração em **Suspender loop** para prolongar a suspensão.
* Enquanto a bomba está **desconectada**, você pode **reconectar** a bomba ou escolher uma nova duração em **Desconectar bomba** para prolongar a desconexão.

Quando você prolonga uma suspensão ou uma desconexão, a nova duração **começa a contar a partir de agora**: ela substitui o tempo restante, não é somada a ele. Você não precisa continuar ou reconectar antes.

O diálogo enquanto o loop está em loop fechado:

![Diálogo do loop em loop fechado](../images/loop/loop_dialog_closed_loop.png)

O diálogo enquanto o loop está suspenso, com **Continuar** e as durações para prolongar a suspensão:

![Diálogo do loop com o loop suspenso](../images/loop/loop_dialog_suspended.png)

O diálogo enquanto a bomba está desconectada, com **Reconectar Bomba** e as durações para prolongar a desconexão:

![Diálogo do loop com a bomba desconectada](../images/loop/loop_dialog_disconnected.png)

O diálogo em Suspensão por glicose baixa, em loop aberto e com o loop desativado só muda nos modos de operação que oferece:

![Diálogo do loop em Suspensão por glicose baixa](../images/loop/loop_dialog_lgs.png)

![Diálogo do loop em loop aberto](../images/loop/loop_dialog_open_loop.png)

![Diálogo do loop com o loop desativado](../images/loop/loop_dialog_disabled.png)

Assim fica a tela principal em cada modo. A faixa colorida no topo do gráfico muda no momento da troca.

Suspensão por glicose baixa:

![Tela principal em Suspensão por glicose baixa](../images/main/main_screen_loop_lgs.png)

Loop aberto:

![Tela principal em loop aberto](../images/main/main_screen_loop_open.png)

Loop desativado:

![Tela principal com o loop desativado](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![Tela principal com o loop suspenso](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. Os botões de tratamento continuam na barra de acesso rápido, então você ainda pode registrar insulina aplicada com caneta ou carboidratos:

![Tela principal com a bomba desconectada](../images/main/main_screen_pump_disconnected.png)

É preciso confirmar depois de cada escolha.

```{admonition} Alarme: a bomba não aceitou a basal temporária zero :class: warning Enquanto a bomba está desconectada, o **AAPS** mantém uma basal temporária zero na bomba e a define de novo se ela estiver faltando. Se isso ainda falhar depois de 10 minutos, o **AAPS** dispara um alarme urgente: *"A bomba não aceitou a basal temporária zero. Ela ainda pode estar dando insulina basal. Verifique a bomba."* O alarme se repete a cada 15 minutos até que a basal temporária zero seja definida ou a desconexão termine. Se você vir esse alarme, verifique sua bomba: ela pode estar administrando insulina basal, embora o **AAPS** a mostre como desconectada.

    <br />Observação: os modos oferecidos dependem do seu progresso nos [Objetivos](../SettingUpAaps/CompletingTheObjectives.md) — Loop Fechado e LGS só ficam disponíveis à medida que você os conclui.
    
    (aaps-screens-bg-warning-sign)=
    #### Sinal de aviso de glicose
    
    Se o **AAPS** detectar um problema nas leituras de glicose que recebe, aparece na barra inferior da tela principal um atalho para sua fonte de BG (com o nome dela, por exemplo **xDrip+**), com um selo vermelho de aviso. Toque nele para abrir a [tela da fonte de BG](#aaps-screens-bg-source).
    
    ##### Dados de glicose duplicados
    
    O sinal vermelho de aviso diz que você precisa agir imediatamente: você está recebendo **dados de glicose duplicados**, e isso impede que o loop faça seu trabalho corretamente. O **AAPS** não consegue calcular de forma confiável a tendência da sua glicose a partir de leituras duplicadas, por isso ele para de corrigir.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![Diálogo do modo de operação: LGS devido a valores duplicados](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Seu loop está funcionando em Suspensão por glicose baixa
    :class: note
    Seu loop continua funcionando, mas só para proteger você contra hipoglicemias: o **AAPS** ainda pode reduzir ou suspender sua basal, e não vai dar nenhuma insulina de correção até você resolver este problema!
    

Você precisa descobrir por que recebe glicemias duplicadas:

* A ponte Dexcom (bridge) está ativada no seu site do Nightscout? Desative a ponte no painel de administração da sua instância do Nightscout: edite a variável "enable" e remova dela a parte "bridge". (Para o Heroku, [os detalhes estão aqui](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Várias fontes enviam sua glicose ao Nightscout? O **AAPS** sempre envia a sua glicose, por isso não ative o envio no xDrip nem em outros apps.
* Você tem seguidores que recebem sua glicose, mas também a enviam de novo ao seu site do Nightscout?

Para remover o aviso imediatamente e fazer seu loop voltar a corrigir, apague as entradas duplicadas na tela da fonte de BG: toque no atalho na barra inferior. A leitura duplicada aparece destacada em vermelho. Toque e segure uma leitura para começar a selecionar, marque as duplicadas e toque no ícone de lixeira no canto superior direito.

![Tela da fonte de BG: duplicatas selecionadas para apagar](../images/main/bg_source_delete_duplicates.png)

No entanto, quando há muitas duplicatas, pode ser mais fácil

* [faça backup das suas configurações](../Maintenance/ExportImportSettings.md),
* redefinir seu banco de dados no menu de manutenção e
* [importe suas configurações](../Maintenance/ExportImportSettings.md) de novo

    {admonition} Volte você mesmo para o Loop Fechado
    :class: important
    O **AAPS** não volta sozinho para **Loop Fechado** depois que as duplicatas são removidas. Tap the BG circle on the main screen and select **Closed Loop** again.

##### Dados de glicose estáveis demais

Com algumas fontes de BG (Libre 1, AiDEX, Glutec, Medtronic e fontes que não informam o tipo de sensor), o **AAPS** também verifica se há leituras que não mudam: se sua glicose mudou menos de 2 mg/dl (0,1 mmol/l) em 45 minutos, os dados são considerados errados. O atalho da fonte de BG mostra então um selo vermelho de tendência plana, e o loop para qualquer basal temporária alta e não dá insulina de correção até as leituras mudarem de novo. Verifique seu sensor e o app que envia as leituras.

##### Dados de glicose irregulares

Quando as leituras chegam em intervalos irregulares ou algumas estão faltando, o **AAPS** recalcula valores de 5 minutos a partir das leituras que tem. Isso acontece, por exemplo, depois de uma troca de sensor, ou com sensores Libre, cujo horário se desloca um ou dois minutos a cada poucas horas. O loop continua funcionando e você não precisa fazer nada. O **AAPS** 4 não mostra mais um sinal de aviso amarelo para isso.

(aaps-screens-current-profile)=

#### Perfil atual

The current profile is displayed in the pill at the top, next to the star icon.

Toque no nome do perfil para abrir a [tela Perfil](#aaps-screens-profile), onde você pode ver os detalhes do perfil e [trocar entre perfis diferentes](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

Para **mudar a porcentagem do perfil** (e a duração), toque no nome do perfil e depois no botão redondo **▶** (Ativar) no canto inferior direito da tela Perfil. No **AAPS** 3.x esta tela abria com um toque longo no nome do perfil; no **AAPS** 4 um toque longo não faz nada. Passo a passo: [Alterar a porcentagem do perfil](#ProfileSwitch-change-percentage).

![Perfil com uma troca de perfil ativa](../images/main/main_profile_switch.png)

1. Exibição normal com a ativação de um perfil padrão.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. Troca de perfil com um deslocamento de tempo de 1 hora e uma duração restante de 9 minutos.

(aaps-screens-target)=

#### Alvo

![Tempo restante do alvo temporário](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. Exibição normal: a faixa-alvo definida no seu perfil.
2. Se um alvo temporário estiver definido, o chip mostra o ícone da predefinição usada, na cor dela, e o tempo restante em minutos entre parênteses.

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Visualização do ajuste dinâmico do alvo

Quando você usa o [algoritmo SMB](#Config-Builder-aps) e a função [Autosens](#Open-APS-features-autosens), o **AAPS** pode ajustar seu alvo de forma dinâmica, com base na sensibilidade.

Ative uma ou as duas opções a seguir nas [configurações do OpenAPS SMB](#Preferences-openaps-smb-settings):

* "Sensibilidade aumenta o alvo" e/ou
* "Resistência reduz o alvo"

Se o **AAPS** detectar resistência ou sensibilidade, o alvo muda em relação ao que está definido no perfil, e o alvo mostrado muda de cor para indicar o ajuste.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, basal e sensibilidade

![IOB, COB, basal e sensibilidade](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * A IOB pode ser negativa se houve períodos recentes de basal reduzida.
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. Se o loop trabalha com um valor diferente do último resultado do Autosens (por exemplo, porque um alvo temporário muda sua sensibilidade), o diálogo também mostra esse valor como **Autosens no algoritmo**.

The IOB dialog, opened by tapping IOB:

![Diálogo de IOB com IOB de bólus e IOB de basal](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![Diálogo da basal temporária](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Carboidratos necessários

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

Sugestões de carboidratos são dadas quando o algoritmo de referência detecta que você precisa de carboidratos. The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

Isso acontece quando o algoritmo oref acha que não consegue evitar a hipoglicemia com uma basal temporária zero, e você vai precisar de carboidratos para corrigir.

As notificações de carboidratos são muito mais sofisticadas que as da calculadora de bólus. Você pode ver uma sugestão de carboidratos enquanto a calculadora de bólus não mostra carboidratos faltando.

As notificações de carboidratos necessários podem ser enviadas ao Nightscout, se você quiser. Nesse caso, um anúncio será mostrado e transmitido.

(aaps-screens-status-lights)=

### Seção C - Linha de status

![Linha de status](../images/main/main_status_row.png)

A linha de status dá um aviso visual para

* Idade da cânula
* Idade da insulina (dias de uso do reservatório) e nível do reservatório (unidades)
* Idade do sensor
* Idade e nível da bateria da bomba (%)

Se o limite de aviso for ultrapassado, os valores serão mostrados em amarelo.

Se o limite crítico for ultrapassado, os valores serão mostrados em vermelho.

A idade é sempre mostrada na forma curta, qualquer que seja o tamanho da tela: *4h* no primeiro dia, *3d4h* depois.

Os limites podem ser alterados pelo pequeno ícone **Configurações** que aparece quando a linha de status está **expandida** (seta à direita) — veja [Luzes de status](#Preferences-status-lights).

O painel de status expandido também tem um botão no fim de algumas linhas para registrar uma troca, o que zera a idade correspondente: **Adicionar** na linha **Sensor** registra uma inserção de sensor. Se a sua bomba permitir, **Purgar/Preencher** aparece nas linhas **Cânula** (ou **Bomba patch**) e **Insulina**, e **Adicionar** na linha **Bateria da bomba**.

![Painel de status expandido com Purgar/Preencher nas linhas Cânula e Insulina e Adicionar nas linhas Sensor e Bateria da bomba](../images/main/main_status_row_expanded.png)

Dependendo da bomba que você usa, talvez você não tenha todos estes ícones.

(screens-sensor-level-battery)=

#### Nível do sensor (bateria)

Funciona com CGM com um transmissor adicional, como o MiaoMiao 2. (Tecnicamente, o sensor precisa enviar a informação do nível da bateria para o xDrip.)

Os limites podem ser definidos em [Luzes de status](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Seção D - Gráfico principal

![Gráfico principal](../images/main/main_graph.png)

O gráfico mostra sua glicose (BG) como lida pelo seu monitor de glicose (CGM).

Use os gestos de rolar e de pinça (zoom) no gráfico para mudar o período visível.

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. A grade é desenhada com pontos suaves. A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

Estas informações também aparecem neste gráfico:

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* Bólus manuais: triângulo azul logo acima da curva de glicose, apontando para baixo, para a leitura daquele momento, com a quantidade de insulina
* Registros de carboidratos: triângulo laranja logo abaixo da curva de glicose, apontando para cima, para a leitura, com a quantidade de carboidratos. Uma refeição registrada com o seu bólus parece um só marcador, dividido pela leitura.
* Os triângulos têm três tamanhos (pequeno, médio, grande), conforme a quantidade comparada com a maior do dia. Se não houver leitura de glicose naquele momento (falha do sensor), o triângulo é desenhado na parte de baixo do gráfico.
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMBs](#Open-APS-features-super-micro-bolus-smb): triângulos azuis pequenos e mais claros, apoiados na borda inferior do gráfico e apontando para cima
* Verificações de glicose e calibrações: desenhadas no próprio valor medido, com o valor delas e uma linha pontilhada até a curva do sensor, para você poder compará-las
* Alvo definido no perfil ou alterado por um alvo temporário: faixa cinza suave
* Trocas de perfil: ícones de estrela no topo do gráfico

Uma faixa fina acima do gráfico de glicose mostra:

* Status do loop: uma cor clara quando o [modo de operação](#AapsScreens-loop-status) é diferente de loop fechado: azul = loop aberto, roxo = LGS, vermelho = loop desativado, amarelo = loop suspenso, cinza = bomba desconectada, laranja = superbolus. O histórico dessas mudanças aparece em [Modo de operação](#AapsScreens-running-mode)
* Eventos como anúncios, exercício ou anotações, como ícones cinza. Ícones que ficariam sobrepostos viram um só ícone com o número de eventos. Toque em um ícone ou em uma cor para ver o que é.

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

Toque em uma **Verificação BG** no gráfico para ver o valor dela e a sua anotação, se você escreveu uma.

(aaps-screens-graph-press-and-hold)=

#### Ver os valores em um momento

**Toque e segure** o gráfico de glicose por um momento para ver os valores de uma leitura. Um ponto marca a leitura mais próxima, uma linha tracejada é desenhada nesse momento em todos os gráficos, e uma janela no topo do gráfico mostra:

* a hora e o valor da glicose
* IOB, COB (só quando for maior que 0 g) e a taxa basal naquele momento — o ícone da basal mostra se uma taxa basal temporária estava em andamento, como na tela principal
* qualquer bólus, SMB ou carboidrato naquele momento, com os mesmos triângulos dos gráficos

Mantenha o dedo na tela e mova-o para a esquerda ou para a direita para ir de uma leitura para a próxima. Você sente uma leve vibração em cada leitura, e o gráfico não rola enquanto você faz isso. A janela fica na tela por 2 segundos depois que você levanta o dedo.

Isso funciona da mesma forma nos [gráficos adicionais](#aaps-screens-additional-graphs) abaixo do gráfico de glicose (IOB, COB...): toque e segure qualquer um deles.

![Toque e segure o gráfico de glicose: a janela mostra hora, glicose, IOB e basal](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Mudanças de horário

Quando o relógio do telefone deu um salto, numa mudança de horário de verão ou num novo fuso horário, uma linha vertical tracejada marca esse momento no gráfico de glicemia, com um pequeno ícone de relógio na parte de baixo. A mesma linha tracejada passa pelos [gráficos adicionais](#aaps-screens-additional-graphs) abaixo.

![O marcador de mudança de horário: uma linha tracejada com um ícone de relógio, ao lado da linha do momento atual](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Ativar informações opcionais

Toque no ícone de **lápis** no canto superior direito do gráfico para abrir as configurações do gráfico:

![Configuração do gráfico principal](../images/main/main_graph_settings.png)

* **Altura do gráfico** ajusta a altura em que o gráfico é desenhado.
* **ACT** sobrepõe a curva de atividade da insulina: uma linha contínua amarelo-esverdeada <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (não confunda com a previsão UAM amarela pontilhada)
* **PRED** sobrepõe as [linhas de previsão](#aaps-screens-prediction-lines) (veja abaixo)

(aaps-screens-prediction-lines)=

#### Linhas de previsão

Quando **PRED** está ligado, o AAPS desenha as previsões como **linhas pontilhadas** à direita da linha "agora". Cada previsão tem sua própria cor. O tema escuro usa tons mais claros das mesmas cores, e uma linha dentro da faixa-alvo verde pode parecer um pouco mais verde.

| Linha                    | Tema claro                                                                                                                        | Tema escuro                                                                                                                        | O que ela prevê                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **IOB** (azul)           | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | só insulina                             |
| **COB** (laranja)        | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | carboidratos ativos                     |
| **UAM** (amarelo)        | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | refeição não anunciada                  |
| **ZT** (ciano)           | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | basal temporária zero (insulina parada) |
| **aCOB** (laranja-claro) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | só o algoritmo mais antigo AMA          |

Quando duas previsões dão os mesmos valores, os pontos se sobrepõem e você só vê uma das cores (por exemplo, UAM sobre IOB quando a glicose está estável).

* Linha **COB** (laranja): [carboidratos ativos](CobCalculation.md) (o laranja é usado em todo o AAPS para COB e carboidratos)
    
    Esta linha de previsão mostra para onde sua glicose (não o próprio COB!) vai, com base nas configurações atuais do **Perfil**, supondo que os desvios causados pela absorção de carboidratos fiquem constantes. Esta linha só aparece se houver COB conhecido.

* Linha **IOB** (azul): insulina ativa (o azul é usado em todo o AAPS para IOB e insulina)
    
    Esta linha de previsão mostra o que aconteceria só sob a influência da insulina. Por exemplo, se você aplicou insulina e depois não comeu nenhum carboidrato.

* Linha **ZT** (ciano): basal temporária zero (glicose prevista se fosse definida uma taxa basal temporária de 0%)
    
    Esta linha de previsão mostra como a trajetória da glicose mudaria se a bomba parasse toda a administração de insulina (TBR de 0%). A linha para quando sobe acima do seu alvo.
    
    *Esta linha só aparece quando o algoritmo [SMB](#Config-Builder-aps) é usado.*

* Linha **UAM** (amarelo): [refeições não anunciadas](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Refeições não anunciadas significa que foi detectado um aumento significativo da glicose causado por refeições, adrenalina ou outras influências. Esta linha de previsão é parecida com a **linha laranja de COB**, mas supõe que os desvios vão diminuir a uma taxa constante (prolongando a taxa atual de redução).
    
    *Esta linha só aparece quando o algoritmo [SMB](#Config-Builder-aps) é usado, **Ativar UAM** está ligado nas configurações do OpenAPS SMB e a glicose está subindo mais do que a insulina sozinha explica.*

* Linha **aCOB** (laranja-claro, transparente): absorção acelerada de carboidratos
    
    Parecido com COB, mas assume uma taxa fixa de absorção de carboidratos de 10 mg/dl/5m (0,555 mmol/l/5m). Obsoleto e de utilidade limitada.
    
    *Esta linha só aparece quando o algoritmo mais antigo [AMA](#Config-Builder-aps) é usado.*

Normalmente, sua curva real de glicose fica no meio dessas linhas, ou perto daquela cujas suposições mais se parecem com a sua situação.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Como o AAPS transforma previsões em uma decisão de dose

O AAPS não dosa insulina só com base na sua glicose atual — a cada ciclo do loop (mais ou menos a cada 5 minutos), ele olha para todas as linhas de previsão acima juntas e calcula o caminho mais seguro.

A regra principal é **segurança em primeiro lugar**: se *qualquer* linha de previsão, em qualquer período, cair abaixo do seu limite de segurança baixo, o AAPS define uma basal temporária zero (taxa basal temporária de 0%) e não dá mais insulina, mesmo que sua glicose atual esteja alta. Só quando todas as linhas de previsão ficam acima desse limite o AAPS considera dar mais insulina.

Quando é seguro dar mais insulina, o AAPS olha onde a glicose deve terminar no final (a **glicose final**, eventual BG) nas previsões combinadas, e calcula quanta correção é necessária para trazer essa glicose final de volta ao alvo — administrada como uma taxa basal temporária aumentada ou (se o algoritmo oref1/[SMB](#Open-APS-features-super-micro-bolus-smb) estiver ativado) como um pequeno bólus imediato. Se a glicose está alta agora, mas já está caindo o suficiente sozinha, o AAPS vai esperar, ou pode até reduzir a taxa basal, em vez de adicionar insulina que só deixaria uma hipoglicemia futura ainda mais baixa.

Para exemplos práticos desta lógica de decisão, com capturas de tela reais, veja os [cenários de dose no Guia para médicos](#clinicianguide-dosing-scenarios) — eles foram escritos para médicos, mas valem para qualquer usuário do AAPS.

*Para a explicação técnica completa de como essas previsões e a decisão de dose resultante são calculadas, veja a [documentação do determine-basal do OpenAPS](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Basais

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

Uma linha **azul contínua** mostra a basal administrada pela sua bomba e reflete a administração real ao longo do tempo. A área abaixo dela tem um preenchimento claro.

A linha **azul tracejada** mostra qual seria a taxa basal se não houvesse ajustes temporários da basal (TBRs).

#### Atividade

A linha **amarela fina** mostra a atividade da insulina.

Ela se baseia na queda esperada da glicose causada pela insulina no seu corpo, se nenhum outro fator (como carboidratos) estiver presente.

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Seção E - Gráficos adicionais

Você pode ativar gráficos adicionais abaixo do gráfico principal. No [Modo simples](#preferences-simple-mode), os gráficos adicionais são predefinidos e não podem ser alterados. Desligue o **Modo simples** se quiser definir sua própria configuração de gráficos adicionais.

Os gráficos adicionais acompanham o gráfico principal: quando você rola ou dá zoom no gráfico de glicose, eles se movem junto. Arrastar para o lado em um gráfico adicional também rola todos os gráficos. Eles não têm marcações de hora próprias — leia a hora no gráfico de glicose.

Para configurar um gráfico adicional, toque no ícone de **lápis** no canto superior direito dele:

![Configurações adicionais do gráfico](../images/main/main_additional_graph_settings.png)

Selecione os chips dos dados que você quer ver neste gráfico; o botão **Remover** apaga o gráfico.

Uma nova instalação do **AAPS** começa sem nenhum gráfico abaixo do gráfico de glicose, porque o gráfico de glicose já mostra basal, bólus, SMBs e carboidratos. Se você já usava o **AAPS**, seus gráficos são mantidos: IOB (com Atividade) e COB continuam abaixo do gráfico de glicose depois da atualização.

Para criar mais um gráfico, toque em **Adicionar gráfico** abaixo do último gráfico e selecione os chips da mesma forma:

![Adicionar gráfico](../images/main/graph_add.png)

O novo gráfico é adicionado abaixo dos outros — aqui um segundo gráfico adicional com **SENS%** e **DEV**:

![Tela principal com um segundo gráfico adicional](../images/main/main_screen_additional_graph.png)

A maioria dos usuários acha adequada a seguinte configuração de gráficos adicionais:

* Gráfico 1 com IOB, BAS
* Gráfico 2 com COB, mudança de sensibilidade
* Gráfico 3 com Desvios e BGI.

#### Insulina absoluta (ABS)

Insulina ativa, incluindo bólus **e basal**.

(aaps-screens-iob)=

#### Insulina ativa (IOB)

Mostra a insulina ativa (IOB) (= insulina ainda ativa no seu corpo). Inclui a insulina de bólus e de basal temporária (**mas exclui as taxas basais definidas no seu perfil**).

Se não houvesse [SMBs](#Open-APS-features-super-micro-bolus-smb), nenhum bólus e nenhuma TBR durante o tempo de DIA, este valor seria zero.

Os SMBs aparecem no [gráfico de glicose](#aaps-screens-main-graph) como pequenos triângulos azuis na borda inferior, em três tamanhos, conforme a quantidade comparada com o maior SMB do dia.

A IOB pode ser negativa se você não tiver bólus restante e tiver uma basal temporária zero/baixa por um tempo mais longo.

A redução depende das suas [configurações de DIA e tipo de insulina](#Config-Builder-insulin-dia).

#### Carboidratos ativos (COB)

Mostra os carboidratos ativos (COB) (= carboidratos ainda não absorvidos no seu corpo).

A redução depende dos [desvios que o algoritmo detecta](../DailyLifeWithAaps/CobCalculation.md).

Se for detectada uma absorção de carboidratos maior que a esperada, insulina será administrada e isso aumentará a IOB (mais ou menos, dependendo das suas configurações de segurança).

#### Mudança de sensibilidade (SENS%)

Mostra a sensibilidade que o [Autosens](#Open-APS-features-autosens) detectou.

A sensibilidade é um cálculo da sensibilidade à insulina como resultado de exercício, hormônios etc.

Observe que você precisa estar no [Objetivo 8](#objectives-objective8) para que a detecção de sensibilidade/o [Autosens](#Open-APS-features-autosens) ajuste automaticamente a quantidade de insulina administrada. Antes de chegar a esse objetivo, a linha no seu gráfico é mostrada só como informação.

### Sensibilidade variável (VSENS)

Mostra a sensibilidade calculada pelo [ISF dinâmico](../DailyLifeWithAaps/DynamicISF.md). Só tem dados se você usar este recurso.

(screen-heart-rate-steps)=

#### Frequência cardíaca (FC) & Passos

Estes dados podem estar disponíveis quando você usa um [smartwatch Wear](../WearOS/WearOsSmartwatch.md). Ative-os no app Wear do **AAPS** e dê permissão para os dados de saúde.

Os passos são desenhados como colunas, e a frequência cardíaca como uma linha curva que é interrompida onde o relógio não enviou dados.

#### Desvios (DEV)

* Barras **cinza** mostram um desvio causado por carboidratos.
* Barras **verdes** mostram que a glicose está mais alta do que o algoritmo esperava. As barras verdes são usadas para aumentar a resistência no [Autosens](#Open-APS-features-autosens).
* Barras **vermelhas** mostram que a glicose está mais baixa do que o algoritmo esperava. As barras vermelhas são usadas para aumentar a sensibilidade no [Autosens](#Open-APS-features-autosens).
* Barras **amarelas** mostram um desvio causado por UAM.
* Barras **pretas** mostram pequenos desvios que não são considerados para a sensibilidade

#### Impacto na glicose (-BGI)

Esta linha mostra quanto a glicose "deveria" subir ou cair só com base na atividade da insulina.

![Desvios e BGI](../images/main/graph_dev_bgi.png)

É uma boa combinação mostrar esta linha junto com as barras de Desvios. Eles usam a mesma escala, mas ela é diferente da escala dos outros dados opcionais, por isso é uma boa ideia mostrá-los num gráfico separado, como mostrado acima. Comparar a linha de BGI com as barras de Desvios é outra forma de entender como a **glicose** varia. Aqui, no momento marcado com **1**, as barras de Desvios estão bem acima da linha de BGI: a glicose sobe mais do que a atividade da insulina sozinha explica (por exemplo, depois de carboidratos). No momento marcado com **2**, as barras de Desvios estão abaixo de zero (vermelhas): a glicose está mais baixa do que o algoritmo esperava.

### Seção F - Barra de acesso rápido

![Barra de acesso rápido](../images/main/main_quicklaunch_toolbar.png)

A barra flutuante na parte de baixo da tela contém suas ações de **[acesso rápido](../DailyLifeWithAaps/QuickLaunch.md)**. A pequena **engrenagem** abre a configuração do acesso rápido, onde você escolhe quais botões aparecem (tratamentos, registros do CarePortal, ações do CGM, as telas do painel **Gerenciar**, botões do [Assistente rápido](../DailyLifeWithAaps/QuickWizards.md), [Cenários](../DailyLifeWithAaps/Scenes.md) e mais).

Uma configuração típica aparece acima: **Insulina**, **Carboidratos** e o **Assistente de Bólus**.

Enquanto a bomba está **desconectada**, os botões de tratamento continuam na barra, por exemplo para registrar insulina aplicada com caneta (veja [Insulina](#aaps-screens-buttons-insulin) abaixo). As mesmas ações também estão disponíveis no [painel Tratamentos](#aaps-screens-treatments-sheet) da navegação inferior.

(aaps-screens-buttons-insulin)=

#### Insulina

![Diálogo Insulina](../images/v4/Screens/insulin_dialog.png)

Para dar uma certa quantidade de insulina sem usar a [calculadora de bólus](#aaps-screens-bolus-wizard).

Ao ativar **Iniciar Comer em breve TT**, você pode iniciar automaticamente seu [alvo temporário Comer em breve](#TempTargets-eating-soon-temp-target).

Se você não quer dar o bólus pela bomba, mas quer registrar uma quantidade de insulina (por exemplo, insulina aplicada com caneta), ative "**Bólus será apenas registrado (não administrado pela bomba)**". Uma linha adicional **Hora**, definida como **Agora**, permite registrar uma injeção de insulina feita no passado: use **-** / **+** para mudá-la, ou toque na seta para digitar os minutos ou escolher uma data e hora.

![A linha Hora, recolhida](../images/v4/Screens/insulin_dialog_record_only_time.png) ![A linha Hora, aberta com a seta](../images/v4/Screens/insulin_dialog_time_open.png)

Você pode usar os botões **+0,5 / +1,0 / +2,0** para aumentar rapidamente a quantidade de insulina. Os valores dos incrementos podem ser alterados nas [configurações do Assistente de Bólus](#Preferences-deliver-this-part-of-bolus-wizard-result).

O diálogo de insulina também pode ser usado quando a bomba está suspensa ou desconectada, por exemplo para registrar insulina injetada com caneta. Neste caso, "**Bólus será apenas registrado (não administrado pela bomba)**" fica ligado à força (mostrado em vermelho) e aparecem campos extras para escolher o tipo de insulina e um ajuste de **Hora** para uma injeção feita no passado:

![Diálogo Insulina com a bomba desconectada](../images/main/insulin_dialog_pump_disconnected.png)

#### Carboidratos

![Diálogo Carboidratos](../images/v4/Screens/carbs_dialog.png)

Para registrar carboidratos sem dar bólus.

Alguns [alvos temporários predefinidos](#TempTargets-hypo-temp-target) (Hipo, Comer em breve, Atividades) podem ser iniciados diretamente com os interruptores no topo.

**Tempo dos carboidratos**: quando você vai comer ou comeu os carboidratos.

**Duração**: usada para ["carboidratos estendidos"](ExtendedCarbs.md). Esta linha fica recolhida para que você não digite os gramas nela por engano: use **-** / **+** para mudá-la, ou toque na seta para abri-la e digitar um valor.

Você pode usar os botões **+5 / +10 / +20** para aumentar rapidamente a quantidade de carboidratos.

#### Assistente rápido

Registre facilmente a quantidade de carboidratos e defina a base do cálculo com um único botão pré-configurado.

Os detalhes são configurados em [Assistente rápido](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Seção G - Navegação inferior

A barra de navegação inferior dá acesso a:

* **Tratamentos** — um painel de ações rápidas com suas ações de tratamento:
    
    ![Painel Tratamentos](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. O **lápis** no topo do painel abre **Gerenciar → Cenários**.

* **Gerenciar** — o centro de tudo o que você gerencia no **AAPS**: Perfil, Configurações de insulina, Alvo temporário, Assistente rápido, Cenários, Automação, Alimentos, Rotação do local, Bomba e Clientes autorizados. Abaixo deles ficam ações de dispositivos e de basal, como Inserção do sensor e Basal temporária. Alguns itens só aparecem quando se aplicam ao seu sistema — por exemplo, Purgar/Preencher e a troca de bateria dependem da sua bomba, e Basal temporária, Bólus estendido e os registros do CarePortal ficam ocultos no [Modo simples](#preferences-simple-mode):
    
    ![Painel Gerenciar](../images/v4/Screens/manage_sheet.png)

* **Objetivos** — seu progresso nos [Objetivos](../SettingUpAaps/CompletingTheObjectives.md); um selo mostra quantos foram concluídos. Este item desaparece quando todos os objetivos estão concluídos, e não existe no **AAPSClient**.

(aaps-screens-notifications)=

#### Notificações

Uma **bolha de notificações** pode aparecer acima da barra inferior, à direita. Ela reúne as notificações ativas do **AAPS**; o pequeno número mostra quantas são. A cor dela segue a mais importante: vermelho para uma mensagem urgente, verde para uma simples informação.

![Tela principal com a bolha de notificações](../images/main/main_screen_notification_bubble.png)

Toque na bolha para abrir o painel **Notificação**. Cada mensagem mostra a hora em que foi gerada. Toque em **Dispensar** abaixo de uma mensagem para removê-la; algumas mensagens têm outro botão no lugar, que leva você para a configuração que precisa da sua atenção.

![Painel de notificações com uma mensagem e o botão Dispensar](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Assistente de Bólus

![Assistente de Bólus](../images/v4/Screens/bolus_wizard.png)

Quando você quer dar um bólus de refeição, normalmente é daqui que você o faz.

### Seção I

O cabeçalho **Cálculo** mostra o bólus calculado. Se a insulina ativa já for maior que o bólus calculado, será mostrada apenas a quantidade de carboidratos ainda necessária.

A calculadora de bólus pode ser usada qualquer que seja sua **glicose** atual, também quando ela está muito alta ou muito baixa. Se a **glicose** estiver acima do alvo, uma correção é adicionada ao bólus de refeição. Se a **glicose** estiver abaixo do alvo, o bólus é reduzido e, se a insulina ativa já for maior que a necessária, a calculadora informa quantos carboidratos ainda são necessários, em vez de propor insulina.

A linha de ícones abaixo do cabeçalho mostra quais dados entram no cálculo (glicose, tendência, IOB, alvo temporário, COB). Tocar em um ícone inclui / exclui esse dado do cálculo; o ícone **(i)** mostra os números detalhados por trás do cálculo.

#### Combinações de COB e IOB e o que elas significam

* Por segurança, o dado IOB não pode ser desativado quando o COB está ativado, porque você poderia correr o risco de receber insulina demais, já que o **AAPS** não estaria considerando o que já foi administrado.
* Se você ativar COB e IOB, serão considerados os carboidratos não absorvidos que ainda não foram cobertos com insulina + toda a insulina administrada como TBR ou SMB.
* Se você ativar IOB sem COB, o **AAPS** considera a insulina já administrada, mas não a desconta dos carboidratos que ainda serão absorvidos. Isso leva a um aviso de "carboidratos faltando".
* Se você der bólus para **alimentos adicionais** logo depois de um bólus de refeição (por exemplo, uma sobremesa a mais), pode ser útil **desativar todos os dados de entrada**. Assim, só os novos carboidratos são adicionados, pois a refeição principal não será necessariamente absorvida, e a IOB não corresponderá exatamente ao COB logo após um bólus de refeição.
* Por segurança, um **alvo temporário** só é incluído no cálculo se você ativar esse dado manualmente.

(AapsScreens-section-j)=

### Seção J - Campos de entrada

No campo **Carboidratos**, você informa sua estimativa da quantidade de carboidratos, **em gramas**, para a qual quer dar bólus; os botões **+** abaixo dele adicionam carboidratos rapidamente. O **AAPS** só trabalha com gramas: se você conta em unidades de pão ou porções de troca (*por exemplo*, as trocas "CHO" do DAFNE), converta-as para gramas antes de registrá-las. Veja a [observação sobre unidades de pão](#your-aaps-profile-insulin-to-carbs-ratio) na página do perfil.

#### Tipo de carboidratos: pão, bolo ou pizza

Abaixo do campo **Carboidratos**, os botões **Pão**, **Bolo** e **Pizza** informam ao **AAPS** com que rapidez a refeição é absorvida. Com **Bolo** e **Pizza**, o bólus cobre só uma parte dos carboidratos agora, e o resto é adicionado mais tarde como eCarbs. Veja [Tipo de carboidratos: pão, bolo ou pizza](#AapsScreens-carbs-type) na página Carboidratos estendidos para as porcentagens e os horários.

A linha **Correção** serve para quando você quer modificar a dose final por algum motivo.

Só o campo **Carboidratos** fica sempre aberto. As outras linhas (**Correção**, **Tempo dos carboidratos**, **Glicose** e **Usar porcentagem**) ficam recolhidas: elas mostram o valor com os botões **-** / **+**, para você poder mudá-lo em pequenos passos. Toque na seta para abrir uma linha e digitar um valor, e toque de novo para fechar a linha. Isso evita digitar gramas no campo **Correção** por engano.

![Linhas recolhidas no Assistente de Bólus](../images/v4/Screens/bolus_wizard_bottom.png)

Toque em qualquer lugar da linha **Perfil** para abrir a lista dos seus perfis e depois toque em um nome para usar esse perfil neste cálculo.

![A lista de perfis no Assistente de Bólus](../images/v4/Screens/bolus_wizard_profile_list.png)

O campo **Tempo dos carboidratos** serve para o pré-bólus: assim você informa ao sistema que vai haver um atraso antes de os carboidratos chegarem. Você pode colocar um número negativo neste campo se estiver dando bólus para carboidratos passados.

**Definir alarme** (lembrete de refeição): quando um tempo dos carboidratos no futuro é informado, aparece um interruptor "**Definir alarme**" para lembrar você, na hora indicada, de comer os carboidratos que você registrou no **AAPS**:

![Definir alarme para carboidratos futuros](../images/v4/Screens/bolus_wizard_set_alarm.png)

O lembrete começa quando o bólus foi administrado. Enquanto ele está ativo, uma barra **Hora de comer** na tela principal faz a contagem regressiva, com **Parar** e **+5 min**. **+5 min** adia o fim da espera em cinco minutos, e a barra mostra o tempo total de espera. Quando chega a hora, o lembrete toca com seu próprio som, um suave timer de cozinha. Além de **Silenciar alarme** (a tela fica aberta) e **Silenciar e fechar**, a tela do alarme oferece **+5 min**, que inicia uma nova espera de cinco minutos. Depois que ele tocou, a barra mostra *O tempo acabou* com **+5 min** e **Dispensar**; **Silenciar e fechar** também remove a barra. Enquanto ele está ativo, uma notificação no telefone diz quando o lembrete vai tocar, por exemplo *Toca às 19:25*, e mostra o tempo restante no cabeçalho; o relógio não mostra esta notificação uma segunda vez. A barra e o alarme também são mostrados no **AAPSClient** e no [relógio](#WearOsSmartwatch-wizard-carb-time). O lembrete não cria um timer no app de relógio do seu telefone. Se o Android não permitir que o **AAPS** defina alarmes, o assistente pede que você permita *Alarmes e lembretes* para o **AAPS** nas configurações do Android. O sino não é oferecido para um horário dos carboidratos no passado.

![A barra Hora de comer na tela principal, com +5 min e Parar](../images/main/main_eat_reminder_bar.png)

![A tela do alarme Hora de comer: +5 min, Silenciar alarme, Silenciar e fechar](../images/main/eat_reminder_alarm.png)

O campo **Glicose** normalmente já vem preenchido com a última leitura do seu CGM. Se você não tiver um CGM funcionando, ele ficará em branco. Quando a leitura é recente, a linha **Glicose** fica recolhida. O campo acompanha as novas leituras enquanto o assistente está aberto, até que você mesmo o altere.

O botão de resultado na parte de baixo mostra o bólus proposto; ao tocar nele, é pedida uma confirmação antes de qualquer insulina ser administrada. Enquanto a confirmação está aguardando, o loop não dá nenhum SMB, para que o bólus que você confirmar continue correto. Se um SMB estiver sendo administrado nesse momento, **OK** espera até ele terminar.

Bom saber:

* Se o bólus calculado for maior que o seu **[Bólus máximo](#Preferences-maximum-bolus)**, ele é reduzido ao bólus máximo, e a confirmação mostra o aviso "Restrição de bólus aplicada". Já um [Assistente rápido](../DailyLifeWithAaps/QuickWizards.md) é recusado.
* Quando o bólus é apenas registrado (por exemplo, enquanto a bomba está desconectada), o aviso "**Bólus será apenas registrado (não administrado pela bomba)**" fica no topo do diálogo, também quando você rola a tela.
* Um bólus que você dá manualmente tem prioridade sobre um [SMB](#Open-APS-features-super-micro-bolus-smb) que está esperando para ser administrado: o SMB é descartado e o loop calcula de novo. Se um SMB estiver sendo administrado neste momento, seu bólus é recusado com a mensagem "Um SMB está sendo administrado agora. Tente novamente quando ele terminar." Nenhuma insulina é administrada, e os carboidratos registrados com esse bólus não são salvos: espere um momento e registre-os de novo.

(AapsScreens-wrong-cob-detection)=

#### Detecção errada de COB

![Absorção lenta de carboidratos](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Se você vir o aviso acima depois de usar o Assistente de Bólus, o **AAPS** detectou que o valor de COB calculado pode estar errado. Por isso, se você quiser dar bólus de novo depois de uma refeição anterior com COB, tenha cuidado com uma superdosagem!

Para mais detalhes, veja as dicas na [página Cálculo do COB](#CobCalculation-detection-of-wrong-cob-values).

Procurando a aba **Ações** do **AAPS** 3.x? As funções dela foram para a tela principal, o painel **Gerenciar** e a barra de acesso rápido: veja [Para onde foi a aba Ações?](#screens-action-tab).

(aaps-screens-careportal)=

## Registros do CarePortal

As idades e os níveis mostrados na [linha de status](#screens-sensor-level-battery) (sensor, insulina, cânula, bateria da bomba) se baseiam em registros do CarePortal: **Purgar/Preencher** (registra trocas do local da bomba e do cartucho de insulina), **Inserção do sensor** e **Troca de Bateria da Bomba**.

Você pode registrá-los no painel de status expandido da tela principal, no painel **Gerenciar** ou com botões de [acesso rápido](../DailyLifeWithAaps/QuickLaunch.md).

**Purgar/Preencher** registra uma troca do local da bomba e/ou do cartucho de insulina, e pode administrar uma quantidade de purga:

![Diálogo Purgar/Preencher](../images/dialogs/prime_fill.png)

**Inserção do sensor** e **Troca de Bateria da Bomba** só pedem a hora do evento:

![Diálogo Inserção do sensor](../images/dialogs/sensor_insert.png)

![Diálogo Troca de Bateria da Bomba](../images/dialogs/pump_battery_change.png) Os registros de exercício, anúncio, pergunta e anotação seguem o CarePortal do Nightscout e são formas especiais de anotações.

No painel **Gerenciar**, role para baixo e toque em **CarePortal** para mostrar estes registros: **Verificação BG**, **Anotação**, **Exercício**, **Pergunta** e **Anúncio**.

![Seção CarePortal do painel Gerenciar](../images/v4/Screens/manage_sheet_careportal.png)

**Verificação BG**, **Pergunta** e **Anúncio** permitem informar um valor de glicose (de um medidor, do sensor ou de outra fonte), uma anotação e a hora do evento. Em **Pergunta** e **Anúncio**, a linha de glicose fica recolhida e mostra o tipo de medição ao lado do valor: se você mudar o valor, o tipo muda de **Sensor** para **Medidor**.

![Pergunta com a linha de glicose recolhida](../images/dialogs/careportal_question.png)

![Diálogo Verificação BG](../images/dialogs/careportal_bg_check.png)

**Anotação** e **Exercício** permitem informar uma duração (uma linha recolhida: use **-** / **+**, ou toque na seta para digitá-la), uma anotação e a hora do evento:

![Diálogo Exercício](../images/dialogs/careportal_exercise.png)

Em todos esses diálogos (**Purgar/Preencher**, **Inserção do sensor**, **Troca de Bateria da Bomba** e os registros do CarePortal), a hora do evento usa a mesma linha **Hora** do [diálogo de insulina](#aaps-screens-buttons-insulin) e do Assistente de Bólus: use **-** / **+** para mudar a hora em passos de 5 minutos (até uma semana para trás e 12 horas para frente), ou toque na seta para escolher qualquer data e hora.

## Rotação do local

**Gerenciar → Rotação do local** registra em um mapa do corpo onde cada cânula e cada sensor foram colocados, para você poder fazer o rodízio dos locais: veja [Rotação do local](#Aapsscreens-site-rotation) na página Bombas e cânulas.

A **TDD** (dose diária total) e a regra prática da relação basal/bólus são explicadas na [aba Insulina das Estatísticas](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Insulina

![Tela de insulina](../images/manage/insulin_profile.png)

**Gerenciar → Configurações de insulina** mostra e gerencia suas configurações de insulina. Cada configuração aparece em um cartão com o **tempo de pico** e a **[DIA](#Config-Builder-insulin-dia)**; a que está em uso é marcada como **ATIVO**. Abaixo do cartão você vê a curva de atividade. Você pode editar o apelido, o pico e a DIA de qualquer configuração, exceto a ativa: para mudar a insulina que você usa, [adicione uma nova configuração e ative-a](#Config-Builder-insulin-change-active).

Veja [Duração da ação da insulina](#Config-Builder-insulin-dia) para saber mais sobre o que ela é e como defini-la.

## Status da bomba

![Tela de status da Bomba virtual](../images/v4/Pumps/virtual_pump_screen.png)

**Gerenciar → Bomba** (ou **Configuração → Bomba → Abrir plugin**) mostra o status da sua bomba: última conexão, taxa basal base, bateria, reservatório...

* As informações mostradas dependem do modelo da sua bomba.
* Veja a [página de bombas](../Getting-Started/CompatiblePumps.md) para mais detalhes.

## Loop, AMA / SMB

**Configuração → Loop → Abrir plugin** (e **Configuração → APS → Abrir plugin**) mostram detalhes sobre os cálculos do algoritmo e por que o **AAPS** age como age: última execução, o pedido resultante e as restrições. A tela **Loop** lista só as restrições que de fato limitaram a taxa basal temporária ou o SMB administrado (e por que o loop fechado não é permitido, se for o caso); a tela **APS** lista todas as restrições que entraram no cálculo.

Os cálculos são feitos cada vez que o sistema recebe uma nova leitura do CGM.

Para mais detalhes, veja a [seção APS da página Configuração](#Config-Builder-aps).

(aaps-screens-profile)=

## Perfil

![Perfil](../images/screens/Screenshots_Profile.png)

**Gerenciar → Perfil** (ou um toque no nome do perfil na tela principal) abre a tela Perfil: seus perfis como um carrossel de cartões que você desliza, com botões para adicionar, editar, clonar, apagar e **ativar** um perfil.

O perfil contém as informações das suas configurações individuais de diabetes. Veja a página detalhada **[Perfil](../SettingUpAaps/YourAapsProfile.md)** para mais informações.

## Automação

![Automação](../images/v4/Screens/automation_overview.png)

**Gerenciar → Automação** lista suas regras de automação. Veja a página dedicada [aqui](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Configuração → Comunicação → NSClientV3 → Abrir plugin** mostra o status da conexão com seu site do Nightscout: URL, status do websocket, fila e um registro da atividade de sincronização.

As configurações podem ser alteradas nas [configurações do NSClient](#Preferences-nsclient).

Para resolver problemas, veja esta [página](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Fonte de BG - xDrip, BYODA...

![Tela da fonte de BG](../images/screens/Screenshots_BGSource.png)

**Configuração → Fonte de BG → Abrir plugin** mostra o histórico das leituras do CGM e oferece a opção de remover leituras em caso de falha (por exemplo, falsas leituras baixas por compressão) ou de leituras duplicadas.

## Histórico de tratamentos

Abra o **menu** (☰) e escolha **Histórico de tratamentos** para ver, verificar e corrigir tudo o que o **AAPS** registrou: carboidratos e bólus, basais temporárias, alvos temporários, trocas de perfil, registros do CarePortal, mudanças do modo do loop e ações do usuário. Veja [Histórico de tratamentos](#aaps-screens-treatments) na página Revisando seus dados.

## Navegador do histórico

![Navegador do histórico](../images/v4/Screens/history_browser.png)

Abra o **menu** (☰) e escolha **Navegador do histórico**.

Permite voltar no histórico do **AAPS**. Veja a página dedicada [Revisando seus dados > Navegador do histórico](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Estatísticas

![Estatísticas](../images/v4/Screens/statistics.png)

Abra o **menu** (☰) e escolha **Estatísticas**.

Mostra estatísticas sobre sua dose diária total, o tempo no intervalo, seu perfil de glicose ao longo do dia (AGP) e o padrão do seu ciclo de insulina, em quatro abas. Veja a página dedicada [Revisando seus dados > Estatísticas](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Assistente de perfil

Abra o **menu** (☰) e escolha **Assistente de perfil**.

![Assistente de perfil](../images/screens/profile_helper.png)

O Assistente de perfil permite comparar perfis e gerar perfis iniciais para crianças. Veja [Seu perfil do AAPS](../SettingUpAaps/YourAapsProfile.md) — seções [Criar um perfil do zero para uma criança](#your-aaps-profile-profile-from-scratch-for-a-kid) e [Comparar dois perfis](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Widgets da tela inicial

O **AAPS** oferece cinco widgets que você pode adicionar à tela inicial do seu telefone, para ver seus dados sem abrir o app. Veja a página dedicada [Widgets da tela inicial](../DailyLifeWithAaps/Widgets.md).

![Widgets do AAPS na tela inicial](../images/widgets/home_widgets_full_circle_small.png)