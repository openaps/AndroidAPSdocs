
# Notas de versão

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Siga as instruções do [manual de atualização](UpdateToNewVersion.md) para atualizar para uma nova versão. A seção de resolução de problemas na página do manual de atualização também trata das dificuldades mais comuns ao atualizar o **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
Veja [O que mudou no AAPS v4](V4Changes.md) para as mudanças importantes de comportamento: recursos que foram movidos, renomeados ou removidos.
```

Você vai receber uma notificação como esta quando houver uma nova atualização disponível:

![Informações sobre a atualização](../images/AAPS_LoopDisable90days.png)

Se você não atualizar até a data de expiração, o **AAPS** vai mudar para Loop Aberto.

Veja [Fim da vida útil](EndOfLife.md) para as datas de término das versões do AAPS.

**Não ignore a notificação.** As novas versões do **AAPS** trazem correções de segurança importantes. Por isso, todo usuário do **AAPS** precisa atualizar para a versão mais recente o mais rápido possível. Isso é um esforço para tentar melhorar a segurança de cada usuário do **AAPS** e da comunidade DIY. Obrigado pela compreensão.

(maintenance-android-version-aaps-version)=

## Versão do Android e versão do AAPS

Se o seu smartphone usa uma versão do Android anterior ao Android 12, você não vai poder usar o AAPS v3.4 ou superior, porque ele precisa de pelo menos o Android 12.

Para permitir que usuários com Android mais antigo usem versões mais antigas do AAPS, foram lançadas novas versões que mudam apenas a verificação de versão. Nenhuma outra melhoria está incluída.

Encontre a sua versão do Android na tabela abaixo e use a versão correspondente do **AAPS**. O código é baixado de <https://github.com/nightscout/AndroidAPS> usando a branch mostrada.

| Sua versão do Android  | Versão do AAPS a usar | Branch a baixar                                                  |
| ---------------------- | --------------------- | ---------------------------------------------------------------- |
| Android 12 ou superior | Versão mais recente   | [master](https://github.com/nightscout/AndroidAPS) (padrão)      |
| Android 11             | **3.3.2.1**           | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10          | **3.2.0.4**           | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8              | **2.8.2.1**           | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7              | **2.6.2**             | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## Versão para WearOS

- O AAPS precisa do WearOS 3.0, 3.2 ou 3.5 (Android 11, nível de API 30) ou mais recente. Relógios com WearOS 2 não são suportados.

```{tip}
WearOS 5, nível de API 34 (Android 14) tem [limitações](#BuildingAapsWearOs-WearOS5).
```

As versões com título são a versão mais recente para cada versão do Android (veja a tabela acima). As outras versões vêm entre elas, com as suas notas ou um link para elas no GitHub.

(latestrelease)=

(version402)=

## Versão 4.0.2

Data de lançamento: 29-12-2026

A versão 4.0.2 muda a forma como o telefone principal usa o Nightscout. Leia [O telefone principal só envia dados para o Nightscout](#v4changes-nightscout-upload-only) antes de atualizar.

A versão 4.0.2 precisa do **Nightscout 15.0.9** ou mais recente. Atualize primeiro o Nightscout, veja [Os alimentos são compartilhados pelo Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
O telefone principal não aceita mais tratamentos, alvos temporários, mudanças de perfil nem mudanças do modo de operação inseridos no site do Nightscout ou em outros apps. Para fazer alterações a partir de outro telefone, use um [AAPSClient](../RemoteFeatures/ClientMasterControl.md) pareado e ative **Permitir controle pelo cliente** no telefone principal.
```

**Novo**

- Wear OS 6 @olorinmaia @t1dude:
  - [Mostrador Visão geral](#wearos-overview-watchface): um mostrador simples, parecido com a visão geral do telefone
  - Os mostradores são cartões com uma prévia na tela **Wear** do telefone ([o mostrador que o AAPS instala](#wearos-aaps-v4-watchface))
  - Nova complicação **Reservatório** ([Complicações](#Watchfaces-complications))
  - A complicação **Alvo** pode ser uma [barra lateral](#wearos-overview-watchface-side-bars) do Mostrador Visão geral, com o tempo restante de um alvo temporário
- Wear OS: um [seletor de alvo temporário](#WearOsSmartwatch-temp-target-picker) com todas as predefinições do telefone, também as que você mesmo criou. O bloco Alvo temporário pode mostrar as suas próprias predefinições @olorinmaia

**Alterado**

- Nightscout @MilosKozak:
  - O telefone principal sempre envia todos os seus dados para o Nightscout, incluindo a glicose. As configurações de envio, de recebimento de dados do Nightscout e de websockets foram removidas ([Preferências](#Preferences-nsclient-synchronization))
  - O telefone principal recebe do Nightscout apenas a glicose (quando o Nightscout é a fonte de BG), a lista de alimentos e os dados de uma Sincronização completa. O que se chamava modo reforçado agora está sempre ativado ([O que o dispositivo principal recebe do Nightscout](#client-master-control-hardened-mode))
  - **Permitir controle pelo cliente** fica desativado por padrão, também no Modo simples. Fica em **Gerenciar → Clientes autorizados** e nas configurações do NSClient. Um telefone principal com clientes pareados o mantém ativado
  - O telefone principal mantém um websocket aberto apenas enquanto o controle do cliente está ativado ou o Nightscout é a fonte de BG; caso contrário, ele consulta o Nightscout a cada 5 minutos
  - A Sincronização completa recebe apenas os dados que um dispositivo principal com o AAPS gravou. O arquivo `full_sync_all` em `AAPS/extra` faz uma Sincronização completa receber tudo ([Resolução de problemas do NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - Uma notificação explica a mudança uma vez depois da atualização, no telefone principal e no AAPSClient
  - É necessário o Nightscout 15.0.9 ou mais recente. Com um Nightscout mais antigo, o AAPS mostra um aviso ([Os alimentos são compartilhados pelo Nightscout](#v4changes-food-sync))
- Alimentos @MilosKozak:
  - Um alimento adicionado ou alterado no Nightscout chega ao AAPS sem uma Sincronização completa (#5675)
  - O telefone principal envia as suas alterações de alimentos para o Nightscout. Um AAPSClient pareado com a função Cuidador altera os alimentos pelo telefone principal ([Os alimentos são compartilhados pelo Nightscout](#v4changes-food-sync))
- [Cenários](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - Um cenário em execução controla o alvo temporário e o perfil: eles não podem ser mudados fora do cenário, exceto um alvo temporário Hipo ([O que você não pode mudar enquanto um cenário está em execução](#scenes-locks))
  - O cenário em execução pode ser mudado durante a execução; a porcentagem do perfil dele muda em passos de 5 ([Mudar o cenário em execução](#scenes-change-running))
  - O cartão **Em andamento** inicia um cenário com valores que você define por um tempo, sem salvá-lo na sua lista de cenários ([O cenário Em andamento](#scenes-ongoing))
  - Um cenário guarda o seu próprio valor de alvo. **Carregar alvo de** copia o alvo de uma predefinição de alvo temporário
- [Automação](../DailyLifeWithAaps/Automations.md): nova ação **Parar cenário** @olorinmaia
- Tela principal @MilosKozak:
  - Novo bloco de status: o modo de operação é desenhado em volta do círculo de glicose, e chips mostram o que o loop faz com a insulina agora e a sensibilidade em palavras ([Bloco de status](#aaps-screens-profile--target))
  - A barra superior se oculta em todos os layouts. Um botão de menu e um botão de configurações ficam ao lado da etiqueta do perfil
  - Os [widgets](../DailyLifeWithAaps/Widgets.md) **Widget do AAPS** e **Círculo de glicose do AAPS** têm a mesma aparência do bloco de status da tela principal
- [Configuração](#configuration-v4): um cartão por categoria. Um toque em um plugin o abre, o botão de troca o muda @MilosKozak
- Configurações: um aviso informa quando o Modo simples oculta configurações ([Modo simples](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - O AAPS verifica o número de série e o firmware da bomba no pareamento
  - Só são oferecidas as velocidades do bólus 1,5 U/min e 3 U/min: em uma velocidade mais rápida, a bomba aplica apenas uma parte do bólus. Uma velocidade mais rápida escolhida antes é mudada para 3 U/min (#5869)
  - Uma troca de reservatório ou de bateria com o conjunto de infusão antigo tem uma etapa para purgar o ar antes que a bomba volte para a placa de base (#5854)
  - As automações de nível baixo do reservatório não são mais executadas ao iniciar o app, enquanto o nível ainda não é conhecido (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - A insulina máxima por hora e a insulina máxima diária estão em unidades de insulina, também com uma insulina concentrada. Antes, com U200, o patch parava no dobro do valor
  - O assistente de troca de patch muda para a insulina escolhida no passo da insulina, antes da purga
  - Um patch que para sozinho a administração de insulina durante a ativação fica ativado, e a última tela diz por que ele parou
- Exportação de configurações pela [Automação](../DailyLifeWithAaps/Automations.md): a ação espera o envio para a nuvem e falha quando um lugar escolhido falha @MilosKozak
- Assistente de perfil: uma idade acima de 18 anos recebe o perfil de 18 anos (#5689) @MilosKozak

**Colaboradores**

@MilosKozak @olorinmaia @Philoul @t1dude

Lista completa de mudanças: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Versão 4.0.1

Data de lançamento: 30-11-2026

A versão 4.0.1 traz principalmente correções para a 4.0.0. Atualize, por favor.

**Novo**

- [Tela principal](#the-homescreen): um design mais calmo. A glicose fica no topo, basal, SMBs e tratamentos são desenhados no gráfico de glicose, linhas mais discretas e uma grade pontilhada @MilosKozak
- [Pesquisa global](../DailyLifeWithAaps/GlobalSearch.md): pesquisas recentes, cada uma pode ser apagada @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (fora dos EUA) pelo Leitor de notificações @BernhardRo
- xDrip: a fonte Libre 3 é reconhecida como Libre 3 @ahaarrestad
- [Estatísticas](../Maintenance/Reviewing.md): eA1c e GMI também em mmol/mol; o PGR usa a fórmula do artigo científico @MilosKozak
- Bombas: uma bomba que não responde mais pode ser removida @MilosKozak
- DanaR: opção de reservatório baixo @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Purgar/Preencher está de volta @MilosKozak
- [Cenários](../DailyLifeWithAaps/Scenes.md): alvo temporário no modelo Sono @MilosKozak
- Idioma: hebraico adicionado @MilosKozak

**Correções**

- Bombas @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: um bólus, uma basal temporária ou um bólus estendido cuja resposta se perdeu é verificado na bomba, e um bólus interrompido conta apenas o que foi administrado
  - Dana RS/i: o pareamento não falha mais por causa de um vínculo antigo ou de uma segunda resposta de verificação da bomba
  - Omnipod DASH: um bólus de 16,15 U não é mais recusado
  - Gravação do perfil: uma gravação que a bomba não fez não é informada como concluída
  - [Troca de insulina](../AdvancedOptions/InsulinConcentration.md): alarme, e nenhuma dose, até a bomba ter a nova concentração
  - Combo: todo bloqueio por erro da bomba termina depois do seu tempo limite
- [Carelevo](../CompatiblePumps/CareLevo.md): o guia de preenchimento de insulina usa 1 mL, como no app oficial @Kisu-Choi
- Loop e cálculo @MilosKozak:
  - [ISF dinâmico](../DailyLifeWithAaps/DynamicISF.md): um TDD de 0 não para mais o loop
  - Um erro em uma etapa do gráfico ou no log do AMA não faz mais o loop pular uma execução
  - AutoISF: a faixa de glicemia da proporção de administração de SMB é mostrada na unidade do perfil
  - Autotune: correções para bólus estendidos, dias sem glicose e pontos de ISF sem insulina agindo
- Nightscout e clientes @MilosKozak:
  - Um tratamento com erro não para mais a sincronização, e as durações "sem fim" são mantidas
  - Um espaço no endereço do Nightscout não trava mais o app
  - Um AAPSClient atualizado mantém o DIA dos seus registros
  - Um cliente que parou de enviar dados não mostra mais o seu último nível de bateria
  - O reservatório pode ser "desconhecido", em vez de 0, no Nightscout, no relógio e na automação
- Proteção e configurações @MilosKozak:
  - Um só pedido para todas as solicitações, a senha mestra sempre funciona, a impressão digital é pedida de novo quando o sistema a interrompeu
  - Armazenamento de configurações: gravação e uso da Keystore mais seguros
  - Trocar um plugin pede a senha das configurações, também a partir da pesquisa (veja [Configuração](../SettingUpAaps/ConfigBuilder.md))
  - O Comunicador SMS continua ativado depois de uma atualização a partir do 3.x
  - Importação: a insulina de um backup do 3.x é adicionada à lista de insulinas
- Notificações: o som para quando um alarme urgente sem ações é dispensado deslizando o dedo @jbr7rr
- Automação: uma nova condição de glicose começa no valor mais baixo, e uma escolha no editor de gatilhos é mostrada imediatamente @sashasochka @olorinmaia
- Gráficos: os gráficos abaixo da glicose acompanham o zoom da glicose também com pouco histórico @olorinmaia; a leitura mais recente não falta mais @MilosKozak
- Seletor de local: os nomes dos locais são traduzidos @olorinmaia
- Tela principal: cores dos níveis de status, botões de entrada com rolagem, texto da Now bar da Samsung @premnirmal
- Sem flash branco entre as telas @mcnelson
- Alimentos do NS: um valor decimal não faz mais perder toda a lista de alimentos @Philoul
- Idiomas da direita para a esquerda: os gráficos continuam da esquerda para a direita, o delta mantém o sinal na frente @MilosKozak
- Os valores de glicose são arredondados, não truncados @MilosKozak
- Muitas correções menores nas telas: janelas baixas, nomes longos, tela na horizontal, tema claro @MilosKozak
- Traduções: obrigado a todos os tradutores no Crowdin

**Colaboradores**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Lista completa de mudanças: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Versão 4.0.0**

Data de lançamento: 31-10-2026

**Novos recursos**

- Nova interface do usuário: app do telefone refeito em Jetpack Compose @MilosKozak
- [Pesquisa global](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Migração para Kotlin Multiplatform, cliente para desktop Windows, Mac, Linux e para iOS @MilosKozak
- [Cenários](../DailyLifeWithAaps/Scenes.md): salve um conjunto de ações e execute todas juntas @MilosKozak
- [Controle dispositivo principal ↔ cliente](../RemoteFeatures/ClientMasterControl.md): envie comandos de um telefone cliente para o dispositivo principal @MilosKozak
  - [Funções dos clientes](#client-master-control-roles): Somente leitura, Refeições, Cuidador ou Admin para cada cliente @MilosKozak
  - [Modo reforçado](#client-master-control-hardened-mode): com o controle do cliente ativado, o dispositivo principal aceita alterações apenas de clientes pareados @MilosKozak
  - Pareamento com um código QR, que também configura o Nightscout no cliente, ou com um PIN; o segredo de pareamento é trocado logo após o pareamento @MilosKozak
  - [Token próprio do Nightscout](#client-master-control-own-token) para cada cliente, apenas com as permissões que o cliente precisa @MilosKozak
- Suporte à [concentração de insulina](../AdvancedOptions/InsulinConcentration.md) (U200, U500) em bombas, calculadora e perfis @Philoul @MilosKozak
- Gerenciamento de insulinas: catálogo de insulinas, apelidos, seleção no perfil e na calculadora @Philoul
- Plugin de calibração @MilosKozak
- [Suavização](../CompatibleCgms/SmoothingBloodGlucoseData.md): Filtro de Kalman Unscented (UKF) @piecycle
- Novas [ações de automação](#automations-automation-action): **Alterar suavização** @olorinmaia, e **Executar**, **Ativar** ou **Desativar cenário** @MilosKozak
- [Rotação do local](#Aapsscreens-site-rotation): registre e alterne os locais de infusão @Philoul @MilosKozak
- Reformulação do [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- Novos [widgets](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Acessibilidade: o app do telefone funciona com leitor de tela - controles com nome, status falado, descrições dos gráficos e títulos para navegar rápido @MilosKozak
- [Importação de configurações](../Maintenance/ExportImportSettings.md): pode manter as configurações da bomba @MilosKozak
- A notificação permanente usa as atualizações ao vivo (live updates) do Android, com suporte à Now bar da Samsung e ao delta @premnirmal
- Gráfico de glicose: [toque e segure](#aaps-screens-graph-press-and-hold) para ver os valores de uma leitura, em todos os gráficos da tela principal @t1dude @olorinmaia
- Melhorias de desempenho @MilosKozak
- e-carbs automáticos no Assistente de Bólus @MilosKozak

**Novos dispositivos**

- **CareLevo**: novo [driver de bomba](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: suporte @MilosKozak
- **Instara**: nova fonte de CGM @leohunt

**Melhorias nos drivers de bomba**

- Telas de visão geral das bombas refeitas para Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn e Equil @MilosKozak
- **Omnipod DASH**: códigos Ref no estilo do PDM e descrições de falhas legíveis, compensação de desvio (drift) sempre ligada, melhor registro do tipo de bólus @nl-ruud
- **Omnipod**: data final fixa para Dash e Eros @mcnelson
- **DanaR, RS**: emulador de bomba para testes @MilosKozak
- **Equil**: emulador de bomba para testes @MilosKozak
- Muitas correções de bombas e do loop @MilosKozak e outros

**Wear OS**

- [App do relógio](../WearOS/WearOsSmartwatch.md) refeito em Compose, novos blocos e complicações, instalação automática do mostrador (Watch Face Push) no Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface disponível para WearOS 6.0 (GW7, GW8, GW9...) com um mostrador WFF dedicado @Philoul @olorinmaia
- O CustomWatchface agora pode incluir 5 espaços de complicação personalizáveis (recurso novo disponível apenas para relógios mais antigos) @Philoul
- Novo [mostrador WFF baseado nas complicações do AAPS](#wearos-complications-watchface-setup) @olorinmaia
- Correções no resultado do Assistente de Bólus e do Assistente rápido @olorinmaia
- Novo gráfico de glicose e nova atividade de Modo de operação no menu principal @olorinmaia
- Assistente de Bólus: página [Tipo de refeição](#WearOsSmartwatch-wizard-meal-type), que divide os carboidratos como a calculadora do telefone, e [tempo dos carboidratos](#WearOsSmartwatch-wizard-carb-time) com o lembrete *Hora de comer* no relógio @olorinmaia
- [Alarmes do telefone no relógio](#WearOsSmartwatch-phone-alarms): o relógio mostra o alarme e oferece Silenciar e Silenciar 5 min @olorinmaia

**Compilação**

- Workflows de CI para compilações por tag/branch, mapeamento da versão do JDK @Angus-repo

**Colaboradores**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Lista completa de mudanças: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Versão 3.4.2.6

- Equil: estabilidade melhorada @MilosKozak

---

(version3425)=

**Versão 3.4.2.5**

- Equil: corrigida condição de corrida @MilosKozak

---

(version3424)=

**Versão 3.4.2.4**

- Correções do Equil @MilosKozak
- Correção da sincronização do perfil com o NS @MilosKozak

---

(version3423)=

**Versão 3.4.2.3**

- Dash: resolução do desvio (drift) @nl-ruud
- NSClientV3: corrigida a lacuna após a reconexão @MilosKozak
- Automação: corrigida a desserialização @MilosKozak
- Equil: corrigido o relatório da bateria @MilosKozak
- Limpeza do workflow @vanelsberg
- Equil: recuperação de erros melhorada @MilosKozak
- DanaRS: corrigida a comunicação com a bomba doméstica @MilosKozak
- Insight: corrigida a sincronização de TBR @MilosKozak
- Dash: corrigido erro na ativação @nl-ruud

---

(version3422)=

**Versão 3.4.2.2**

- Correção de problemas com Equil e Medtronic
- Segurança do Medtrum melhorada

---

(version3421)=

**Versão 3.4.2.1**

- Equil: corrigidos o pareamento e o diálogo de progresso @MilosKozak

---

(version3420)=

**Versão 3.4.2.0**

Data de lançamento: 02-04-2026

- Equil: corrigida a resistência para diferentes modelos @hhfcvmars
- Tidepool: corrigida a sessão @MilosKozak
- Medtrum: corrigido o caminho de ativação, evitando o preenchimento duplo @MilosKozak
- COB: corrigido o cálculo de COB (cobre um caso extremo perigoso) @MilosKozak

---

(version3410)=

**Versão 3.4.1.0**

Data de lançamento: 08-03-2026

**Núcleo**

- Corrigido o tratamento do horário de verão (DST) @MilosKozak
- Identificação do alvo normal melhorada e unificada (mgdl > 99, mmol > 5,5) @MilosKozak
- SMS: RESTART protegido por PIN @MilosKozak
- Manutenção: aviso se for selecionado o diretório errado @MilosKozak

**Melhorias nos drivers de bomba**

- **Omnipod DASH**: código do driver BLE reorganizado para o módulo omnipod/common @jwoglom
- **Omnipod DASH**: tentativa de corrigir o estado da conexão @MilosKozak
- **Omnipod**: validar o perfil antes da ativação do pod para não desperdiçar pods (#4534) @brianV
- **Medtronic**: corrigido o mesmo tipo de codificação exibido no diálogo de configurações @mifi100
- **Medtronic**: preparadas classes comuns de bomba (preparação para Tandem) @andy-rozman
- **RileyLink**: correção de codificação (#4519) @mifi100
- **Equil**: maior compatibilidade de bombas de insulina pelo prefixo do número de série (#4510) @hhfcvmars
- **Equil**: adicionados logs @MilosKozak
- **Diaconn G8**: corrigido erro na sincronização do log e adicionado suporte ao firmware 3.58+ @miyeongkim
- **Diaconn**: corrigida a conversão da unidade de duração da TBR @miyeongkim
- **Diaconn**: usar commandQueue.loadEvents() para sincronizar o histórico @miyeongkim
- Permitir a administração de insulina com o loop suspenso, mas com a bomba disponível @cschuijt

**Nuvem / Backup**

- Adicionado backup no Google Drive @Angus-repo
- A interface é avisada quando muda o estado de erro do armazenamento na nuvem @Angus-repo
- Permitido usar armazenamento local e na nuvem ao mesmo tempo @Angus-repo

**Tidepool**

- Migração do Tidepool OAuth2 melhorada @MilosKozak
- Corrigido o estado BLOCKED infinito do Tidepool, corrigida a rejeição de SSIDs vazios @michaeln-synapse

**NSClient**

- NSCv3: reconexão melhorada @MilosKozak

**Wear OS**

- Mostrar o novo IOB no resultado da calculadora se o IOB for usado nos cálculos @olorinmaia
- Corrigido o BolusProgress do Wear com a quantidade total @Philoul

**Interface**

- Ícone ic_none da Rotação do local melhorado @Philoul
- Corrigida a configuração de bomba da rotação do local que não era usada @samfundev

**Colaboradores**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Versão 3.4.0.0**

Data de lançamento: 31-12-2025

**Antes de atualizar:**

* Esta versão precisa do Google Android 12.0 ou superior. Verifique a versão do seu telefone antes de tentar atualizar.
* Atualize para o Android Studio mais recente ou, melhor, faça a configuração usando a compilação no navegador.

**Novos recursos**

* Modo de operação @MilosKozak
  * Mostrar o [histórico do status do loop](#AapsScreens-running-mode) nas abas de tratamentos
  * Mostrar e permitir alterar o [status do loop a partir do AAPSClient](#RemoteControl_aapsclient).<br>Observação: precisa da configuração [NSClient > Sincronização > Receber modo de operação do NS](#Preferences-nsclient-synchronization)
* [Novos CGMs](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* Suporte à [Rotação do local](#Aapsscreens-site-rotation) @Philoul
* Nova [ação de automação](#automations-automation-action): ativar ou desativar SMBs @MilosKozak
* O CGM Syai é uma [fonte confiável](#GettingStarted-TrustedBGSource) e suporta filtragem avançada @MilosKozak

**Melhorias no Wear OS**

* uso de bateria muito menor @MilosKozak
* melhorias e correções na interface @olorinmaia
* código quase todo reescrito para acompanhar o nível atual das bibliotecas (antes WearOS 2) @MilosKozak
* 2 novas complicações para dados estendidos @Philoul
* Migrado para o provedor moderno de complicações com DataStore @MilosKozak

**Correções de vazamento de memória**

* Corrigidos vazamentos de memória no código @MilosKozak
* Adicionado o relatório de vazamento de memória do LeakCanary ao Firebase Crashlytics @MilosKozak

**Melhorias nos drivers de bomba**

* **DanaI**: corrigidos problemas de desconexão @MilosKozak
* **RileyLink**: comunicação mais rápida com menos atrasos @mifi100
* **Medtrum**: adicionada a exibição do horário de ativação e da idade do patch @vanelsberg, correção de maiúsculas na senha @MilosKozak
* **Combo**: corrigidas condições de corrida nos testes @MilosKozak @dv1
* **Equil**: conectividade otimizada, menor uso de bateria @MilosKozak

**Sincronização com o Nightscout**

* Melhor eliminação de duplicados em caso de falha do NS @MilosKozak

**Melhorias de UI/UX**

* várias melhorias @MilosKozak @Philoul @olorinmaia

**Automação**

* Nova ação de controle do SMB: ativar/desativar o SMB por automação @MilosKozak

**Testes**

* Adicionados testes unitários abrangentes para as bombas Equil, Eopatch, Dana e Medtronic @MilosKozak
* Melhor estabilidade e cobertura dos testes em vários módulos @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (suporte à nova autenticação do Tidepool) @MilosKozak

---

(version3321)=

## Versão 3.3.2.1

Data de lançamento: 13-08-2025

- Corrigida a conexão Bluetooth do Omnipod no Android 16
- Processo de CI (Compilação no navegador)
- Corrigida a conversão mmol-mgdl
- Corrigida a seleção de hora errada nos diálogos em alguns fusos horários
- Corrigida a leitura de chaves no modo simples
- Corrigidas previsões que faltavam no Wear
- Configuração melhorada
- Sincronização completa do NSCv3 melhorada

---

(version3300)=

**Versão 3.3.2.0**

Data de lançamento: 27-03-2025

**Como atualizar**

* É necessária a [versão do Android Studio chamada "Meerkat"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ou superior para compilar esta versão. Se você já compilou uma versão 3.3.x, precisa atualizar o Android Studio de novo.

(version-enforcement)=

**A partir desta versão, as notificações e a exigência de versão foram simplificadas e suavizadas, e funcionam da seguinte forma:**

*  Sem expiração quando o dispositivo está offline (sem conexão com a internet). Isso significa que não há mais os períodos de tolerância de 60 e 90 dias.
*  Após a expiração, o modo LGS é imposto
*  Você vai receber avisos/notificações com menos frequência:
   - 28 ou mais dias restantes: a cada 7 dias
   - 27–14 dias restantes: a cada 3 dias
   - depois, uma vez por dia
   - A notificação é gerada depois do meio-dia, para não incomodar você à noite
* Existem apenas 2 tipos de notificação
   - Nova versão disponível (não tem efeito no AAPS)
   - O aplicativo vai expirar em uma data futura (ainda sem efeito no AAPS) / expirou (o AAPS passa para o modo LGS)

**Novidades**

* Comando SMS RESTART @MilosKozak
* Parâmetros de troca de perfil no relógio @olorinmaia
* Modo escuro do mostrador AAPS V2 @olorinmaia
* Melhorias na troca de dados do G7 @olorinmaia
* Configuração do widget @MilosKozak
* Melhorias na interface dos botões de opção @olorinmaia
* Automação: escolha da posição no mapa @MilosKozak
* Versão visível nas telas principais @MilosKozak
* É obrigatório compilar com o sistema git existente (sem downloads de zip)
* Mostrar a versão na tela principal @MilosKozak
* Melhorias no envio ao Tidepool @ConstantinMatheis

**Correções de erros**

* Correção do desvínculo (unbonding) do Dash @Andreas
* Correções do Garmin @robertbuessow @suside
* Correção da exibição do IOB nos diálogos @olorinmaia
* Melhorias na ortografia e na validação dos Objetivos @MilosKozak
* Corrigida a exibição das TBRs emuladas @MilosKozak
* Corrigida uma forma de contornar a segurança @tdrkDev

---

**Versão 3.3.1.3**

Data de lançamento: 21-01-2025

**Correções de erros**

* Dash: o vínculo (bonding) é opcional (desligado por padrão) @MilosKozak
* Equil: corrigido bólus de 10+ U, melhorias nos alarmes @EquilHack
* Garmin: melhorias no relógio @swissalpine
* Melhorias no relógio @olorinmaia
* Controlar o status do loop pelo relógio @tdrkDev
* Melhorias de estabilidade

*  **Pode ser necessária uma nova [configuração do Autenticador](#sms-commands-authenticator-setup).**

---

**Versão 3.3.1.2**

Data de lançamento: 15-01-2025

**Como atualizar**

* É necessária a [versão do Android Studio chamada "Ladybug Feature Drop"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ou superior para compilar esta versão. **Não é o mesmo que o "Ladybug" simples.** Se você já compilou uma versão 3.3.x, precisa atualizar o Android Studio de novo.

**Correções de erros**

* Dash: usar vínculo (bonding) no Android 15+
* Botão Dexcom restaurado na tela Visão geral
* Equil: permitido remover uma bomba que não funciona
* Aviso quando o Fator de ajuste do DynISF é zero
* NSCv3: resolvida a comunicação por websocket em telefones com horário um pouco diferente
* Comandos SMS: corrigida a senha de uso único (OneTimePassword). **Pode ser necessária uma nova [configuração do Autenticador](#sms-commands-authenticator-setup).**
* Corrigido o problema em que algumas preferências não podiam mais ser editadas.
* Corrigida a redefinição da senha mestra com a bomba virtual.
* Corrigida a importação de arquivos grandes de backup de configurações.

---

**Versão 3.3.1.0**

Data de lançamento: 06-01-2025

**Mudanças na interface**

* [Adicionadas cores para diferenciar o AAPSClient e o AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Layout e ícones das ações do usuário melhorados

**Outras funcionalidades**

* Novo gatilho de automação: [contagem de passos](#screen-heart-rate-steps) @Roman Rihter
* Permitido receber tudo na sincronização completa do NSCv3 (incluindo dados que antes não eram sincronizados, como TBR) @MilosKozak
* NSClient v3: o Anúncio passa a funcionar (_ou seja,_ do AAPSClient para o AAPS) @MilosKozak

**Mudanças técnicas e correções de erros**

* Corrigido travamento do Insight @philoul
* Corrigida a criação de registros deviceStatus em número excessivo no Nightscout @MilosKozak
* Corrigida a absorção de carboidratos @MilosKozak
* Corrigida a cor dos RadioButtons e CheckBoxes @MilosKozak
* Corrigido erro na migração da porcentagem do DynISF @MilosKozak
* Resolvida a notificação do DynISF fora do lugar @MilosKozak
* Corrigido erro nos mostradores @philoul

---

**Versão 3.3.0.0**

Data de lançamento: 29-12-2024

**Principais recursos**

* O recurso **[ISF dinâmico](../DailyLifeWithAaps/DynamicISF.md)** não é mais um plugin separado. Agora ele está incluído como uma opção do plugin [OpenAPS SMB](#Config-Builder-aps), com algumas mudanças no seu comportamento:
  * A **Troca de Perfil** e a **Porcentagem do perfil** agora são consideradas no **ISF dinâmico** para a força da sensibilidade dinâmica
  * O **ISF** médio das últimas 24 h é calculado, e esse valor é usado no Assistente de Bólus e no cálculo de **COB**. O valor de **ISF do perfil** não é mais usado (exceto como reserva quando não há dados de histórico disponíveis)
  * A página de documentação do ISF dinâmico foi reescrita. Leia a seção importante [O que considerar ao ativar o ISF dinâmico](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Ativar “SMB sempre” e “SMB após carboidratos”](#Open-APS-features-enable-smb-always) para usuários do FreeStyle Libre 2 e Libre 3
  * Observação: requer a versão mais recente do xDrip+ ou do Juggluco.
* Novos gatilhos de **Automação**
* Exportação automática de configurações

**Como atualizar**

* Antes de atualizar:
  * **<span style="color:red">Esta versão precisa do Google Android 11.0 ou superior</span>**. Verifique a versão do seu telefone antes de tentar atualizar.
  * Se você usa o driver Combo “antigo” com o dispositivo ruffy, migre para o [driver Combo nativo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) antes de atualizar
  * Você vai perder seus [gráficos adicionais](#AapsScreens-section-g-additional-graphs) na tela inicial durante a atualização: anote sua configuração atual, se necessário, para poder recriá-los depois da atualização.
  * Os [problemas de conexão Bluetooth que algumas pessoas têm no Android 15](../Getting-Started/Phones.md) **NÃO** são resolvidos por esta versão (é um problema do Android, não do **AAPS**). Uma correção está disponível na 3.3.1.2.
  * O botão BYODA na tela inicial não está mais disponível por causa de limitações do Android. Isso foi corrigido na 3.3.1.2.
* Instruções de atualização: siga o guia [Atualizar para uma nova versão](../Maintenance/UpdateToNewVersion.md).
  * É necessária a [versão do Android Studio chamada "Ladybug"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ou superior para compilar esta versão. Se você já tem uma versão mais antiga do Android Studio instalada, pode ser necessário <span style="color:red">configurar a versão da JVM para 21</span>. Veja [Resolução de problemas do Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Dica: se você não quer perder seu histórico do **AAPS**, SEMPRE faça uma ATUALIZAÇÃO e NÃO uma DESINSTALAÇÃO/INSTALAÇÃO. Por precaução, faça backup das configurações atuais do **AAPS** e do APK antigo, para poder voltar a uma versão antiga se algo der errado.
* Depois de atualizar:
  * Defina a nova [configuração “Diretório do AAPS”](#preferences-maintenance-logdirectory) na aba Manutenção.

**Mudanças em detalhe**

**CGMs e bombas**

* [Ativar “SMB sempre” e “SMB após carboidratos”](#Open-APS-features-enable-smb-always) para usuários do FreeStyle Libre 2 e Libre 3 @MilosKozak
* Melhorias no [driver Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * Melhorias na comunicação, incluindo uma nova configuração para contornar problemas em alguns smartphones
  * Mostrar o nível do reservatório no início da ativação
  * Corrigido o erro em que a ativação volta ao início e o usuário não consegue concluir a ativação
  * Retorno sobre o status da sincronização e outros esclarecimentos
* Nova bomba compatível: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Novos CGMs compatíveis: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer e [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Driver Insight reescrito em Kotlin @Philoul
* Removido o driver Combo antigo que dependia do ruffy

**Mudanças na interface**

* [Modo simples](#preferences-simple-mode) ativado por padrão em uma instalação nova @MilosKozak
* Novas opções do [Assistente rápido](#Preferences-quick-wizard) @radicalb
  * O Assistente rápido agora usa a mesma lógica da calculadora para calcular e mostrar o bólus. Agora você pode usar o campo “horário dos carboidratos” no Assistente rápido para fazer um pré-bólus.
* Novo [menu de escala do gráfico](#aaps-screens-main-graph); melhorias na interface do [menu de gráficos adicionais](#AapsScreens-activate-optional-information) @Philoul
* [Melhoria no layout da Configuração](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * As seções agora ficam recolhidas por padrão. Use a seta para expandir.
* Sensibilidade variável visível no AAPSClient
* Melhorias na interface do Assistente de Bólus @kenzo44
* Corrigida a exibição de texto nas abas das bombas ao usar o tema claro @jbr77rr

**Outras funcionalidades**

* [Exportação automática de configurações](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Novo [gatilho de Automação](#automations-automation-triggers) @vanelsberg
  * Ativação do Pod (somente bomba de patch)
* Novos [gatilhos de Automação](#automations-automation-triggers) @jbr77rr
  * Idade da cânula, Idade da insulina, Idade da bateria, Idade do sensor, Nível do reservatório, Nível da bateria da bomba
* Permitido registrar carboidratos negativos @MilosKozak
* Novo parâmetro [“Diretório do AAPS”](#preferences-maintenance-settings) para escolher um diretório de armazenamento diferente do padrão.
* Permitido [registrar insulina com a bomba suspensa](#aaps-screens-buttons-insulin) @jbr77rr
* [Objetivo 2](#objectives-objective2) atualizado @MilosKozak
  * Verificar se a senha mestra está definida e é conhecida
* Carboidratos aleatórios no modo de teste @MilosKozak
* Corrigido erro no cálculo do TDD @MilosKozak
* Comandos SMS: permitido [**não** enviar SMS para mudanças de perfil](#sms-commands-too-many-messages) vindas do NS @MilosKozak

**Smartwatches**

* melhorias no Wear e nos mostradores @Philoul @MilosKozak @olorinmaia
* Blocos no relógio a partir de ações de Automação @Philoul
* Mostradores combinados do AAPS, AAPSClient e AAPSClient2 para monitorar mais pacientes @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Mudanças técnicas**

* [mudança no local dos arquivos de log](#Accessing-logfiles-accessing-logfiles)
* nova estrutura interna de módulos @MilosKozak
* camada de persistência separada do código principal @MilosKozak
* arquivos de compilação reescritos em kts @MilosKozak
* algoritmos reescritos em Kotlin para melhor desempenho @MilosKozak
* muitos testes unitários novos @MilosKozak e outros
* mais código convertido para Kotlin @MilosKozak
* novo gerenciamento de preferências, xml \-\> kotlin @MilosKozak
* nova configuração de CI, CI executada em servidores próprios @MilosKozak
* bibliotecas atualizadas para a versão mais recente, toml @MilosKozak
* migração para Kotlin 2.0, Java 21 @MilosKozak

---

(version3204)=

## [Versão 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Data de lançamento: 27-02-2024

Esta é a última versão que suporta o Android 10. Se você não pode atualizar para o Android 11, [atualize o AAPS para a 3.2.0.4](#update-aaps-3204).

**Mudanças**

- Suporte ao G7 via xDrip
- Correções do Medtrum
- Correção do ícone de Automação
- Correção para passar o objetivo 1

---

(version3200)=

**Versão 3.2.0.0 dedicada a @Philoul**

Data de lançamento: 23-10-2023

**Dicas importantes**

- É necessário o NS 15
- Ao usar websockets no plugin NS v3, os tratamentos registrados pela interface do NS (botão de mais) e por outros aplicativos que usam a API v1 não são enviados ao AAPS. Isso será corrigido em uma versão futura do NS. Sempre use o mesmo cliente (v1 ou v3) no AAPS e no AAPSClient até que o NS mude totalmente para v3 internamente. O mesmo vale para o próprio AAPS e o AAPSClient.
- Os websockets no plugin v3 funcionam de forma parecida com o plugin v1. Sem websockets ativados, o AAPS agenda downloads regulares do NS. Isso deve reduzir o consumo de energia, porque o NS não fica conectado o tempo todo. Por outro lado, isso significa atrasos na troca de dados. Leia [aqui](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) os comentários importantes da equipe de desenvolvimento antes de usar!
- Se você usa o xDrip como fonte de CGM, precisa selecioná-lo novamente após a atualização, por causa de mudanças internas
- O Tidepool pode ser usado no lugar do NS para passar o primeiro objetivo
- Se você envia dados para o xDrip+, precisa configurar o plugin de sincronização do xDrip. Para receber glicoses do AAPS no xDrip, “xDrip+ Sync Follower” precisa ser selecionado como fonte
- Se você quer mudar para o driver ComboV2, o Ruffy precisa ser desinstalado e a bomba precisa ser pareada novamente com o AAPS
- Para usar o plugin DynISF, você precisa iniciar o Objetivo 11 (todos os anteriores precisam estar concluídos para permitir o início do 11)

**Mudanças**

- Driver da bomba EOPatch2 / GlucomenDay @jungsomyeonggithub @MilosKozak
- Driver da bomba ComboV2 (não precisa do Ruffy) @dv1
- Driver Medtrum Nano @jbr7rr
- Suporte à DanaI coreana @MilosKozak
- Suporte ao CGM Glunovo @christinadamianou
- Suporte ao G7 @MilosKozak @rICTx-T1D @khskekec
- Plugin NSClient v3 @MilosKozak
- Suporte ao Tidepool @MilosKozak
- Plugin de suavização @MilosKozak, @justmara, Suavização exponencial @nichi (Tsunami), Suavização por média @jbr7rr
- Plugin DynamicISF @Chris Wilson, @tim2000s
- Mostrador Garmin e suporte a frequência cardíaca (HeartRate) @buessow
- Novo logotipo @thiagomsoares
- Novo mostrador @Philoul
- corrigidos muitos problemas da versão 3.1
- é possível adicionar anotações em mais lugares @Sergey Zorchenko
- Correções na interface @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- novos comandos SMS LOOP LGS/CLOSED @pzadroga
- traduções do Wear @Andries-Smit
- a comunicação com o xDrip foi movida para um módulo separado @MilosKozak
- mudanças internas: versões das bibliotecas atualizadas, migração para rx3, nova estrutura de módulos @MilosKozak
- correções no driver Diaconn @miyeongkim
- mais opções de manutenção do banco de dados @MilosKozak
- O AAPSClient informa se o telefone principal está ligado na tomada @MilosKozak
- Mudança no Assistente de Bólus. Se o CGM não estiver disponível, a porcentagem é ignorada (ou seja, é usado 100%)
- migração para o sistema de compilação kts @MilosKozak
- melhor integração de CI @MilosKozak @buessow
- limpeza dos testes @ryanhaining @MilosKozak
- mais de 110 mil novas linhas de código, 240 mil linhas alteradas, 6884 arquivos alterados

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Comentários importantes sobre o uso da API v3 ou v1 do Nightscout com o AAPS**

v1 é o protocolo antigo, usado para trocar dados entre o site do NS e o servidor do NS. Ele tem muitas limitações
- v1 envia apenas 2 dias de dados
- v1 envia todos os 2 dias de dados a cada reconexão
- usar websockets é obrigatório = conexão permanente, maior consumo de bateria
- quando há desconexões frequentes do NS, a conexão é pausada por 15 minutos para evitar alto uso de dados

v3 é o protocolo novo. Mais seguro e eficiente
- ao usar tokens, você pode definir melhor os direitos de acesso
- o protocolo é mais eficiente nos dois lados (AAPS e NS)
- Ele pode ler até 3 meses de dados do NS
- você pode escolher usar ou não websockets em cada dispositivo (usar significa atualizações mais rápidas; não usar significa menor consumo de energia, mas atualizações mais lentas, ou seja, em minutos)
- O NSClient não é pausado em desconexões

LIMITAÇÕES
- O NS 15 precisa ser usado com o AAPS 3.2
- v3 não vê as atualizações feitas pelo protocolo v1 (provavelmente isso será resolvido em alguma versão futura do NS)
- na direção oposta, por causa do método antigo e pouco eficiente de acompanhar as mudanças, v1 vê as mudanças feitas por v3
- lembre-se de que o NS ainda usa v1 internamente, por isso não é possível registrar dados pela interface web do NS se você usa v3. Você precisa usar o AAPSClient ou SMS se quiser registrar dados remotamente

CONFIGURAÇÃO RECOMENDADA
- por causa de tudo acima, você deve escolher apenas um método e usá-lo em todos os dispositivos (lembre-se de que, no momento em que este texto foi escrito, todos os outros uploaders usam v1). Se você decidir passar para v3, selecione v3 no AAPS e em todos os AAPSClients
- v3 é preferível por ser mais eficiente
- usar ou não websockets com v3 depende da sua preferência
- é ALTAMENTE recomendado deixar o AAPS reunir todos os dados e depois enviá-los ao NS como único uploader. Todos os outros dispositivos/aplicativos devem apenas ler do NS. Assim você evita conflitos e erros de sincronização. Isso também vale para enviar dados de glicose ao NS usando o conector Dexcom Share etc.

---

(version3100)=

**Versão 3.1.0**

Data de lançamento: 19-07-2022

[Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Versão 3.0.0**

Data de lançamento: 31-01-2022

[Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Versão 2.8.2.1

Data de lançamento: 05-10-2021

Esta é a última versão que suporta o Android 8. [Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Versão 2.8.2**

Data de lançamento: 23-01-2021

[Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Versão 2.8.1.1**

Data de lançamento: 12-01-2021

[Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Versão 2.8.0**

Data de lançamento: 01-01-2021

[Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Versão 2.7.0**

Data de lançamento: 24-09-2020

[Notas de versão](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Versão 2.6.1.4**

Data de lançamento: 04-05-2020

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Versão 2.6.1.3**

Data de lançamento: 03-05-2020

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Versão 2.6.1.2**

Data de lançamento: 19-04-2020

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Versão 2.6.1.1**

Data de lançamento: 06-04-2020

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Versão 2.6.1**

Data de lançamento: 21-03-2020

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Versão 2.6.0**

Data de lançamento: 29-02-2020

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Versão 2.5.1**

Data de lançamento: 31-10-2019

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Versão 2.5.0**

Data de lançamento: 26-10-2019

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Versão 2.3**

Data de lançamento: 25-04-2019

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Versão 2.2.2**

Data de lançamento: 07-04-2019

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Versão 2.2**

Data de lançamento: 29-03-2019

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Versão 2.1**

Data de lançamento: 03-03-2019

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Versão 2.0**

Data de lançamento: 03-11-2018

[Notas de versão](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Versão 1.0**

```{admonition} First version of **AAPS**
:class: note

A primeira versão de teste começou em 2015, e o primeiro lançamento foi em 2016.

A cronologia exata desses lançamentos não está disponível no momento, mas, como essa pergunta já foi feita várias vezes, nós a documentamos aqui.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
