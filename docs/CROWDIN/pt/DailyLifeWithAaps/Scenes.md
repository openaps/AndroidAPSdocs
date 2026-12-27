(scenes)=
# Cenas (predefinições para situações)

Uma **cena** é uma predefinição com nome que aplica um **conjunto de ações de uma só vez** — por exemplo, uma predefinição *Sono*, *Exercício* ou *Dia de doença* que troca o seu perfil, define um alvo temporário, liga ou desliga o SMB e adiciona uma nota do Careportal com um único toque, opcionalmente durante um tempo definido.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## O que é uma cena

Em vez de alterar várias coisas à mão sempre que surge uma situação que se repete, configure-as uma vez como cena e ative-a com um toque. Uma cena pode juntar qualquer uma destas ações:

- **Troca de Perfil** — troca o perfil e/ou ajusta-o por uma percentagem (p. ex. 70 %).
- **Alvo Temporário** — define um alvo temporário (p. ex. *Atividade*, *Comer Brevemente* ou um valor personalizado).
- **SMB ligado/desligado** — liga ou desliga os super micro bólus enquanto a cena está ativa. A cena não altera a sua definição **Ativar SMB**: enquanto está em curso, é a cena que decide, e a definição volta a aplicar-se quando a cena terminar.
- **Modo do loop** — altera o modo de funcionamento (p. ex. para um modo mais conservador).
- **Nota do Careportal** — regista um evento (p. ex. *Exercício*, *Doença*) para que apareça no gráfico e no Nightscout.

Uma cena também tem uma **duração** — um tempo fixo (minutos/horas/dias) ou *Indefinida (fim manual)* — e uma **ação final** que é executada quando termina: uma **notificação**, ou pode **encadear** outra cena (por exemplo *Dia de doença → Exercício*).

---

## Gerir cenas

Abra **Gerir → Cenas** para ver, criar, editar, ativar/desativar e reordenar as suas cenas.

![O ecrã de gestão de Cenas](../images/v4/Scenes/scenes_list.png)

Cada cartão de cena mostra:

- uma **caixa de seleção** para ativar/desativar a cena,
- um **ícone** e um **nome**,
- um resumo — *«N ações, duração»* — e a **→ cena encadeada**, se encadear outra cena,
- e três botões: **▶ ativar**, **✏️ editar**, **🗑️ eliminar**.

Toque no botão **+** para criar uma nova cena.

---

## Criar ou editar uma cena

### Começar a partir de um modelo

Para **criar** uma cena, toque no botão **+** no ecrã Cenas. O primeiro passo é **Começar a partir de um modelo**: escolha uma cena pronta para uma situação comum — *Exercício*, *Dia de doença*, *Dia de doença — Vómitos*, *Sono*, *Noite após exercício*, *Antes da refeição*, *Álcool*, *Condução*, *Banho*, *Fase lútea*, *Tempo quente*, *Procedimento médico* — ou comece a partir de uma cena *Em branco*. Cada modelo **preenche previamente as ações recomendadas** e pode ajustar tudo nos passos seguintes. Por exemplo, o modelo *Sono* dura 8 horas e define um alvo temporário: seleciona a sua predefinição de alvo temporário *Personalizado*, se a tiver; caso contrário, escolhe uma predefinição no passo *Alvo Temporário*.

![«Começar a partir de um modelo» — escolha um ponto de partida](../images/v4/Scenes/templates_picker.png)

Depois de escolher um modelo, é explicado o seu objetivo — *quando* e *porquê* o usar — antes de continuar:

![A explicação de um modelo](../images/v4/Scenes/template_explanation.png)

### Percorrer as ações

O resto do editor é um assistente curto, **passo a passo**. Cada passo é um tipo de ação com um interruptor *«Incluir … na cena»* — ligue-o só para as ações que quer que esta cena execute e deixe as outras desligadas.

![O editor de cenas — o passo Troca de Perfil](../images/v4/Scenes/scene_editor.png)

