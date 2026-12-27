# Cálculo de COB

## Como o AAPS calcula o valor de COB?

Quando o usuário insere carboidratos como parte de uma refeição ou de uma correção de carboidratos, o **AAPS** soma esse valor aos carboidratos ativos atuais (**COB**). Depois, o **AAPS** calcula a absorção dos carboidratos do usuário com base nos desvios observados nos valores de **BG** do usuário. A velocidade de absorção depende do fator de sensibilidade aos carboidratos (**CSF**). Isto não é uma configuração do **Perfil** do usuário, mas é calculado pelo **AAPS** a partir dos valores de **ISF/I:C**. Ele indica quantos mg/dl 1 g de carboidratos aumenta a **BG** do usuário.

## Fator de sensibilidade aos carboidratos

A fórmula usada pelo **AAPS** é:

- absorbed_carbs = deviation * ic / isf.

O efeito no **Perfil** do usuário será:

- _aumentar_ o **IC** - aumenta os carboidratos absorvidos a cada 5 minutos e assim encurta o tempo total de absorção;

- _aumentar_ o **ISF** - diminui os carboidratos absorvidos a cada 5 minutos e assim prolonga o tempo total de absorção; e

- _mudar_ a **porcentagem do perfil** - aumenta/diminui os dois valores e assim não muda o tempo de absorção dos carboidratos.

Por exemplo, se o **ISF** do **Perfil** do usuário é 100 e o **I:C** é 5, o fator de sensibilidade aos carboidratos do usuário será 20. A cada 20 mg/dl que a **BG** do usuário sobe, o **AAPS** calcula 1 g de carboidratos como absorvido. Um **IOB** positivo também afeta o cálculo do **COB**. Então, se o **AAPS** prevê que a **BG** do usuário vai cair 20 mg/dl por causa do **IOB**, mas ela fica estável, o **AAPS** também calcula 1 g de carboidratos como absorvido.

Os carboidratos também são absorvidos pelos métodos descritos abaixo, conforme o algoritmo de sensibilidade selecionado no **AAPS** do usuário.

(cob-calculation-oref1)=
## Sensibilidade aos carboidratos - Oref1

Os carboidratos não absorvidos são descartados após o tempo especificado:

![Oref1](../images/cob_oref0_orange_II.png)

