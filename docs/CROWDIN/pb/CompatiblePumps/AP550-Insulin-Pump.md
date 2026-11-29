# Bomba de insulina AP550

_Bomba de insulina uAP 550S_

_Estas instruções servem para configurar o AAPS e a sua bomba se você usa a uAP 550S. O driver se comunica com a bomba por Bluetooth LE._

A bomba funciona com **pilhas AAA** comuns.

(AP550-Insulin-Pump-pairing-pump)=
## Parear a bomba

* Na tela inicial do AAPS, toque no menu (três linhas) no canto superior esquerdo e vá para **Configuração**.
* Na seção da bomba, selecione **AP550**. ![AAPS AP550 na Configuração](../images/AP550/configureBuilder.jpg)
* A tela de visão geral da AP550 abre. Toque no cartão de conexão que mostra **"Bomba de insulina não pareada"**. Você também pode tocar no botão **"Parear"** embaixo

  ![Visão geral da AP550 no AAPS, não pareada](../images/AP550/unbound.jpg)

* O assistente de pareamento começa. Você pode encontrar a bomba de duas formas:

  1. **Procurar** — o assistente procura bombas próximas por 15 segundos e mostra uma lista com o nome e o número de série (o número de série da bomba está na etiqueta de trás). Toque na sua bomba na lista.
  2. **Código QR** — toque em "Ler código QR" e aponte a câmera para o código QR na **parte de trás da bomba**. O código QR contém o modelo e o número de série. Depois o AAPS procura até encontrar a bomba com esse número de série.

  ![Assistente de pareamento da AP550, procura](../images/AP550/pair.jpg)

* O AAPS se conecta à bomba ("Conectando o Bluetooth...").
* **Digite o código de pareamento de 6 dígitos mostrado na bomba.** Você também precisa confirmar o código na bomba. Isso funciona como um pareamento Bluetooth normal, por exemplo entre o telefone e o som do carro. ![AP550: digite o código de pareamento](../images/AP550/Enter_pairing_code.jpg)
* Se o código estiver errado, você pode tentar mais uma vez. Depois de um segundo código errado, a conexão cai e você começa de novo no passo de procura.
* Quando o pareamento dá certo, você vê "Bomba pareada com sucesso". Toque em OK para voltar para a visão geral.

## Usar a bomba

A senha padrão para entrar no menu da bomba é **211**.


### Desbloquear a bomba

1. **Toque duas vezes no círculo da tela** para acordar a tela.
2. Toque no **botão de desbloqueio**.
3. **Deslize para cima** para desbloquear. ![AP550: desbloquear a bomba](../images/AP550/unlock_the_pump.jpg)

### Botões da bomba

A tabela abaixo mostra os botões comuns da bomba AP550 e o que cada um faz. Uma captura de tela pode mostrar vários botões ao mesmo tempo; nesse caso, a imagem ocupa várias linhas e cada botão tem a sua própria linha de descrição.

<table>
  <tr>
    <th>Botão</th>
    <th>Descrição</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="botões"></td>
    <td>1: Stop pump Injection (parar a infusão da bomba)</td>
  </tr>
  <tr><td>2: bolus (bólus)</td></tr>
  <tr><td>3: basal</td></tr>
  <tr><td>4: Change the infusion set (trocar o conjunto de infusão)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="botões"></td>
    <td>1: Settings (configurações)</td>
  </tr>
  <tr><td>2: History (histórico)</td></tr>
  <tr><td>3: Device Info (informações do dispositivo)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menu basal"></td>
    <td>1: Normal Basal Rate (taxa basal normal)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (taxa basal temporária)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="botões"></td>
    <td>1: Definir uma taxa basal temporária em porcentagem.</td>
  </tr>
  <tr><td>2: Definir uma taxa basal temporária como taxa (U/h)</td></tr>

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
  <tr><td>4: Wireless (sem fio)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="botões"></td>
    <td>1: Bolus Settings (configurações de bólus)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (limite de reservatório baixo)</td></tr>
  <tr><td>3: Max basal (basal máxima)</td></tr>
  <tr><td>4: Max bolus (bólus máximo)</td></tr>

</table>

### Trocar o reservatório e o conjunto de infusão

O botão **Change the infusion set** (trocar o conjunto de infusão) no menu principal é usado sempre que a linha de administração precisa ser aberta. Existem duas situações:

* a insulina do reservatório acabou e o reservatório precisa ser trocado por um novo:

  ![AP550: trocar o reservatório, passos 1 a 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550: trocar o reservatório, passos 4 a 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550: trocar o reservatório, passos 7 a 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550: trocar o reservatório, passos 10 a 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550: trocar o reservatório, passos 13 e 14](../images/AP550/rewind_change_reservoir_5.jpg)

