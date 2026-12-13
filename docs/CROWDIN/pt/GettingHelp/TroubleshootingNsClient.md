(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Resolução de problemas do NSClient

O NSClient precisa de uma comunicação estável com o Nightscout. Uma ligação instável causa erros de sincronização e um elevado consumo de dados.

Se ninguém o segue no Nightscout, pode pausar o NSClient para poupar bateria, ou configurar o NSClient para ligar apenas quando estiver em Wi-Fi e/ou a carregar.

* Como detetar uma ligação instável?

Abra o ecrã do NSClient (**Configuração** > **Comunicação** > **NSClientV3** > **Abrir plugin**) e observe o **Estado** e o registo. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Se vir muitas religações, há um problema.

* Reiniciar

Como primeiro passo, reinicie o Nightscout e depois o seu telefone, para ver se o problema é permanente.

Se o seu Nightscout estiver alojado no Heroku, pode reiniciar o Nightscout assim: inicie sessão no Heroku, clique no nome da sua app Nightscout, clique no menu 'More' e depois em 'Restart all dynos'.

Para outros serviços de alojamento, siga a documentação de ajuda desse serviço.

* Problemas do telefone

O Android pode colocar o seu telefone em modo de suspensão. Verifique se o AAPS tem uma exceção nas opções de energia do seu telefone, para poder funcionar sempre em segundo plano.

Verifique novamente o NSClient num local com um sinal de rede forte.

Experimente outro telefone.

* Nightscout

Se o seu site estiver alojado no Azure, muitas pessoas notaram que os problemas de ligação melhoraram depois de mudarem para o Heroku.

Uma solução alternativa para problemas de ligação no Azure é definir, em Application settings, HTTP protocol para 2.0 e Websockets para ON

    {admonition} O controlo remoto precisa de websockets
    :class: important
    Os websockets são **obrigatórios** para o controlo remoto a partir do **AAPSClient**, nos dois telefones. The main phone uses one only while **Allow client control** is on. Se a ligação websocket cair repetidamente, o controlo remoto não funciona. A sincronização dos dados continua a funcionar, mas mais devagar. O seu servidor (host) do Nightscout tem de suportar websockets.

* Sem valores de glicose do Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Se continuar a ter um erro...

Verifique o tamanho da sua base de dados no MongoDB (ou através do plugin de tamanho da base de dados no Nightscout). Se usa o plano gratuito do MongoDB, 496MB significa que está cheia e tem de ser limpa. [Siga estas instruções do Nightscout para verificar o tamanho da sua base de dados e apagar dados](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Antes de apagar dados da sua base de dados, e se ainda não o fez, considere doar os seus dados do AAPS ao projeto Open Humans (para investigação). As instruções estão na [página de configuração do Open Humans](../SupportingAaps/OpenHumans.md).