Percorra os passos com **Seguinte**/**Voltar**: *Troca de Perfil*, *Alvo Temporário*, *SMB*, *Modo do loop*, *Nota do Careportal*, depois a **duração**, a **ação final** (notificar ou encadear outra cena) e, por fim, o **nome e ícone** da cena. Guarde quando terminar. (Para **editar** uma cena existente, toque no seu botão **✏️** — entra diretamente nestes passos.)

Cada passo começa com uma explicação curta do que a ação faz. Os passos são assim, aqui com o modelo *Exercício*:

**Alvo temporário** — introduza o valor do alvo. Os botões **Carregar alvo de** por baixo copiam o alvo de uma das suas predefinições de alvo temporário. A cena guarda o seu próprio valor: se alterar a predefinição mais tarde, a cena não muda.

![O passo Alvo Temporário](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — ative ou desative o SMB enquanto a cena está ativa:

![O passo SMB](../images/v4/Scenes/scene_editor_step4.png)

**Modo de funcionamento** — opcionalmente, altere o modo do loop:

![O passo Modo de funcionamento](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — o tipo de evento e a nota a registar:

![O passo Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Duração** — quanto tempo a cena fica ativa; 0 significa até que a termine por si:

![O passo Duração](../images/v4/Scenes/scene_editor_step7.png)

**Cena seguinte** — opcionalmente, a cena que começa quando esta termina:

![O passo Cena seguinte](../images/v4/Scenes/scene_editor_followup.png)

**Cena** — o nome e o ícone. Prima **Terminar** para guardar:

![O passo do nome e do ícone](../images/v4/Scenes/scene_editor_step9.png)

---

## Ativar uma cena

Ative uma cena a partir da lista **Cenas** (o botão **▶**) ou a partir da entrada **Cenas** da navegação inferior. No painel **Cenas** da navegação inferior, cada cena mostra o mesmo resumo que na lista Cenas, e o **lápis** no topo do painel abre **Gerir → Cenas** para criar ou editar as suas cenas.

![O painel Cenas da navegação inferior](../images/v4/Scenes/scenes_sheet.png)

Se a [proteção do bólus](#Preferences-protection) estiver ativa, o **AAPS** pede-a antes de uma cena começar ou terminar. Para alterar uma cena, é necessária a [proteção das definições](#Preferences-settings-protection).

Antes de qualquer coisa ser aplicada, recebe uma **confirmação** que lista exatamente o que a cena vai fazer, para que a possa rever:

![Confirmação da ativação da cena, com a lista das ações incluídas](../images/v4/Scenes/scene_confirmation.png)

Se a cena encadear outra cena, a confirmação termina com **→** e o nome dessa cena seguinte, tal como aparece na lista Cenas.

Quando inicia a cena a partir da entrada **Cenas** da navegação inferior, a confirmação é uma janela mais simples com a mesma lista de ações. Prima **OK** para ativar:

![Confirmação da cena quando iniciada a partir da navegação inferior](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Depois de confirmar, as ações são aplicadas e a **cena ativa** aparece no topo do ecrã principal com um botão **Terminar cena**. Se a cena encadear outra cena, a faixa também indica o nome dessa cena seguinte:

![A faixa da cena ativa no ecrã principal, com o botão Terminar cena](../images/v4/Scenes/scene_active_banner.png)

As ações da cena mantêm-se em vigor até:

- a sua **duração** terminar (a **ação final** é executada — uma notificação, ou o encadeamento na cena seguinte), ou
- tocar em **Terminar cena** para a terminar manualmente. Se a cena encadear outra cena, tem duas opções: **Saltar para** a cena seguinte (a cena ativa termina e a cena seguinte começa já), ou **Terminar cena** (a cena ativa termina e a cena seguinte não começa).

Uma cena sem cena seguinte apenas pede que confirme:

![Janela Terminar cena](../images/v4/Scenes/scene_end_dialog.png)

Terminar uma cena **reverte** as alterações que ela fez (por exemplo, a troca de perfil e o alvo temporário que iniciou). A caixa de diálogo **Terminar cena** mostra o que vai ser desfeito, por exemplo *Cancelar alvo temporário*, *Reverter a alteração de perfil*, *Reativar SMB* ou *Cancelar a alteração do modo de funcionamento*. As entradas do Careportal criadas pela cena ficam: a caixa de diálogo diz então *As entradas do CarePortal não serão revertidas*. A confirmação pergunta *Terminar a cena "..." e reverter as alterações?* e mostra o que vai ser desfeito, uma linha por alteração: por exemplo *Cancelar alvo temporário*, *Reverter a alteração de perfil*, *Reativar SMB* ou *Cancelar a alteração do modo de funcionamento*. As notas do Careportal ficam: a lista termina então com *As entradas do CarePortal não serão revertidas*. Recebe a mesma confirmação quer termine a cena a partir do banner no ecrã principal, quer a partir do ecrã Cenas.

Enquanto uma cena está ativa, o painel **Cenas** da navegação inferior continua disponível para iniciar outra cena:

![O painel Cenas enquanto uma cena está ativa](../images/v4/Scenes/scenes_sheet_active.png)

Quando a duração termina por si, as alterações são revertidas de imediato e a faixa muda para **Cena terminada** com um botão **Fechar**. Fechar apenas remove a faixa do ecrã — a cena em si já terminou, por isso as regras de automatização e uma cena encadeada continuam sem esperar por isso.

(scenes-change-running)=
### Alterar a cena em curso

Não precisa de terminar uma cena para a ajustar. Enquanto uma cena está em curso, um cartão no topo do painel **Cenas** mostra o que ela faz agora: a **percentagem do perfil**, o **alvo**, o **SMB** e a hora do **fim**. Para abrir o painel, toque em **Cenas** na navegação inferior ou toque na faixa da cena no ecrã principal.

- Altere um valor com **−** e **+**. A percentagem do perfil muda em passos de 5. Um valor alterado é mostrado na cor de destaque.
- Toque em **Aplicar**. Tal como quando inicia uma cena, recebe uma confirmação que lista a alteração antes de qualquer coisa ser aplicada.
- **Terminar** termina a cena.

Um valor que a cena não define mostra o que se aplica agora. Se o alterar, passa a fazer parte da cena e termina com ela. Uma cena sem fim mostra *Até a terminar*: não é possível mudar a hora do seu fim. Alterar o fim não envia nada de novo para a bomba; uma cena seguinte muda de hora com o novo fim.

(scenes-ongoing)=
### A cena Em curso

Quando nenhuma cena está em curso, o cartão no topo do painel **Cenas** chama-se **Em curso** (*Alterar durante algum tempo a percentagem do perfil, o alvo ou o SMB*). Toque nele para o abrir, defina os valores que quer e a hora do fim e depois toque em **Iniciar**. Isto inicia uma cena feita só com estes valores:

- Não é guardada na sua lista de cenas.
- Tem sempre um fim. O cartão propõe um fim daqui a uma hora; mude-o conforme precisar.
- Depois de iniciada, comporta-se como qualquer outra cena: pode alterá-la ou terminá-la no mesmo cartão.

Por causa da cena Em curso, o botão **Cenas** da navegação inferior aparece mesmo que não tenha criado nenhuma cena.

(scenes-locks)=
### O que não pode alterar enquanto uma cena está em curso

Uma cena em curso controla o alvo temporário e o perfil, para que o seu fim possa desfazer o que ela definiu. Enquanto uma cena está em curso:

- Uma **troca de perfil** ou um **alvo temporário** feitos à parte são recusados, com a mensagem *A cena "…" está em curso. Faça a alteração na cena ou termine primeiro a cena.* É igual a partir do telefone, do **AAPSClient**, dos comandos SMS e do relógio. Em vez disso, altere o valor na cena (veja acima) ou termine a cena.
- No ecrã principal, um toque no perfil ou no alvo abre o painel **Cenas** em vez do ecrã Perfil ou Alvo temporário.
- Um alvo temporário **Hipo** é sempre permitido, e terminá-lo também. Enquanto um alvo temporário Hipo está ativo, o alvo no ecrã principal abre o ecrã Alvo temporário, como de costume.
- Um bólus com um alvo temporário *Comer Brevemente* continua a ser dado. Só o alvo temporário não é definido, e a confirmação diz *Alvo temporário não definido: a cena "…" está em curso*.
- O [Autoajuste](../AdvancedOptions/Autotune.md) guarda o seu perfil ajustado, mas espera com a troca de perfil até a cena ter terminado.
- O **modo de funcionamento** e a definição **Ativar SMB** não estão bloqueados. Por baixo de **Ativar SMB**, uma nota diz-lhe quando é uma cena que decide sobre o SMB, por exemplo *A cena Exercício desliga o SMB. Esta definição volta a aplicar-se quando a cena terminar.* Quando uma cena desliga o SMB, o resultado do loop diz *SMB desligado pela cena …*. Uma cena também pode ligar o SMB, mas os seus objetivos, a sua bomba, o modo de funcionamento e a IA máxima ainda podem impedir o SMB.

---

## Acionar cenas a partir da Automatização

Uma cena não tem de ser iniciada à mão — a **Automatização** pode executá-la por si. Quando adiciona uma ação a uma regra de automatização (**Gerir → Automatização**), a lista de ações tem uma categoria **Cenas**:

- **Executar cena** — ativa uma cena quando as condições da regra são cumpridas (por exemplo, a uma hora definida, quando chega a um local ou quando a glicose passa um limiar).
- **Parar cena** — termina uma cena antes de a sua duração acabar, por exemplo quando sai de um local. Só termina a cena selecionada se essa for a cena que está em curso agora, e não inicia a cena seguinte.
- **Ativar cena** / **Desativar cena** — torna uma cena disponível (ou indisponível) sem a ativar.

![As ações «Cenas» na lista de ações da Automatização](../images/v4/Scenes/automation_scene_action.png)

A Automatização também pode **reagir a** uma cena: a lista de condições inclui uma condição **Cena**, para que uma regra só seja executada enquanto uma determinada cena está ativa. Junto com a **ação final** de uma cena (reverter, notificar ou encadear outra cena), isto permite que as cenas comecem, continuem e terminem automaticamente.

Enquanto uma cena está em curso, as ações da Automatização que iniciam ou param um alvo temporário, trocam o perfil ou alteram a percentagem do perfil não são executadas, porque é a cena que controla estes valores. Para deixar uma só regra mudar de uma cena para a seguinte, ou definir um alvo temporário depois de uma cena, ponha **Parar cena** em primeiro lugar na lista de ações da regra — veja [a ordem das ações](#Automations-order-of-actions).

---

## Cenas com telefone principal/cliente e um relógio

A **cena ativa é sincronizada** entre todos os seus dispositivos emparelhados — ative-a num telefone e os outros também a mostram.

Um **cliente** emparelhado (**AAPSClient**) também pode ativar, alterar ou terminar uma cena, e iniciar a cena Em curso: o pedido é enviado para o **telefone principal**, que cria a confirmação e o aplica no seu próprio estado. Isto precisa da [função](#client-master-control-roles) *Cuidador* ou superior, e da mesma versão do **AAPS** nos dois telefones. Veja [Controlo principal ↔ cliente](../RemoteFeatures/ClientMasterControl.md) para saber como funciona.

(scenes-from-watch)=
### A partir de um relógio Wear OS

As cenas estão disponíveis num **relógio Wear OS** como um **mosaico Cena**. Deslize até ao mosaico **Cena** no carrossel de mosaicos do relógio (adicione-o primeiro a partir da lista de mosaicos do carrossel, se ainda não estiver lá) e toque na cena que quer iniciar:

![O mosaico Cena num relógio Wear OS](../images/v4/Scenes/scene_watch_tile.png)

O mosaico tem quatro posições. Por predefinição, cada posição é preenchida **automaticamente** com a próxima das suas cenas ativadas, pela ordem que têm no telefone. Para escolher por si, **mantenha o dedo premido no mosaico** e abra as suas definições: para cada uma das quatro posições pode manter **Automático**, fixar uma **cena específica** ou selecionar **Nenhum** para deixar a posição vazia. Uma posição fixada a uma cena que entretanto foi eliminada ou desativada mostra **Indisponível** — escolha outra cena para essa posição.

O relógio mostra então uma confirmação — toque em **✓** para ativar, ou deslize para trás para cancelar:

![Confirmar uma cena no relógio](../images/v4/Scenes/scene_watch_confirm.png)

Tal como num cliente, **o telefone principal cria a confirmação e executa a cena**; o relógio apenas transmite o pedido (através do telefone cliente, se o relógio estiver emparelhado com um cliente).

Enquanto uma cena está em curso — ou a sua faixa **Cena terminada** ainda aparece no telefone — o mosaico mostra um botão **Terminar** com o nome da cena por baixo. Toque nele para terminar a cena ativa, ou para remover a faixa que ficou, a partir do seu pulso.

Se a cena em curso encadear outra cena, o mosaico também mostra um botão **Saltar** com o nome da cena seguinte por baixo. São as mesmas duas opções que no telefone:

- **Terminar** — a cena ativa termina. A confirmação indica que a cena seguinte não vai começar.
- **Saltar** — a cena ativa termina e a cena seguinte começa já. A confirmação indica o nome das duas cenas.

O [ecrã Estado do loop](#WearOsSmartwatch-loop-status) do relógio também mostra a cena ativa, o tempo que falta e a cena seguinte.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
