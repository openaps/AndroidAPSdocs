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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![O painel Cenas enquanto uma cena está ativa](../images/v4/Scenes/scenes_sheet_active.png)

Quando a duração termina por si, as alterações são revertidas de imediato e a faixa muda para **Cena terminada** com um botão **Fechar**. Fechar apenas remove a faixa do ecrã — a cena em si já terminou, por isso as regras de automatização e uma cena encadeada continuam sem esperar por isso.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Acionar cenas a partir da Automatização

Uma cena não tem de ser iniciada à mão — a **Automatização** pode executá-la por si. Quando adiciona uma ação a uma regra de automatização (**Gerir → Automatização**), a lista de ações tem uma categoria **Cenas**:

- **Executar cena** — ativa uma cena quando as condições da regra são cumpridas (por exemplo, a uma hora definida, quando chega a um local ou quando a glicose passa um limiar).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Ativar cena** / **Desativar cena** — torna uma cena disponível (ou indisponível) sem a ativar.

![As ações «Cenas» na lista de ações da Automatização](../images/v4/Scenes/automation_scene_action.png)

A Automatização também pode **reagir a** uma cena: a lista de condições inclui uma condição **Cena**, para que uma regra só seja executada enquanto uma determinada cena está ativa. Junto com a **ação final** de uma cena (reverter, notificar ou encadear outra cena), isto permite que as cenas comecem, continuem e terminem automaticamente.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Cenas com telefone principal/cliente e um relógio

A **cena ativa é sincronizada** entre todos os seus dispositivos emparelhados — ative-a num telefone e os outros também a mostram.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Veja [Controlo principal ↔ cliente](../RemoteFeatures/ClientMasterControl.md) para saber como funciona.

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
