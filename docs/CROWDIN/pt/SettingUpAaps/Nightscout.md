# Nightscout

(Nightscout-security-considerations)=

## Questões de segurança

O Nightscout é o servidor de relatórios e de monitorização do **AAPS**: o **AAPS** envia os seus dados para ele, e o utilizador ou os seus cuidadores consultam-nos no site do Nightscout ou em apps de seguidor. O Nightscout guarda os seus dados médicos, perfis e tratamentos, por isso vale a pena pensar em proteger o seu site Nightscout.

No **AAPS** 4, o controlo remoto não passa pelo site do Nightscout. Os tratamentos ou alvos introduzidos diretamente no Nightscout **não são aplicados** pelo **AAPS** (veja [O que o telefone principal aceita do Nightscout](#client-master-control-hardened-mode)). Em vez disso, os comandos remotos vêm de um **AAPSClient** emparelhado — veja [Controlo principal ↔ cliente](#client-master-control).

Tenha o máximo cuidado se usar o Nightscout como fonte de dados de glicose do AAPS.

### Definições do Nightscout

Pode impedir o acesso público ao seu site Nightscout com [funções de autenticação](https://nightscout.github.io/nightscout/security): partilhe o seu URL apenas com um token `readable`, nunca com um token `admin`.

O `API_SECRET` do Nightscout é a senha principal do seu site: não a partilhe publicamente.

(Nightscout-aaps-settings)=

### Definições do AAPS

A partir do **AAPS** 4.0.2, não há definições para o que o **AAPS** envia para o Nightscout ou recebe de lá:

* O **AAPS** envia todos os seus dados para o Nightscout, incluindo a glicose. Se o Nightscout é a sua fonte da glicose, a glicose não é enviada de novo.
* O **AAPS** só recebe do Nightscout a glicose (quando o Nightscout é a sua fonte da glicose), a lista de alimentos e os dados de uma **Sincronização completa** (só o que um telefone principal com o **AAPS** escreveu). As alterações de perfil, os tratamentos e os alvos temporários introduzidos no Nightscout não são usados.

Veja os detalhes em [O que o telefone principal aceita do Nightscout](#client-master-control-hardened-mode).

### Outras definições de segurança

Mantenha o seu telefone atualizado, como descrito em [segurança em primeiro lugar](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configuração manual do Nightscout

Parte-se do princípio de que já tem um site Nightscout; se não tiver, visite a página do [Nightscout](http://nightscout.github.io/nightscout/new_user/) para ver as instruções completas de configuração. As instruções abaixo são definições que também terá de adicionar ao seu site Nightscout. O seu site Nightscout tem de ter pelo menos a versão 15.0.9 (para o **AAPS** 4.0.2 e mais recentes); verifique se está a usar a [versão mais recente](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), caso contrário receberá uma mensagem de erro na app AAPS.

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