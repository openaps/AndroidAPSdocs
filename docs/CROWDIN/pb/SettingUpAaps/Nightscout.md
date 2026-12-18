# Nightscout

(Nightscout-security-considerations)=

## Questões de segurança

O Nightscout é o servidor de relatórios e de monitoramento do **AAPS**: o **AAPS** envia os seus dados para ele, e você ou os seus cuidadores os veem no site do Nightscout ou em apps de seguidor. Ele guarda os seus dados médicos, perfis e tratamentos, por isso vale a pena pensar em proteger o seu site do Nightscout.

No **AAPS** 4, o controle remoto não passa pelo site do Nightscout. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Em vez disso, os comandos remotos vêm de um **AAPSClient** pareado — veja [Controle dispositivo principal ↔ cliente](#client-master-control).

Tenha o máximo de cuidado se usar o Nightscout como fonte de dados de BG do AAPS.

### Configurações do Nightscout

Você pode negar o acesso público ao seu site do Nightscout usando [funções de autenticação](https://nightscout.github.io/nightscout/security): compartilhe a sua URL somente com um token `readable`, nunca com um token `admin`.

O `API_SECRET` do Nightscout é a senha principal do seu site: não o compartilhe publicamente.

(Nightscout-aaps-settings)=

### Configurações do AAPS

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Outras configurações de segurança

Mantenha o seu telefone atualizado, como descrito em [Segurança em primeiro lugar](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configuração manual do Nightscout

Presume-se que você já tem um site do Nightscout. Se não tiver, visite a página do [Nightscout](http://nightscout.github.io/nightscout/new_user/) para ver as instruções completas de configuração. As instruções abaixo são configurações que você também precisa adicionar ao seu site do Nightscout. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Edite as suas variáveis](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Adicione ou edite as variáveis assim:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Vários alarmes podem ser definidos para [monitorar a bomba](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). O alarme da % da bateria, em especial, é recomendado: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Salve as alterações. O seu site do Nightscout agora deve permitir que você mostre as pílulas (pills). Você pode forçar a exibição padrão adicionando-as em `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Pílulas (pills) do Nightscout](../images/nightscout1.png)

## Nightscout como SaaS pago (Software as a Service)

Use a interface web do fornecedor para definir as variáveis. Se necessário, entre em contato com o suporte do fornecedor.