* o conjunto de infusão (tubo e cânula) precisa ser trocado:

  ![AP550: só purgar, passos 1 a 3](../images/AP550/prime_only_1.jpg)

  ![AP550: só purgar, passos 4 a 6](../images/AP550/prime_only_2.jpg)

  ![AP550: só purgar, passos 7 a 9](../images/AP550/prime_only_3.jpg)

  ![AP550: só purgar, passos 10 a 12](../images/AP550/prime_only_4.jpg)


### Alarmes da bomba

A bomba mostra uma tela de alarme quando algo precisa da sua atenção. A imagem abaixo mostra os alarmes como eles aparecem na bomba, junto com os botões que você pode tocar. Cada alarme é explicado na tabela.


<table>
  <tr>
    <th>Alarme</th>
    <th>Significado / o que fazer</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmes da bomba"></td>
    <td><strong>H1 Pump battery empty</strong> (bateria da bomba vazia) — as pilhas AAA estão vazias. Troque as pilhas imediatamente.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (motor da bomba com defeito) — a bomba detectou uma falha no motor. Pare de usar a bomba e entre em contato com o seu fornecedor.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insulina esgotada) — A insulina acabou. Não é possível terminar a administração.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (oclusão) — o tubo ou a cânula está bloqueado. Verifique o conjunto de infusão e troque-o se for preciso.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (reservatório vazio) — Nenhum reservatório detectado.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (tubo desconectado) — o tubo se soltou. Conecte de novo ou troque o conjunto de infusão.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (bateria fraca) — as pilhas estão quase vazias. Troque as pilhas em breve.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (insulina insuficiente) — A insulina restante está abaixo do limite do alarme.</td></tr>
</table>

### Avisos da bomba

Além dos alarmes, a bomba também mostra **avisos**: telas curtas que pedem para você confirmar uma ação ou que informam sobre o estado da bomba. A tabela abaixo mostra cada tela de aviso e explica o que ela significa.


<table>
  <tr>
    <th>Aviso</th><th>Significado</th>
    <th>Aviso</th><th>Significado</th>
    <th>Aviso</th><th>Significado</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="aviso 1"></td>
    <td>O dispositivo ficou desligado por tempo demais. Acerte a hora de novo.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="aviso 2"></td>
    <td>O valor é maior que o máximo. Digite de novo.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="aviso 3"></td>
    <td>Infundido ** U há ** minutos.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="aviso 4"></td>
    <td>No máximo ** U podem ser infundidas neste bólus.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="aviso 5"></td>
    <td>O limite de bólus de 4 horas foi atingido: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="aviso 6"></td>
    <td>O limite diário de bólus foi atingido: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="aviso 7"></td>
    <td>Bólus cancelado. Verifique o registro.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="aviso 8"></td>
    <td>A infusão não pode ser retomada enquanto o alarme atual estiver ativo.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="aviso 9"></td>
    <td>Bólus em andamento. Não é permitido trocar o conjunto de infusão.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="aviso 10"></td>
    <td>Basal temporária em andamento. Não é permitido trocar o conjunto de infusão.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="aviso 11"></td>
    <td>Bólus em andamento. Não é permitido editar.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="aviso 12"></td>
    <td>Basal temporária em andamento. Não é permitido editar.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="aviso 13"></td>
    <td>A dose é 0. Não é possível definir.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="aviso 14"></td>
    <td>Infusão pausada. Vá para a tela inicial para retomar a infusão.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="aviso 15"></td>
    <td>Todas as infusões estão pausadas. Não é permitido editar.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="aviso 16"></td>
    <td>Não é uma pilha nova.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="aviso 17"></td>
    <td>Troque a pilha.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="aviso 18"></td>
    <td>Acerte a hora de novo.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="aviso 19"></td>
    <td>Configure de novo os parâmetros da bomba de insulina.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="aviso 20"></td>
    <td>Existe uma operação não terminada.</td>
  </tr>
</table>

## Tela de visão geral

A tela de visão geral da AP550 mostra o estado da bomba:

* Cartão de conexão no topo: toque nele para **conectar** ou **desconectar**.
* Linhas de informação: número de série, bateria, última conexão, unidades diárias, reservatório, taxa basal de base, incremento de basal, incremento de bólus, firmware, bólus máximo, basal máxima.
* **Histórico da Bomba** — bólus, basais temporárias, alarmes, reabastecimentos e mais. Este histórico vem da própria bomba e fica salvo no telefone.
* **Parar infusão da bomba / Retomar infusão da bomba** — suspende ou retoma a bomba. O AAPS pede para você confirmar antes.
* **Status da conexão** — uma lista dos eventos passados de conexão e desconexão.
* **Ligar/desligar o som da bomba** — silencia a bomba ou liga o som de novo. O AAPS pede para você confirmar antes.