![Gráfico de COB com corte do Oref1](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
A captura de tela acima é de uma versão anterior do **AAPS** — no **AAPS** 4 os gráficos são um pouco diferentes, mas o gráfico de **COB** mostra as mesmas informações.
```

Com o Oref1, o **AAPS** retira do COB pelo menos o [min_5m_carbimpact](#Preferences-min_5m_carbimpact) a cada 5 minutos. Assim, o COB de uma refeição chega a zero, no máximo, depois de: carboidratos × fator de sensibilidade aos carboidratos ÷ min_5m_carbimpact × 5 minutos.

Por exemplo, com 15 g de carboidratos, um fator de sensibilidade aos carboidratos de 6,4 mg/dl por grama e um min_5m_carbimpact de 8, o COB chega a zero depois de 15 × 6,4 ÷ 8 × 5 = 60 minutos, no máximo. Se a refeição for absorvida mais devagar do que isso, o COB mostra 0 antes de todos os carboidratos serem absorvidos.

## Sensibilidade aos carboidratos - WeightedAverage

A absorção é calculada para ter COB = 0 após o tempo especificado:

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

Com Sensibilidade AAPS e Média ponderada da Sensibilidade, a absorção mínima de carboidratos não é um valor fixo. O **AAPS** divide os carboidratos de cada refeição pelo **Tempo máximo de absorção**. Por exemplo, 15 g de carboidratos com um **Tempo máximo de absorção** de 6 horas perdem pelo menos 2,5 g por hora.

Se a absorção mínima de carboidratos (min_5m_carbimpact) for usada em vez do valor calculado a partir dos desvios de **BG**, aparece um ponto laranja no gráfico de **COB**.

(CobCalculation-detection-of-wrong-cob-values)=
## Detecção de valores de COB errados

O **AAPS** vai avisar o usuário se ele estiver prestes a dar um bólus com **COB** de uma refeição anterior, caso o algoritmo detecte que o cálculo atual dos **COB** está incorreto. Nesse caso, ele mostra ao usuário uma dica adicional na tela de confirmação depois do uso do assistente de bólus.

### Como o AAPS detecta valores de COB errados?

Normalmente, o __AAPS__ detecta a absorção de carboidratos pelos desvios de **BG**. Se o usuário inseriu carboidratos, mas o **AAPS** não consegue detectar a absorção estimada pelos desvios de **BG**, ele usa o método [min_5m_carbimpact](#Preferences-min_5m_carbimpact) para calcular a absorção (o chamado ‘fallback’). Como este método calcula apenas a absorção mínima de carboidratos, sem considerar os desvios de **BG**, ele pode levar a valores de COB incorretos.

![Dica sobre valor de COB errado](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Na captura de tela acima, em 66% do tempo a absorção de carboidratos foi calculada pelo min_5m_carbimpact em vez do valor detectado pelos desvios. Isto indica que o usuário pode ter tido menos **COB** do que o calculado pelo algoritmo.

### O que fazer com este aviso?

- Considere cancelar o tratamento - toque em ‘Cancelar’ em vez de OK.
- Calcule sua próxima refeição de novo com o assistente de bólus, deixando o **COB** desmarcado.
- Se você precisar de um bólus de correção, insira-o manualmente.
- Tenha cuidado para não dar insulina demais nem acumular insulina!


(cob-calculation-why-not-detected)=
### Por que o algoritmo não detecta o COB corretamente?

Isso pode acontecer porque:
- Talvez o usuário tenha superestimado os carboidratos ao inseri-los.
- Atividade / exercício depois da refeição anterior.
- O I:C precisa de ajuste.
- A refeição é absorvida mais devagar do que a absorção mínima de carboidratos (veja [Sensibilidade aos carboidratos - Oref1](#cob-calculation-oref1)).
- O valor de [min_5m_carbimpact](#Preferences-min_5m_carbimpact) está errado (o padrão é 8, usado somente com **Sensibilidade Oref1**).


## Correção manual dos carboidratos inseridos

Se os carboidratos foram superestimados ou subestimados, isso pode ser corrigido na tela **Histórico de tratamentos**, como descrito [aqui](#screens-bolus-carbs).


## Correção de carboidratos - como excluir um registro de carboidratos dos Tratamentos


A tela **Histórico de tratamentos** pode ser usada para corrigir um registro de carboidratos errado, excluindo-o. Isso pode acontecer porque o usuário superestimou ou subestimou os carboidratos inseridos:

![Excluir um registro de carboidratos do Histórico de tratamentos](../images/treatments_history_delete_carbs.png)

1. Verifique e anote o **COB** e o **IOB** atuais na tela principal do **AAPS**.
2. Abra o **Histórico de tratamentos** (menu lateral → *Histórico de tratamentos*), aba **Carboidratos e bólus**. Dependendo da bomba, os carboidratos podem aparecer junto com a insulina em uma linha ou como um registro separado (por exemplo, com a Dana RS).
3. **Toque e segure** o registro de carboidratos errado — a lista muda para o **modo de seleção**, com uma caixa de seleção em cada linha, e o registro fica marcado (marcado com **1** acima). Marque também outros registros que você quer remover.
4. Toque no ícone **🗑 Excluir** na barra superior (marcado com **2**) e confirme — o diálogo de confirmação mostra exatamente o que será removido.
5. Verifique se os carboidratos foram removidos, olhando de novo o **COB** na tela principal do **AAPS**.
6. Faça o mesmo com o **IOB** se houver apenas uma linha com carboidratos e insulina.
7. Se os carboidratos não forem removidos como planejado e outros carboidratos forem adicionados como explicado nesta seção, o valor de **COB** ficará alto demais e isso pode levar o **AAPS** a administrar insulina demais.
8. Insira a quantidade correta de carboidratos pelo diálogo **Carboidratos** (**Tratamentos** → **Carboidratos**) e defina o horário correto do evento.
9. Se havia apenas uma linha com carboidratos e insulina, o usuário também deve inserir de novo a quantidade de insulina. Defina o horário correto do evento e verifique o **IOB** na tela principal depois de confirmar o novo registro.

