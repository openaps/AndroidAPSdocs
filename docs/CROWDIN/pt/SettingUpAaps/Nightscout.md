# Nightscout

(Nightscout-security-considerations)=

## Questões de segurança

O Nightscout é o servidor de relatórios e de monitorização do **AAPS**: o **AAPS** envia os seus dados para ele, e o utilizador ou os seus cuidadores consultam-nos no site do Nightscout ou em apps de seguidor. O Nightscout guarda os seus dados médicos, perfis e tratamentos, por isso vale a pena pensar em proteger o seu site Nightscout.

No **AAPS** 4, o controlo remoto não passa pelo site do Nightscout. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Em vez disso, os comandos remotos vêm de um **AAPSClient** emparelhado — veja [Controlo principal ↔ cliente](#client-master-control).

Tenha o máximo cuidado se usar o Nightscout como fonte de dados de glicose do AAPS.

### Definições do Nightscout

Pode impedir o acesso público ao seu site Nightscout com [funções de autenticação](https://nightscout.github.io/nightscout/security): partilhe o seu URL apenas com um token `readable`, nunca com um token `admin`.

O `API_SECRET` do Nightscout é a senha principal do seu site: não a partilhe publicamente.

(Nightscout-aaps-settings)=

### Definições do AAPS

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Outras definições de segurança

Mantenha o seu telefone atualizado, como descrito em [segurança em primeiro lugar](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configuração manual do Nightscout

Parte-se do princípio de que já tem um site Nightscout; se não tiver, visite a página do [Nightscout](http://nightscout.github.io/nightscout/new_user/) para ver as instruções completas de configuração. As instruções abaixo são definições que também terá de adicionar ao seu site Nightscout. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Edite as suas variáveis](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Adicione ou edite as variáveis da seguinte forma:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Pode definir vários alarmes para [monitorizar a bomba](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring); recomenda-se em especial o alarme da % da bateria: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Guarde as alterações. O seu site Nightscout deve agora mostrar as «pills» (etiquetas de informação). Pode forçar a apresentação por defeito, adicionando-as em `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![«Pills» do Nightscout](../images/nightscout1.png)

## Nightscout como SaaS pago (Software as a Service)

Use a interface web do fornecedor para definir as variáveis. Se necessário, contacte o serviço de apoio do fornecedor.