## Configurações

Abra as configurações da bomba pela Configuração (ícone de engrenagem ao lado de AP550):

* **Mostrar basal em porcentagem** — a bomba usa basais temporárias em porcentagem (10% – 300%). Quando esta opção está ativada, o AAPS envia e mostra as basais temporárias em porcentagem em vez de U/h.
* **Alerta de risco de hipoglicemia** — a bomba avisa quando uma glicose baixa é provável num futuro próximo. O AAPS verifica o risco uma vez por dia e depois de cada bólus.
* **Desfazer pareamento** — a bomba é esquecida.

## Limites de bólus

A bomba e o driver limitam quanta insulina pode ser administrada:

* Bólus único máximo — definido na bomba.
* **Limite total de bólus em 4 horas** — 2× o bólus máximo da bomba.
* **Limite diário total de bólus** — 4× o bólus máximo da bomba.

O AAPS bloqueia um bólus que passaria de um desses limites.

## Erros e alarmes

### Erros durante a administração de insulina

Se a conexão cair enquanto um bólus está em andamento (por exemplo, quando você se afasta do telefone), o AAPS mostra uma mensagem de que perdeu a comunicação com a bomba e pede para você **verificar na bomba quanto bólus foi realmente administrado**. A quantidade real é lida da bomba na próxima conexão.

### Códigos de erro de administração

Quando uma administração falha, a bomba informa um código. Os mais importantes:

| Código | Significado                                                                      |
| ------ | -------------------------------------------------------------------------------- |
| 01     | Infusão pausada manualmente                                                      |
| 03     | Motor da bomba com defeito                                                       |
| 04     | Bateria da bomba vazia                                                           |
| 05     | Limite diário de dose atingido                                                   |
| 06     | Oclusão (tubo da bomba bloqueado)                                                |
| 07     | Reservatório vazio                                                               |
| 08     | Tubo desconectado                                                                |
| 09     | Bólus acima do máximo da bomba                                                   |
| 10     | Bateria fraca — ou um bólus / uma basal temporária já está em andamento na bomba |
| 12     | Erro de comunicação, conecte a bomba de novo                                     |

### Problemas de conexão

Enquanto o AAPS tenta alcançar a bomba, ele lembra você a cada poucos minutos:

1. Confirme que a bomba está dentro do alcance de busca.
2. Confirme que o Bluetooth da bomba e do telefone está ativado.

Se o AAPS não receber dados de glicose por mais de 10 minutos, ele mostra uma notificação ("Dados de glicose do AAPS perdidos") para você verificar a conexão.

### Perfil basal diferente

Se o perfil basal na bomba não for igual ao perfil no AAPS, a bomba informa a sua própria taxa (por exemplo "taxa basal da bomba: 0,80 U/h, redefina o perfil"). Envie o seu perfil de novo pelo AAPS.

## Desfazer pareamento e trocar de telefone

* **Desfazer pareamento** — nas configurações da bomba, toque em "Desfazer pareamento" e confirme. O driver esquece o endereço e o número de série da bomba. A bomba continua pareada nas configurações de Bluetooth do Android; se quiser, você também pode removê-la lá.
* **Parear outra bomba** — basta iniciar o assistente de pareamento de novo. Parear uma nova bomba substitui o registro antigo, e o histórico da bomba antiga não é juntado.
* **Trocar de telefone** — desfaça o pareamento no telefone antigo (ou apenas pareie de novo), depois [exporte as configurações](../Maintenance/ExportImportSettings.md) no telefone antigo, instale o AAPS no telefone novo e [importe as configurações](../Maintenance/ExportImportSettings.md). Se a conexão não voltar, pareie a bomba de novo como descrito [acima](#AP550-Insulin-Pump-pairing-pump).

## Viagens entre fusos horários com a AP550

A AP550 não suporta mudanças de hora maiores que 24 horas. Se você viajar entre fusos horários, o AAPS atualiza a hora da bomba na próxima conexão depois que a hora do telefone mudar. Se a diferença for maior que 24 horas, o AAPS pede para você verificar a hora no telefone e na bomba antes.

Lembre-se de que mudanças de hora na bomba podem causar registros de basal errados no histórico da bomba. Veja também [Viagens entre fusos horários com bombas](#timezone-traveling-with-pumps).