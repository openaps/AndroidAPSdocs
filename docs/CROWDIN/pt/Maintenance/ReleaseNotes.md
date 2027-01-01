
# Notas das Versões

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Para atualizar para uma nova versão, siga as instruções do [manual de atualização](UpdateToNewVersion.md). A secção de resolução de problemas da página do manual de atualização também trata as dificuldades mais comuns ao atualizar o **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
Veja [O que mudou no AAPS v4](V4Changes.md) para as alterações de comportamento mais importantes: funcionalidades que mudaram de lugar, mudaram de nome ou foram removidas.
```

Quando houver uma nova atualização disponível, vai receber uma notificação como esta:

![Informação sobre a atualização](../images/AAPS_LoopDisable90days.png)

Se não atualizar até à data de expiração, o **AAPS** muda para Loop aberto.

Veja [Fim de vida](EndOfLife.md) para as datas de fim das versões do AAPS.

**Não ignore a notificação.** As novas versões do **AAPS** trazem correções de segurança importantes. Por isso, todos os utilizadores do **AAPS** têm de atualizar para a versão mais recente o mais depressa possível. É um esforço para tentar melhorar a segurança de cada utilizador do **AAPS** e da comunidade DIY. Obrigado pela sua compreensão.

(maintenance-android-version-aaps-version)=

## Versão do Android e versão do AAPS

Se o seu smartphone usar uma versão do Android anterior ao Android 12, não vai poder usar o AAPS v3.4 e superior, porque este precisa de pelo menos o Android 12.

Para permitir que utilizadores com versões antigas do Android usem versões antigas do AAPS, foram publicadas novas versões que só alteram a verificação da versão. Não foram incluídas outras melhorias.

Encontre a sua versão do Android na tabela abaixo e use a versão do **AAPS** correspondente. O código é transferido de <https://github.com/nightscout/AndroidAPS> usando o branch indicado.

| A sua versão do Android | Versão do AAPS a usar | Branch a transferir                                              |
| ----------------------- | --------------------- | ---------------------------------------------------------------- |
| Android 12 e superior   | Versão mais recente   | [master](https://github.com/nightscout/AndroidAPS) (predefinido) |
| Android 11              | **3.3.2.1**           | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9, 10           | **3.2.0.4**           | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8               | **2.8.2.1**           | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7               | **2.6.2**             | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## Versão WearOS

- O AAPS precisa do WearOS 3.0, 3.2 ou 3.5 (Android 11, nível de API 30) ou mais recente. Os relógios WearOS 2 não são suportados.

```{tip}
O WearOS 5, nível de API 34 (Android 14), tem [limitações](#BuildingAapsWearOs-WearOS5).
```

As versões com título são a última versão para cada versão do Android (veja a tabela acima). As outras versões aparecem entre elas, com as suas notas ou com um link para elas no GitHub.

(latestrelease)=

(version402)=

## Versão 4.0.2

Data de lançamento: 29-12-2026

A 4.0.2 muda a forma como o telefone principal usa o Nightscout. Leia [O telefone principal só envia dados para o Nightscout](#v4changes-nightscout-upload-only) antes de atualizar.

A 4.0.2 precisa do **Nightscout 15.0.9** ou mais recente. Atualize primeiro o Nightscout, veja [Os alimentos são partilhados através do Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
O telefone principal já não aceita tratamentos, alvos temporários, alterações de perfil nem alterações do modo de funcionamento introduzidos no site do Nightscout ou noutras apps. Para fazer alterações a partir de outro telefone, use um [AAPSClient](../RemoteFeatures/ClientMasterControl.md) emparelhado e ligue **Permitir controlo pelos clientes** no telefone principal.
```

**Novidades**

- Wear OS 6 @olorinmaia @t1dude:
  - [Watchface de visão geral](#wearos-overview-watchface): uma watchface simples, parecida com o ecrã principal do telefone
  - As watchfaces são cartões com uma pré-visualização no ecrã **Android Wear** do telefone ([a watchface que o AAPS instala](#wearos-aaps-v4-watchface))
  - Nova complicação **Reservatório** ([Complicações](#Watchfaces-complications))
  - A complicação **Alvo** pode ser uma [barra lateral](#wearos-overview-watchface-side-bars) da Watchface de visão geral, com o tempo restante de um alvo temporário
- Wear OS: um [seletor de alvo temporário](#WearOsSmartwatch-temp-target-picker) com todas as predefinições do telefone, também as que criou. O mosaico Alvo temporário pode mostrar as suas próprias predefinições @olorinmaia

**Alterado**

- Nightscout @MilosKozak:
  - O telefone principal envia sempre todos os seus dados, incluindo a glicose. As definições de envio, de receção de dados do Nightscout e de websockets foram removidas ([Preferências](#Preferences-nsclient-synchronization))
  - O telefone principal só recebe do Nightscout a glicose (quando o Nightscout é a fonte da glicose), a lista de alimentos e os dados de uma sincronização completa. Aquilo a que se chamava modo reforçado está agora sempre ligado ([O que o telefone principal aceita do Nightscout](#client-master-control-hardened-mode))
  - **Permitir controlo pelos clientes** está desligado por predefinição, também no Modo simples. Está em **Gerir → Clientes autorizados** e nas definições do NSClient. Um telefone principal com clientes emparelhados mantém-no ligado
  - O telefone principal só mantém um websocket aberto enquanto o controlo pelos clientes está ligado ou o Nightscout é a fonte da glicose; caso contrário, consulta o Nightscout a cada 5 minutos
  - A sincronização completa só recebe os dados que um telefone principal com o AAPS escreveu. O ficheiro `full_sync_all` em `AAPS/extra` faz com que uma sincronização completa receba tudo ([Resolução de problemas do NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - Uma notificação explica a mudança uma vez depois da atualização, no telefone principal e no AAPSClient
  - É necessário o Nightscout 15.0.9 ou mais recente. Com um Nightscout mais antigo, o AAPS mostra um aviso ([Os alimentos são partilhados através do Nightscout](#v4changes-food-sync))
- Alimentos @MilosKozak:
  - Um alimento adicionado ou alterado no Nightscout chega ao AAPS sem uma sincronização completa (#5675)
  - O telefone principal envia as suas alterações de alimentos para o Nightscout. Um AAPSClient emparelhado com a função Cuidador altera os alimentos através do telefone principal ([Os alimentos são partilhados através do Nightscout](#v4changes-food-sync))
- [Cenas](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - Uma cena em curso controla o alvo temporário e o perfil: não podem ser alterados fora da cena, exceto um alvo temporário Hipo ([O que não pode alterar enquanto uma cena está em curso](#scenes-locks))
  - A cena em curso pode ser alterada enquanto decorre; a sua percentagem do perfil muda em passos de 5 ([Alterar a cena em curso](#scenes-change-running))
  - O cartão **Em curso** inicia uma cena com valores que define durante algum tempo, sem a guardar na sua lista de cenas ([A cena Em curso](#scenes-ongoing))
  - Uma cena guarda o seu próprio valor do alvo. **Carregar alvo de** copia o alvo de uma predefinição de alvo temporário
- [Automatização](../DailyLifeWithAaps/Automations.md): nova ação **Parar cena** @olorinmaia
- Ecrã principal @MilosKozak:
  - Novo bloco de estado: o modo de funcionamento é desenhado à volta do círculo da glicose, e os chips mostram o que o loop faz agora com a insulina e mostram também a sensibilidade por palavras ([Bloco de estado](#aaps-screens-profile--target))
  - A barra superior esconde-se em todas as disposições do ecrã. Um botão de menu e um botão de definições ficam ao lado da cápsula do perfil
  - Os [widgets](../DailyLifeWithAaps/Widgets.md) **Widget AAPS** e **Círculo de glicose AAPS** têm o aspeto do bloco de estado do ecrã principal
- [Configuração](#configuration-v4): um cartão por categoria. Um toque num plugin abre-o, o botão de troca muda-o @MilosKozak
- Definições: uma faixa avisa quando o Modo simples oculta definições ([Modo simples](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - O AAPS verifica o número de série e o firmware da bomba no emparelhamento
  - Só são oferecidas as velocidades do bólus 1,5 U/min e 3 U/min: a uma velocidade mais rápida, a bomba administra apenas uma parte do bólus. Uma velocidade mais rápida escolhida antes passa para 3 U/min (#5869)
  - Uma mudança de reservatório ou de bateria com o conjunto de infusão antigo tem um passo para purgar o ar antes de a bomba voltar à placa base (#5854)
  - As automatizações sobre o nível baixo do reservatório já não são executadas no arranque da app, enquanto o nível ainda não é conhecido (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - A insulina máxima por hora e a insulina máxima diária estão em unidades de insulina, também com uma insulina concentrada. Antes, com U200, o patch parava no dobro do valor
  - O assistente de mudança de patch muda para a insulina escolhida no passo da insulina, antes da purga
  - Um patch que para sozinho a administração de insulina durante a ativação fica ativado, e o último ecrã diz porque parou
- Exportação de definições pela [Automatização](../DailyLifeWithAaps/Automations.md): a ação espera pelo envio para a nuvem e falha quando um dos locais escolhidos falha @MilosKozak
- Assistente de Perfil: uma idade acima de 18 recebe o perfil da idade 18 (#5689) @MilosKozak

**Contribuidores**

@MilosKozak @olorinmaia @Philoul @t1dude

Lista completa de alterações: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Versão 4.0.1

Data de lançamento: 30-11-2026

A 4.0.1 é sobretudo uma versão de correções da 4.0.0. Atualize, por favor.

**Novidades**

- [Ecrã principal](#the-homescreen): um design mais calmo. A glicose fica no topo; a basal, os SMB e os tratamentos são desenhados no gráfico de glicose; linhas mais discretas e uma grelha pontilhada @MilosKozak
- [Pesquisa global](../DailyLifeWithAaps/GlobalSearch.md): pesquisas recentes, cada uma pode ser eliminada @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (fora dos EUA) através do Leitor de notificações @BernhardRo
- xDrip: a fonte Libre 3 é reconhecida como Libre 3 @ahaarrestad
- [Estatísticas](../Maintenance/Reviewing.md): eA1c e GMI também em mmol/mol; o PGR usa a fórmula do artigo científico @MilosKozak
- Bombas: uma bomba que já não responde pode ser removida @MilosKozak
- DanaR: opção de reservatório baixo @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Purgar/Preencher está de volta @MilosKozak
- [Cenas](../DailyLifeWithAaps/Scenes.md): alvo temporário no modelo Sono @MilosKozak
- Idioma: hebraico adicionado @MilosKozak

**Correções**

- Bombas @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: um bólus, uma basal temporária ou um bólus prolongado cuja resposta se perdeu é verificado na bomba, e um bólus parado só conta o que foi administrado
  - Dana RS/i: o emparelhamento já não falha por causa de uma associação Bluetooth antiga ou de uma segunda resposta à verificação da bomba
  - Omnipod DASH: um bólus de 16,15 U já não é recusado
  - Escrita do perfil: uma escrita que a bomba não fez já não é dada como feita
  - [Mudança de insulina](../AdvancedOptions/InsulinConcentration.md): alarme, e nenhuma dose, até a bomba ter a nova concentração
  - Combo: cada bloqueio por erro da bomba termina quando o seu tempo acaba
- [Carelevo](../CompatiblePumps/CareLevo.md): o guia de enchimento da insulina usa 1 ml, como na app oficial @Kisu-Choi
- Loop e cálculos @MilosKozak:
  - [FSI Dinâmico](../DailyLifeWithAaps/DynamicISF.md): uma TID de 0 já não para o loop
  - Um erro num passo do gráfico ou no registo do AMA já não faz saltar a execução do loop
  - AutoISF: o intervalo de glicose do rácio de administração SMB é mostrado na unidade do perfil
  - Autoajuste: correções para bólus prolongados, dias sem glicose e pontos de FSI sem insulina a atuar
- Nightscout e clientes @MilosKozak:
  - Um tratamento com erro já não para a sincronização, e as durações «sem fim» mantêm-se
  - Um espaço no endereço do Nightscout já não faz a app falhar
  - Um AAPSClient atualizado mantém a DAI dos seus registos
  - Um cliente que deixou de enviar dados já não mostra o seu último nível de bateria
  - O reservatório pode ser «desconhecido», em vez de 0, no Nightscout, no relógio e na automatização
- Proteção e definições @MilosKozak:
  - Um só pedido para todas as solicitações, a senha mestre funciona sempre, a impressão digital é pedida de novo quando o sistema a interrompeu
  - Armazenamento das definições: escrita mais segura e melhor gestão da Keystore
  - Mudar de plugin pede a senha das definições, também a partir da pesquisa (veja [Configuração](../SettingUpAaps/ConfigBuilder.md))
  - O Comunicador SMS continua ativado depois de uma atualização a partir da 3.x
  - Importação: a insulina de uma cópia de segurança da 3.x é adicionada à lista de insulinas
- Notificações: o som para quando um alarme urgente sem ações é afastado com um deslize @jbr7rr
- Automatização: uma nova condição de glicose começa no valor mais baixo, e uma escolha no editor de acionadores aparece logo @sashasochka @olorinmaia
- Gráficos: os gráficos por baixo da glicose seguem o zoom da glicose também com pouco histórico @olorinmaia; a leitura mais recente já não falta @MilosKozak
- Seletor de locais: os nomes dos locais estão traduzidos @olorinmaia
- Ecrã principal: cores dos níveis de estado, botões de introdução com deslocamento, texto da Now bar da Samsung @premnirmal
- Sem clarão branco entre ecrãs @mcnelson
- Alimentos do NS: um valor decimal já não faz perder toda a lista de alimentos @Philoul
- Idiomas da direita para a esquerda: os gráficos continuam da esquerda para a direita, o delta mantém o sinal à frente @MilosKozak
- Os valores de glicose são arredondados, não truncados @MilosKozak
- Muitas correções mais pequenas nos ecrãs: janelas baixas, nomes longos, orientação horizontal, tema claro @MilosKozak
- Traduções: obrigado a todos os tradutores no Crowdin

**Contribuidores**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Lista completa de alterações: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Versão 4.0.0**

Data de lançamento: 31-10-2026

**Novas funcionalidades**

- Nova interface: a app do telefone foi reconstruída em Jetpack Compose @MilosKozak
- [Pesquisa global](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Migração para Kotlin Multiplatform, cliente para Windows, Mac, Linux (computador) e iOS @MilosKozak
- [Cenas](../DailyLifeWithAaps/Scenes.md): guardar um conjunto de ações e executá-las em conjunto @MilosKozak
- [Controlo principal ↔ cliente](../RemoteFeatures/ClientMasterControl.md): enviar comandos de um telefone cliente para o principal @MilosKozak
  - [Funções dos clientes](#client-master-control-roles): Só leitura, Refeições, Cuidador ou Admin para cada cliente @MilosKozak
  - [Modo reforçado](#client-master-control-hardened-mode): com o controlo pelos clientes ativo, o principal só aceita alterações de clientes emparelhados @MilosKozak
  - Emparelhamento com um código QR, que também configura o Nightscout no cliente, ou com um PIN; o segredo de emparelhamento é substituído logo após o emparelhamento @MilosKozak
  - [Token próprio do Nightscout](#client-master-control-own-token) para cada cliente, só com os direitos de que o cliente precisa @MilosKozak
- Suporte da [concentração da insulina](../AdvancedOptions/InsulinConcentration.md) (U200, U500) nas bombas, no assistente e nos perfis @Philoul @MilosKozak
- Gestão das insulinas: catálogo de insulinas, nomes curtos, seleção no perfil e no assistente @Philoul
- Plugin de calibração @MilosKozak
- [Suavização](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- Novas [ações de automatização](#automations-automation-action): **Alterar suavização** @olorinmaia, e **Executar**, **Ativar** ou **Desativar cena** @MilosKozak
- [Rotação dos locais](#Aapsscreens-site-rotation): registar e rodar os locais de infusão @Philoul @MilosKozak
- Revisão do [Autoajuste](../AdvancedOptions/Autotune.md) @Philoul
- Novos [widgets](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Acessibilidade: a app do telefone funciona com um leitor de ecrã - controlos com nome, estado falado, descrições dos gráficos e cabeçalhos para navegar depressa @MilosKozak
- [Importação das definições](../Maintenance/ExportImportSettings.md): pode manter as definições da bomba @MilosKozak
- A notificação permanente usa as atualizações em direto do Android, com suporte da Now bar da Samsung e do delta @premnirmal
- Gráfico da glicose: [manter premido](#aaps-screens-graph-press-and-hold) para ver os valores numa leitura, em todos os gráficos da visão geral @t1dude @olorinmaia
- Melhorias de desempenho @MilosKozak
- eCarbs automáticos no Assistente de Bólus @MilosKozak

**Novos dispositivos**

- **CareLevo**: novo [controlador da bomba](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: suporte @MilosKozak
- **Instara**: nova fonte CGM @leohunt

**Melhorias nos controladores das bombas**

- Ecrãs de visão geral das bombas reconstruídos para Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn e Equil @MilosKozak
- **Omnipod DASH**: códigos Ref como no PDM e descrições de falhas fáceis de ler, compensação do desvio sempre ligada, melhor informação sobre o tipo de bólus @nl-ruud
- **Omnipod**: data de fim fixa para Dash e Eros @mcnelson
- **DanaR, RS**: emulador da bomba para testes @MilosKozak
- **Equil**: emulador da bomba para testes @MilosKozak
- Muitas correções nas bombas e no loop @MilosKozak e outros

**Wear OS**

- [App do relógio](../WearOS/WearOsSmartwatch.md) reconstruída em Compose, novos mosaicos e complicações, instalação automática da watchface (Watch Face Push) no Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface disponível para WearOS 6.0 (GW7, GW8, GW9...) com uma watchface WFF própria @Philoul @olorinmaia
- A CustomWatchface pode agora incluir 5 espaços para complicações que pode personalizar (nova funcionalidade só disponível para relógios mais antigos) @Philoul
- Nova [watchface WFF baseada nas complicações do AAPS](#wearos-complications-watchface-setup) @olorinmaia
- Correções no resultado do Assistente de Bólus e do Assistente Rápido @olorinmaia
- Novo gráfico da glicose e atividade do Modo de funcionamento no menu principal @olorinmaia
- Assistente de Bólus: página [Tipo de refeição](#WearOsSmartwatch-wizard-meal-type), que divide os hidratos como o assistente do telefone, e [Hora dos hidratos](#WearOsSmartwatch-wizard-carb-time) com o lembrete *Hora de comer* no relógio @olorinmaia
- [Alarmes do telefone no relógio](#WearOsSmartwatch-phone-alarms): o relógio mostra o alarme e oferece Silenciar e Silenciar 5 min @olorinmaia

**Compilação**

- Workflows de CI para compilações de tags/branches, correspondência das versões do JDK @Angus-repo

**Contribuidores**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Lista completa de alterações: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Versão 3.4.2.6

- Equil: melhor estabilidade @MilosKozak

---

(version3425)=

**Versão 3.4.2.5**

- Equil: corrigida uma condição de corrida @MilosKozak

---

(version3424)=

**Versão 3.4.2.4**

- Correções da Equil @MilosKozak
- Correção da sincronização do perfil com o NS @MilosKozak

---

(version3423)=

**Versão 3.4.2.3**

- Dash: resolução do desvio @nl-ruud
- NSClientV3: corrigido o intervalo sem dados após nova ligação @MilosKozak
- Automatização: corrigida a desserialização @MilosKozak
- Equil: corrigido o relatório da bateria @MilosKozak
- Workflow de limpeza @vanelsberg
- Equil: melhor recuperação de erros @MilosKozak
- DanaRS: corrigida a comunicação com a bomba doméstica @MilosKozak
- Insight: corrigida a sincronização das basais temporárias @MilosKozak
- Dash: corrigido erro na ativação @nl-ruud

---

(version3422)=

**Versão 3.4.2.2**

- Correção de problemas com a Equil e a Medtronic
- Maior segurança da Medtrum

---

(version3421)=

**Versão 3.4.2.1**

- Equil: corrigidos o emparelhamento e a caixa de diálogo de progresso @MilosKozak

---

(version3420)=

**Versão 3.4.2.0**

Data de lançamento: 02-04-2026

- Equil: corrigida a resistência para diferentes modelos @hhfcvmars
- Tidepool: corrigida a sessão @MilosKozak
- Medtrum: corrigido o processo de ativação, evitando um duplo enchimento @MilosKozak
- HCA: corrigido o cálculo dos HCA (cobre um caso limite perigoso) @MilosKozak

---

(version3410)=

**Versão 3.4.1.0**

Data de lançamento: 08-03-2026

**Núcleo**

- Correção do tratamento da hora de verão @MilosKozak
- Melhorada e unificada a identificação do alvo normal (mgdl > 99, mmol > 5.5) @MilosKozak
- SMS: RESTART protegido por PIN @MilosKozak
- Manutenção: avisar se for selecionada a pasta errada @MilosKozak

**Melhorias nos controladores das bombas**

- **Omnipod DASH**: código do driver BLE reorganizado e movido para o módulo omnipod/common @jwoglom
- **Omnipod DASH**: tentativa de corrigir o estado da ligação @MilosKozak
- **Omnipod**: validar o perfil antes da ativação do pod, para não desperdiçar pods (#4534) @brianV
- **Medtronic**: corrigido o mesmo tipo de codificação mostrado na caixa de diálogo das definições @mifi100
- **Medtronic**: preparar classes comuns das bombas (preparação para a Tandem) @andy-rozman
- **RileyLink**: correção da codificação (#4519) @mifi100
- **Equil**: maior compatibilidade de bombas de insulina pelo prefixo do número de série (#4510) @hhfcvmars
- **Equil**: adicionados registos @MilosKozak
- **Diaconn G8**: corrigido erro na sincronização do registo e adicionado suporte do firmware 3.58+ @miyeongkim
- **Diaconn**: corrigida a conversão da unidade da duração da basal temporária @miyeongkim
- **Diaconn**: usar commandQueue.loadEvents() para sincronizar o histórico @miyeongkim
- Permitir a administração de insulina com o loop suspenso, mas com a bomba disponível @cschuijt

**Nuvem / Cópia de segurança**

- Adicionada a cópia de segurança para o Google Drive @Angus-repo
- Avisar a interface quando o estado de erro do armazenamento na nuvem muda @Angus-repo
- Permitir armazenamento local e na nuvem ao mesmo tempo @Angus-repo

**Tidepool**

- Melhorada a migração do Tidepool para OAuth2 @MilosKozak
- Corrigido o estado BLOCKED do Tidepool sem fim, corrigida a rejeição de SSID vazios @michaeln-synapse

**ClienteNS**

- NSCv3: melhor nova ligação @MilosKozak

**Wear OS**

- Mostrar a nova IA no resultado do assistente se a IA for usada nos cálculos @olorinmaia
- Corrigido o BolusProgress no Wear com o valor total @Philoul

**Interface**

- Melhorado o ícone ic_none da Rotação dos locais @Philoul
- Corrigida a definição da rotação dos locais da bomba que não era usada @samfundev

**Contribuidores**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Versão 3.4.0.0**

Data de lançamento: 31-12-2025

**Antes de atualizar:**

* Esta versão precisa do Google Android 12.0 ou superior. Verifique a versão do seu telefone antes de tentar atualizar.
* Atualize para o Android Studio mais recente ou, melhor, use a compilação no navegador.

**Novas funcionalidades**

* Modo de funcionamento @MilosKozak
  * Mostrar o [histórico do estado do loop](#AapsScreens-running-mode) nos separadores dos tratamentos
  * Mostrar e permitir alterar o [estado do loop a partir do AAPSClient](#RemoteControl_aapsclient).<br>NB: precisa da definição [ClienteNS > Sincronização > Receber modo de funcionamento do NS](#Preferences-nsclient-synchronization)
* [Novos CGM](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* Suporte da [Rotação dos locais](#Aapsscreens-site-rotation) @Philoul
* Nova [ação de automatização](#automations-automation-action): ativar ou desativar os SMB @MilosKozak
* O CGM Syai é uma [fonte fiável](#GettingStarted-TrustedBGSource) e suporta filtragem avançada @MilosKozak

**Melhorias no Wear OS**

* consumo de bateria muito menor @MilosKozak
* melhorias e correções na interface @olorinmaia
* código quase todo reescrito para corresponder ao nível atual das bibliotecas (antes WearOS 2) @MilosKozak
* 2 novas complicações para dados alargados @Philoul
* Migração para o fornecedor moderno de complicações com DataStore @MilosKozak

**Correções de fugas de memória**

* Corrigidas fugas de memória no código @MilosKozak
* Adicionado o relatório de fugas de memória do LeakCanary ao Firebase Crashlytics @MilosKozak

**Melhorias nos controladores das bombas**

* **DanaI**: corrigidos problemas de desligamento @MilosKozak
* **RileyLink**: comunicação mais rápida com menos atrasos @mifi100
* **Medtrum**: adicionada a apresentação da hora de ativação e da idade do patch @vanelsberg, correção das maiúsculas na senha @MilosKozak
* **Combo**: corrigidas condições de corrida nos testes @MilosKozak @dv1
* **Equil**: conectividade otimizada, menor consumo de bateria @MilosKozak

**Sincronização com o Nightscout**

* Melhor eliminação de duplicados em caso de falha do NS @MilosKozak

**Melhorias de interface e experiência de utilização**

* várias melhorias @MilosKozak @Philoul @olorinmaia

**Automatização**

* Nova ação de controlo do SMB: ativar/desativar o SMB por automatização @MilosKozak

**Testes**

* Adicionados testes unitários completos para as bombas Equil, Eopatch, Dana e Medtronic @MilosKozak
* Melhor estabilidade e cobertura dos testes em vários módulos @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (suporte da nova autenticação do Tidepool) @MilosKozak

---

(version3321)=

## Versão 3.3.2.1

Data de lançamento: 13-08-2025

- Corrigida a ligação Bluetooth do Omnipod no Android 16
- Processo de CI (compilação no navegador)
- Correção da conversão mmol-mgdl
- Correção da escolha de hora errada nas caixas de diálogo em alguns fusos horários
- Correção da leitura das chaves no modo simples
- Correção das previsões em falta no Wear
- Configuração melhorada
- Sincronização completa do NSCv3 melhorada

---

(version3300)=

**Versão 3.3.2.0**

Data de lançamento: 27-03-2025

**Como atualizar**

* Para compilar esta versão, é necessária a [versão do Android Studio chamada "Meerkat"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ou superior. Se já compilou uma versão 3.3.x, tem de atualizar o Android Studio novamente.

(version-enforcement)=

**A partir desta versão, as notificações e a imposição da versão foram simplificadas e suavizadas, e funcionam assim:**

*  Sem expiração quando o dispositivo está offline (sem ligação à internet). Isto significa que já não há períodos de tolerância de 60 e 90 dias.
*  Após a expiração, o modo SGB é imposto
*  Vai receber avisos/notificações com menos frequência:
   - faltam 28 dias ou mais: a cada 7 dias
   - faltam 27–14 dias: a cada 3 dias
   - depois, uma vez por dia
   - A notificação é gerada depois do meio-dia, para não o incomodar durante a noite
* Há só 2 tipos de notificação
   - Nova versão disponível (não tem efeito no AAPS)
   - A aplicação expira numa data no futuro (ainda sem efeito no AAPS) / expirou (o AAPS passa para o modo SGB)

**Novidades**

* Comando SMS RESTART @MilosKozak
* Parâmetros da troca de perfil no relógio @olorinmaia
* Modo escuro na watchface AAPS V2 @olorinmaia
* Melhorias na troca de dados do G7 @olorinmaia
* Configuração do widget @MilosKozak
* Melhorias na interface dos botões de opção @olorinmaia
* Automatização: escolha da posição no mapa @MilosKozak
* Versão visível nos ecrãs principais @MilosKozak
* É obrigatório compilar com o sistema git existente (sem transferências em zip)
* Mostrar a versão no ecrã principal @MilosKozak
* Melhorias no envio para o Tidepool @ConstantinMatheis

**Correções de erros**

* Correção do unbonding do Dash @Andreas
* Correções do Garmin @robertbuessow @suside
* Correção da apresentação da IA nas caixas de diálogo @olorinmaia
* Melhorias na ortografia e na validação dos Objetivos @MilosKozak
* Corrigida a apresentação das basais temporárias emuladas @MilosKozak
* Corrigida uma forma de contornar a segurança @tdrkDev

---

**Versão 3.3.1.3**

Data de lançamento: 21-01-2025

**Correções de erros**

* Dash: o bonding é opcional (desligado por predefinição) @MilosKozak
* Equil: corrigido o bólus de 10+ U, melhorias nos alarmes @EquilHack
* Garmin: melhorias no relógio @swissalpine
* Melhorias no relógio @olorinmaia
* Controlar o estado do loop a partir do relógio @tdrkDev
* Melhorias de estabilidade

*  **Pode ser preciso fazer de novo a [configuração do Autenticador](#sms-commands-authenticator-setup).**

---

**Versão 3.3.1.2**

Data de lançamento: 15-01-2025

**Como atualizar**

* Para compilar esta versão, é necessária a [versão do Android Studio chamada "Ladybug Feature Drop"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ou superior. **Não é o mesmo que o "Ladybug" simples.** Se já compilou uma versão 3.3.x, tem de atualizar o Android Studio novamente.

**Correções de erros**

* Dash: usar bonding no Android 15+
* Reposto o botão Dexcom na Visão geral
* Equil: permitido remover uma bomba que não funciona
* Avisar quando o fator de ajuste do DynISF é zero
* NSCv3: resolvida a comunicação por websocket em telefones com a hora ligeiramente diferente
* Comandos SMS: corrigida a OneTimePassword. **Pode ser preciso fazer de novo a [configuração do Autenticador](#sms-commands-authenticator-setup).**
* Corrigido o problema em que algumas preferências deixavam de poder ser editadas.
* Corrigida a reposição da senha mestre com a bomba virtual.
* Corrigida a importação de ficheiros grandes de cópia de segurança das definições.

---

**Versão 3.3.1.0**

Data de lançamento: 06-01-2025

**Alterações na interface**

* [Adicionadas cores para distinguir o AAPSClient do AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Melhorados o layout e os ícones das Ações do utilizador

**Outras funcionalidades**

* Novo gatilho de automatização: [número de passos](#screen-heart-rate-steps) @Roman Rihter
* Permitido receber tudo na sincronização completa do NSCv3 (incluindo dados antes não sincronizados, como as basais temporárias) @MilosKozak
* NSClient v3: o Anúncio passa a funcionar (_ou seja,_ do AAPSClient para o AAPS) @MilosKozak

**Alterações técnicas e correções de erros**

* Corrigida falha do Insight @philoul
* Corrigida a criação de demasiadas entradas deviceStatus no Nightscout @MilosKozak
* Corrigida a absorção dos hidratos @MilosKozak
* Corrigida a cor dos RadioButtons e CheckBoxes @MilosKozak
* Corrigido erro na migração da percentagem do DynISF @MilosKozak
* Corrigida notificação do DynISF fora do lugar @MilosKozak
* Corrigido erro nas watchfaces @philoul

---

**Versão 3.3.0.0**

Data de lançamento: 29-12-2024

**Principais funcionalidades**

* A funcionalidade **[FSI Dinâmico](../DailyLifeWithAaps/DynamicISF.md)** já não é um plugin separado, mas passa a ser uma opção do plugin [OpenAPS SMB](#Config-Builder-aps), com algumas alterações no seu comportamento:
  * A **Troca de Perfil** e a **Percentagem do Perfil** passam a ser tidas em conta no **FSI Dinâmico** quanto à força da sensibilidade dinâmica
  * O **FSI** médio das últimas 24 h é calculado e este valor é usado no assistente de bólus e no cálculo dos **HCA**. O valor do **FSI do perfil** já não é usado (exceto como alternativa quando os dados do histórico não estão disponíveis)
  * A página de documentação do DynamicISF foi reescrita. Leia a secção importante [O que considerar ao ativar o FSI Dinâmico](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Ativar “SMB sempre” e “SMB depois de hidratos”](#Open-APS-features-enable-smb-always) para utilizadores de FreeStyle Libre 2 e Libre 3
  * Nota: precisa da versão mais recente do xDrip+ ou do Juggluco.
* Novos gatilhos de **Automatização**
* Exportação automática das definições

**Como atualizar**

* Antes de atualizar:
  * **<span style="color:red">Esta versão precisa do Google Android 11.0 ou superior</span>**. Verifique a versão do seu telefone antes de tentar atualizar.
  * Se usar o controlador Combo “antigo” com o dispositivo ruffy, mude para o [controlador Combo nativo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) antes de atualizar
  * Durante a atualização vai perder os seus [gráficos adicionais](#AapsScreens-section-g-additional-graphs) no ecrã principal: se for preciso, tome nota da sua configuração atual, para os poder criar de novo depois da atualização.
  * Os [problemas de ligação Bluetooth que algumas pessoas têm no Android 15](../Getting-Started/Phones.md) **NÃO** são resolvidos por esta versão (é um problema do Android, não do **AAPS**). Há uma correção disponível na 3.3.1.2.
  * O botão BYODA no ecrã principal já não está disponível, devido a limitações do Android. Isto está corrigido na 3.3.1.2.
* Instruções de atualização: siga o guia [Atualizar para uma nova versão](../Maintenance/UpdateToNewVersion.md).
  * Para compilar esta versão, é necessária a [versão do Android Studio chamada "Ladybug"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) ou superior. Se já tiver instalada uma versão mais antiga do Android Studio, pode ter de <span style="color:red">configurar a versão da JVM para 21</span>. Veja [Resolução de problemas do Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Dica: se não quiser perder o histórico do **AAPS**, faça SEMPRE uma ATUALIZAÇÃO e NÃO uma DESINSTALAÇÃO/INSTALAÇÃO. Por precaução, faça uma cópia de segurança das definições atuais do **AAPS** e guarde o APK antigo, para poder voltar a uma versão antiga se algo correr mal.
* Depois de atualizar:
  * Defina a nova [definição “Pasta do AAPS”](#preferences-maintenance-logdirectory), no separador Manutenção.

**Alterações detalhadas**

**CGM e bombas**

* [Ativar “SMB sempre” e “SMB depois de hidratos”](#Open-APS-features-enable-smb-always) para utilizadores de FreeStyle Libre 2 e Libre 3 @MilosKozak
* Melhorias no [controlador Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * Melhorias na comunicação, incluindo uma nova definição para contornar problemas em alguns smartphones
  * Mostrar o nível do reservatório no início da ativação
  * Corrigido o erro em que a ativação voltava ao início e o utilizador não conseguia terminar a ativação
  * Informação sobre o estado da sincronização e outros esclarecimentos
* Nova bomba suportada: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Novos CGM suportados: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer e [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Controlador Insight reescrito em kotlin @Philoul
* Removido o antigo controlador Combo dependente do ruffy

**Alterações na interface**

* [Modo simples](#preferences-simple-mode) ativo por predefinição numa instalação nova @MilosKozak
* Novas opções do [Assistente Rápido](#Preferences-quick-wizard) @radicalb
  * O Assistente Rápido usa agora a mesma lógica da calculadora para calcular e mostrar o bólus. Agora pode usar o campo «Hora dos hidratos» no Assistente Rápido para fazer um pré-bólus.
* Novo [menu de escala do gráfico](#aaps-screens-main-graph); melhorias na interface do [menu de gráficos adicionais](#AapsScreens-activate-optional-information) @Philoul
* [Melhoria do layout da Configuração](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * As secções estão agora fechadas por predefinição. Use a seta para as abrir.
* Sensibilidade variável visível no AAPSClient
* Melhorias na interface do Assistente de Bólus @kenzo44
* Corrigida a apresentação do texto nos separadores das bombas com o tema claro @jbr77rr

**Outras funcionalidades**

* [Exportação automática das definições](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Novo [gatilho de Automatização](#automations-automation-triggers) @vanelsberg
  * Ativação do Pod (só bombas patch)
* Novos [gatilhos de Automatização](#automations-automation-triggers) @jbr77rr
  * Idade da cânula, Idade da insulina, Idade da bateria, Idade do sensor, Nível do reservatório, Nível da bateria da bomba
* Permitida a introdução de hidratos negativos @MilosKozak
* Novo parâmetro [“Pasta do AAPS”](#preferences-maintenance-settings) para escolher uma pasta de armazenamento diferente da predefinida.
* Permitidos [registos de insulina com a bomba suspensa](#aaps-screens-buttons-insulin) @jbr77rr
* [Objetivo 2](#objectives-objective2) atualizado @MilosKozak
  * Verificar que a senha mestre está definida e é conhecida
* Hidratos aleatórios no modo de teste @MilosKozak
* Corrigido erro no cálculo da TID @MilosKozak
* Comandos SMS: é possível [**não** enviar SMS para a alteração de perfil](#sms-commands-too-many-messages) vinda do NS @MilosKozak

**Smartwatches**

* melhorias no Wear e nas watchfaces @Philoul @MilosKozak @olorinmaia
* Mosaicos do relógio a partir de ações da Automatização @Philoul
* Watchfaces combinadas do AAPS, AAPSClient e AAPSClient2 para acompanhar mais pacientes @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Alterações técnicas**

* [mudança do local dos ficheiros de registo](#Accessing-logfiles-accessing-logfiles)
* nova estrutura interna de módulos @MilosKozak
* camada de persistência separada do código principal @MilosKozak
* ficheiros de compilação reescritos em kts @MilosKozak
* algoritmos reescritos em kotlin para melhor desempenho @MilosKozak
* muitos novos testes unitários @MilosKozak e outros
* mais código convertido para kotlin @MilosKozak
* nova gestão das preferências, xml \-\> kotlin @MilosKozak
* nova configuração de CI, CI a correr em servidores próprios @MilosKozak
* bibliotecas atualizadas para a versão mais recente, toml @MilosKozak
* migração para kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Versão 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Data de lançamento: 27-02-2024

Esta é a última versão que suporta o Android 10. Se não puder atualizar para o Android 11, [atualize o AAPS para a 3.2.0.4](#update-aaps-3204).

**Alterações**

- Suporte do G7 via xDrip
- Correções do Medtrum
- Correção do ícone da Automatização
- Correção da passagem do objetivo 1

---

(version3200)=

**Versão 3.2.0.0 dedicada a @Philoul**

Data de lançamento: 23-10-2023

**Notas importantes**

- É necessário o NS 15
- Ao usar websockets no plugin NS v3, os tratamentos introduzidos pela interface do NS (botão mais) e por outras aplicações que usam a API v1 não são enviados para o AAPS. Isto será corrigido numa versão futura do NS. Use sempre o mesmo cliente (v1 ou v3) no AAPS e no AAPSClient até o NS passar totalmente para a v3 internamente. O mesmo é válido para o próprio AAPS e o AAPSClient.
- Os websockets no plugin v3 funcionam de forma semelhante ao plugin v1. Sem websockets ativos, o AAPS agenda transferências regulares do NS, o que deve levar a um menor consumo de energia, porque o NS não está sempre ligado. Por outro lado, isto significa atrasos na troca de dados. Leia [aqui](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) as notas importantes da equipa de desenvolvimento antes de a usar!
- Se usar o xDrip como fonte CGM, tem de o selecionar novamente após a atualização, devido a alterações internas
- O Tidepool pode ser usado em vez do NS para passar o primeiro objetivo
- Se enviar dados para o xDrip+, tem de configurar o plugin de sincronização do xDrip. Para receber os valores de glicose do AAPS no xDrip, tem de selecionar “xDrip+ Sync Follower” como fonte
- Se quiser mudar para o controlador ComboV2, tem de desinstalar o Ruffy e emparelhar a bomba novamente com o AAPS
- Para usar o plugin DynISF tem de iniciar o Objetivo 11 (todos os anteriores têm de estar terminados para poder iniciar o 11)

**Alterações**

- Controlador da bomba EOPatch2 / GlucomenDay @jungsomyeonggithub @MilosKozak
- Controlador da bomba ComboV2 (não precisa do Ruffy) @dv1
- Controlador Medtrum Nano @jbr7rr
- Suporte para a DanaI coreana @MilosKozak
- Suporte para o CGM Glunovo @christinadamianou
- Suporte para o G7 @MilosKozak @rICTx-T1D @khskekec
- Plugin NSClient v3 @MilosKozak
- Suporte para o Tidepool @MilosKozak
- Plugin de suavização @MilosKozak, @justmara, suavização exponencial @nichi (Tsunami), suavização por média @jbr7rr
- Plugin DynamicISF @Chris Wilson, @tim2000s
- Watchface Garmin e suporte de frequência cardíaca @buessow
- Novo logótipo @thiagomsoares
- Nova watchface @Philoul
- corrigidos muitos problemas da versão 3.1
- é possível adicionar notas em mais locais @Sergey Zorchenko
- Correções da interface @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- novos comandos SMS LOOP LGS/CLOSED @pzadroga
- traduções do Wear @Andries-Smit
- a comunicação com o xDrip passou para um módulo separado @MilosKozak
- alterações internas: versões das bibliotecas atualizadas, migração para rx3, nova estrutura de módulos @MilosKozak
- Correções no controlador Diaconn @miyeongkim
- mais opções de manutenção da base de dados @MilosKozak
- O AAPSClient mostra se o telefone principal está ligado à corrente @MilosKozak
- Alteração no Assistente de Bólus. Se o CGM não estiver disponível, a percentagem é ignorada (ou seja, é usado 100%)
- migração para o sistema de compilação kts @MilosKozak
- integração CI melhorada @MilosKozak @buessow
- limpeza dos testes @ryanhaining @MilosKozak
- mais de 110 mil novas linhas de código, 240 mil linhas alteradas, 6884 ficheiros alterados

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Notas importantes sobre o uso da API v3 em vez da v1 do Nightscout com o AAPS**

A v1 é o protocolo antigo usado para trocar dados entre o site do NS e o servidor do NS. Tem muitas limitações
- A v1 envia só 2 dias de dados
- a v1 envia todos os 2 dias de dados em cada nova ligação
- usar websockets é obrigatório = ligação permanente, maior consumo de bateria
- quando há desligamentos frequentes do NS, a ligação é pausada durante 15 minutos para evitar um grande uso de dados

A v3 é o novo protocolo. Mais seguro e eficiente
- ao usar tokens, pode definir melhor os direitos de acesso
- o protocolo é mais eficiente nos dois lados (AAPS e NS)
- Pode ler até 3 meses de dados do NS
- pode escolher usar ou não usar websockets em cada dispositivo (usar significa atualizações mais rápidas, não usar significa menor consumo de energia, mas atualizações mais lentas, ou seja, minutos)
- O NSClient não é pausado quando a ligação cai

LIMITAÇÕES
- O NS 15 tem de ser usado com o AAPS 3.2
- A v3 não vê as alterações feitas pelo protocolo v1 (provavelmente será resolvido numa versão futura do NS)
- no sentido oposto, por causa do antigo método ineficaz de seguir as alterações, a v1 vê as alterações feitas pela v3
- lembre-se de que, por enquanto, o NS ainda usa a v1 internamente, por isso não é possível introduzir dados pela interface web do NS se usar a v3. Tem de usar o AAPSClient ou SMS se quiser introduzir dados remotamente

DEFINIÇÃO RECOMENDADA
- por tudo isto, deve escolher só um método e usá-lo em todos os dispositivos (lembre-se de que, no momento em que isto foi escrito, todos os outros uploaders usam a v1). Se decidir passar para a v3, selecione v3 no AAPS e em todos os AAPSClients
- a v3 é preferida por ser mais eficiente
- usar ou não websockets com a v3 depende da sua preferência
- é ALTAMENTE recomendado deixar o AAPS reunir todos os dados e depois enviá-los para o NS como único uploader. Todos os outros dispositivos/aplicações só devem ler do NS. Assim evita conflitos e erros de sincronização. Isto também é válido para enviar dados de glicose para o NS com o conector Dexcom Share, etc.

---

(version3100)=

**Versão 3.1.0**

Data de lançamento: 19-07-2022

[Notas das Versões](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Versão 3.0.0**

Data de lançamento: 31-01-2022

[Notas das Versões](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Versão 2.8.2.1

Data de lançamento: 05-10-2021

Esta é a última versão que suporta o Android 8. [Notas da versão](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Versão 2.8.2**

Data de lançamento: 23-01-2021

[Notas das Versões](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Versão 2.8.1.1**

Data de lançamento: 12-01-2021

[Notas das Versões](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Versão 2.8.0**

Data de lançamento: 01-01-2021

[Notas das Versões](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Versão 2.7.0**

Data de lançamento: 24-09-2020

[Notas das Versões](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Versão 2.6.1.4**

Data de lançamento: 04-05-2020

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Versão 2.6.1.3**

Data de lançamento: 03-05-2020

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Versão 2.6.1.2**

Data de lançamento: 19-04-2020

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Versão 2.6.1.1**

Data de lançamento: 06-04-2020

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Versão 2.6.1**

Data de lançamento: 21-03-2020

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Versão 2.6.0**

Data de lançamento: 29-02-2020

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Versão 2.5.1**

Data de lançamento: 31-10-2019

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Versão 2.5.0**

Data de lançamento: 26-10-2019

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Versão 2.3**

Data de lançamento: 25-04-2019

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Versão 2.2.2**

Data de lançamento: 07-04-2019

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Versão 2.2**

Data de lançamento: 29-03-2019

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Versão 2.1**

Data de lançamento: 03-03-2019

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Versão 2.0**

Data de lançamento: 03-11-2018

[Notas das Versões](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Versão 1.0**

```{admonition} First version of **AAPS**
:class: note

A primeira versão de teste começou em 2015 e a primeira versão foi lançada em 2016.

A cronologia exata destas versões não está disponível neste momento, mas, como esta pergunta foi feita várias vezes, documentamo-la aqui.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
