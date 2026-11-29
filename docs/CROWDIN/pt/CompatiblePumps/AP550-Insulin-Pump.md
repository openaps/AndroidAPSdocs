# Bomba de insulina AP550

_Bomba de insulina uAP 550S_

_Estas instruções servem para configurar o AAPS e a sua bomba, se usar a uAP 550S. O controlador comunica com a bomba por Bluetooth LE._

A bomba funciona com **pilhas AAA** normais.

(AP550-Insulin-Pump-pairing-pump)=
## Emparelhar a bomba

* No ecrã inicial do AAPS, prima o menu (três linhas) no canto superior esquerdo e vá a **Configuração**.
* Na secção da bomba, selecione **AP550**. ![Configuração do AAPS para a AP550](../images/AP550/configureBuilder.jpg)
* Abre-se o ecrã de resumo da AP550. Toque no cartão de ligação que diz **«Bomba de insulina não associada»**. Também pode premir o botão **«Emparelhar»** em baixo

  ![Resumo da AP550, não emparelhada](../images/AP550/unbound.jpg)

* O assistente de emparelhamento começa. Pode encontrar a bomba de duas formas:

  1. **Procurar** — o assistente procura bombas próximas durante 15 segundos e mostra-as por nome e número de série (o número de série da bomba está na etiqueta da parte de trás). Toque na sua bomba na lista.
  2. **Código QR** — toque em «Ler código QR» e aponte a câmara para o código QR na **parte de trás da bomba**. O código QR contém o modelo e o número de série. Depois, o AAPS procura até encontrar a bomba com este número de série.

  ![Assistente de emparelhamento da AP550, procura](../images/AP550/pair.jpg)

* O AAPS liga-se à bomba («O Bluetooth está a ligar...»).
* **Introduza o código de emparelhamento de 6 dígitos que aparece na bomba.** Também tem de confirmar o código na bomba. Funciona como um emparelhamento Bluetooth normal, por exemplo entre o telefone e o rádio do carro. ![AP550, introduzir o código de emparelhamento](../images/AP550/Enter_pairing_code.jpg)
* Se o código estiver errado, pode tentar mais uma vez. Depois de um segundo código errado, a ligação cai e começa de novo no passo de procura.
* Quando o emparelhamento tem sucesso, aparece «Emparelhamento da bomba concluído». Prima OK para voltar ao resumo.

## Utilizar a bomba

A senha predefinida para entrar no menu da bomba é **211**.


### Desbloquear a bomba

1. **Toque duas vezes no círculo do ecrã** para acordar o ecrã.
2. Toque no **botão de desbloqueio**.
3. **Deslize para cima** para desbloquear. ![AP550, desbloquear a bomba](../images/AP550/unlock_the_pump.jpg)

### Botões da bomba

A tabela abaixo mostra os botões comuns da bomba AP550 e o que faz cada um. Uma imagem pode mostrar vários botões ao mesmo tempo; nesse caso, a imagem ocupa várias linhas e cada botão tem a sua própria linha de descrição.

<table>
  <tr>
    <th>Botão</th>
    <th>Descrição</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="botões"></td>
    <td>1: Stop pump Injection (parar a injeção da bomba)</td>
  </tr>
  <tr><td>2: bolus (bólus)</td></tr>
  <tr><td>3: basal (basal)</td></tr>
  <tr><td>4: Change the infusion set (trocar o conjunto de infusão)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="botões"></td>
    <td>1: Settings (definições)</td>
  </tr>
  <tr><td>2: History (histórico)</td></tr>
  <tr><td>3: Device Info (informação do dispositivo)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menu basal"></td>
    <td>1: Normal Basal Rate (taxa basal normal)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (taxa basal temporária)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="botões"></td>
    <td>1: Definir uma basal temporária em percentagem.</td>
  </tr>
  <tr><td>2: Definir uma basal temporária como taxa</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="botões"></td>
    <td>1: Manual Bolus (bólus manual)</td>
  </tr>
  <tr><td>2: Preset Bolus (bólus predefinido)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="botões"></td>
    <td>1: Alarm (alarme)</td>
  </tr>
  <tr><td>2: Time (hora)</td></tr>
  <tr><td>3: Infusion (infusão)</td></tr>
  <tr><td>4: Wireless (sem fios)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="botões"></td>
    <td>1: Bolus Settings (definições de bólus)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (limite de reservatório baixo)</td></tr>
  <tr><td>3: Max basal (basal máxima)</td></tr>
  <tr><td>4: Max bolus (bólus máximo)</td></tr>

</table>

### Trocar o reservatório e o conjunto de infusão

O botão **Change the infusion set** (trocar o conjunto de infusão) do menu principal é usado sempre que a linha de administração tem de ser aberta. Há duas situações:

* a insulina do reservatório acabou e o reservatório tem de ser trocado por um novo:

  ![AP550, trocar o reservatório, passos 1 a 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, trocar o reservatório, passos 4 a 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, trocar o reservatório, passos 7 a 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, trocar o reservatório, passos 10 a 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, trocar o reservatório, passos 13 e 14](../images/AP550/rewind_change_reservoir_5.jpg)

* o conjunto de infusão (tubo e cânula) tem de ser trocado:

  ![AP550, só purgar, passos 1 a 3](../images/AP550/prime_only_1.jpg)

  ![AP550, só purgar, passos 4 a 6](../images/AP550/prime_only_2.jpg)

  ![AP550, só purgar, passos 7 a 9](../images/AP550/prime_only_3.jpg)

  ![AP550, só purgar, passos 10 a 12](../images/AP550/prime_only_4.jpg)


### Alarmes da bomba

A bomba mostra um ecrã de alarme quando algo precisa da sua atenção. A imagem abaixo mostra os alarmes como aparecem na bomba, com os botões que pode premir. Cada alarme é explicado na tabela.


<table>
  <tr>
    <th>Alarme</th>
    <th>Significado / o que fazer</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmes da bomba"></td>
    <td><strong>H1 Pump battery empty</strong> (pilhas da bomba vazias) — as pilhas AAA estão vazias. Troque-as imediatamente.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (motor da bomba anormal) — a bomba detetou uma avaria no motor. Deixe de usar a bomba e contacte o seu fornecedor.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insulina esgotada) — a insulina acabou. Não é possível terminar a administração.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (oclusão) — o tubo ou a cânula estão bloqueados. Verifique o conjunto de infusão e troque-o, se for preciso.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (reservatório vazio) — não foi detetado nenhum reservatório.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (tubo solto) — o tubo soltou-se. Volte a ligar ou troque o conjunto de infusão.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (pilhas fracas) — as pilhas estão quase vazias. Troque-as em breve.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (insulina insuficiente) — a insulina que resta está abaixo do limite de alarme.</td></tr>
</table>

### Avisos da bomba

Além dos alarmes, a bomba também mostra **avisos**: ecrãs curtos que pedem para confirmar uma ação ou que informam sobre o estado da bomba. A tabela abaixo mostra cada ecrã de aviso e explica o que significa.


<table>
  <tr>
    <th>Aviso</th><th>Significado</th>
    <th>Aviso</th><th>Significado</th>
    <th>Aviso</th><th>Significado</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="aviso 1"></td>
    <td>O dispositivo esteve desligado durante demasiado tempo. Acerte a hora outra vez.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="aviso 2"></td>
    <td>O valor é maior do que o máximo. Introduza-o outra vez.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="aviso 3"></td>
    <td>Foram administradas ** U há ** minutos.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="aviso 4"></td>
    <td>Pode ser administrado no máximo ** U neste bólus.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="aviso 5"></td>
    <td>Foi atingido o limite de bólus de 4 horas: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="aviso 6"></td>
    <td>Foi atingido o limite diário de bólus: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="aviso 7"></td>
    <td>Bólus interrompido. Verifique o registo.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="aviso 8"></td>
    <td>Não é possível retomar a administração com o alarme atual.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="aviso 9"></td>
    <td>Bólus em curso. Não é permitido trocar o conjunto de infusão.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="aviso 10"></td>
    <td>Basal temporária em curso. Não é permitido trocar o conjunto de infusão.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="aviso 11"></td>
    <td>Bólus em curso. Não é permitido editar.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="aviso 12"></td>
    <td>Basal temporária em curso. Não é permitido editar.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="aviso 13"></td>
    <td>A dose é 0. Não é possível definir.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="aviso 14"></td>
    <td>Administração em pausa. Vá ao ecrã inicial para retomar a administração.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="aviso 15"></td>
    <td>Todas as administrações estão em pausa. Não é permitido editar.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="aviso 16"></td>
    <td>Não é uma pilha nova.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="aviso 17"></td>
    <td>Troque a pilha.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="aviso 18"></td>
    <td>Acerte a hora outra vez.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="aviso 19"></td>
    <td>Volte a definir os parâmetros da bomba de insulina.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="aviso 20"></td>
    <td>Há uma operação por terminar.</td>
  </tr>
</table>

## Ecrã de resumo

O ecrã de resumo da AP550 mostra o estado da bomba:

* Cartão de ligação no topo: toque nele para **ligar** ou **desligar**.
* Linhas de informação: número de série, bateria, última ligação, unidades diárias, reservatório, taxa basal do perfil, incremento basal, incremento de bólus, firmware, bólus máximo, basal máxima.
* **Histórico da Bomba** — bólus, basais temporárias, alarmes, enchimentos e mais. Este histórico vem da própria bomba e fica no telefone.
* **Parar injeção da bomba / Retomar injeção da bomba** — suspende ou retoma a bomba. O AAPS pede-lhe primeiro uma confirmação.
* **Estado da ligação** — uma lista de ligações e desligamentos anteriores.
* **Ligar/desligar o som da bomba** — liga ou desliga o som da bomba. O AAPS pede-lhe primeiro uma confirmação.

## Definições

Abra as definições da bomba em Configuração (roda dentada ao lado de AP550):

* **Mostrar a basal em percentagem** — a bomba usa basais temporárias em percentagem (10 % – 300 %). Quando esta opção está ativa, o AAPS envia e mostra as basais temporárias em percentagem em vez de U/h.
* **Alerta de risco de hipoglicemia** — a bomba avisa quando é provável uma glicose baixa num futuro próximo. O AAPS verifica o risco uma vez por dia e depois de cada bólus.
* **Desemparelhar** — esquece a bomba.

## Limites de bólus

A bomba e o controlador limitam a quantidade de insulina que pode ser dada:

* Bólus único máximo — definido na bomba.
* **Limite total de bólus em 4 horas** — 2× o bólus máximo da bomba.
* **Limite total diário de bólus** — 4× o bólus máximo da bomba.

O AAPS bloqueia um bólus que ultrapasse um destes limites.

## Erros e alarmes

### Erros durante a administração de insulina

Se a ligação se perder enquanto um bólus está a ser dado (por exemplo, se se afastar do telefone), o AAPS mostra uma mensagem a dizer que perdeu a comunicação com a bomba e pede-lhe para **verificar na bomba quanto bólus foi realmente administrado**. A quantidade real é lida da bomba na ligação seguinte.

### Códigos de erro de administração

Quando uma administração falha, a bomba envia um código. Os mais importantes:

| Código | Significado                                                              |
| ------ | ------------------------------------------------------------------------ |
| 01     | Injeção pausada manualmente                                              |
| 03     | Motor da bomba anormal                                                   |
| 04     | Pilhas da bomba vazias                                                   |
| 05     | Limite diário de dose atingido                                           |
| 06     | Oclusão (tubo da bomba bloqueado)                                        |
| 07     | Reservatório vazio                                                       |
| 08     | Tubo solto                                                               |
| 09     | Bólus acima do máximo da bomba                                           |
| 10     | Pilhas fracas — ou já está a correr um bólus / basal temporária na bomba |
| 12     | Erro de comunicação, volte a ligar a bomba                               |

### Problemas de ligação

Enquanto o AAPS tenta chegar à bomba, lembra-o a cada poucos minutos:

1. Confirme que a bomba está dentro do alcance de pesquisa.
2. Confirme que o Bluetooth da bomba e do telefone está ativado.

Se o AAPS não receber dados de glicose durante mais de 10 minutos, mostra uma notificação («Dados de glicose do AAPS perdidos») para que possa verificar a ligação.

### O perfil basal não coincide

Se o perfil basal da bomba não coincidir com o perfil do AAPS, a bomba envia a sua própria taxa (por exemplo, «taxa basal da bomba: 0,80 U/h, reponha o perfil»). Volte a enviar o seu perfil a partir do AAPS.

## Desemparelhar e mudar de telefone

* **Desemparelhar** — nas definições da bomba, prima «Desemparelhar» e confirme. O controlador esquece o endereço e o número de série da bomba. A bomba continua emparelhada nas definições de Bluetooth do Android; também a pode remover aí, se quiser.
* **Emparelhar outra bomba** — basta iniciar de novo o assistente de emparelhamento. Emparelhar uma nova bomba substitui o registo antigo, e o histórico da bomba antiga não é juntado.
* **Mudar de telefone** — desemparelhe no telefone antigo (ou simplesmente emparelhe de novo), depois [exporte as definições](../Maintenance/ExportImportSettings.md) no telefone antigo, instale o AAPS no telefone novo e [importe as definições](../Maintenance/ExportImportSettings.md). Se a ligação não voltar, emparelhe a bomba de novo, como descrito [acima](#AP550-Insulin-Pump-pairing-pump).

## Viajar entre fusos horários com a AP550

A AP550 não suporta mudanças de hora de mais de 24 horas. Se viajar entre fusos horários, o AAPS atualiza a hora da bomba na ligação seguinte, depois de a hora do telefone ter mudado. Se a diferença for maior do que 24 horas, o AAPS pede-lhe para verificar primeiro a hora no telefone e na bomba.

Tenha em atenção que as mudanças de hora na bomba podem causar registos de basal errados no histórico da bomba. Veja também [Viajar entre fusos horários com bombas](#timezone-traveling-with-pumps).