(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Resolução de problemas do NSClient

O NSClient depende de uma comunicação estável com o Nightscout. Uma conexão instável causa erros de sincronização e alto uso de dados.

Se ninguém acompanha você no Nightscout, você pode pausar o NSClient para economizar bateria. Ou você pode configurar o NSClient para conectar somente no Wi-Fi e/ou durante o carregamento.

* Como detectar uma conexão instável?

Abra a tela do NSClient (**Configuração** > **Comunicação** > **NSClientV3** > **Abrir plugin**) e observe o **Status** e o log. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Se você vê muitas reconexões, então há um problema.

* Reiniciar

Como primeiro passo, reinicie o Nightscout e depois o seu telefone para ver se o problema é permanente.

Se o seu Nightscout está hospedado no Heroku, você pode reiniciar o Nightscout assim: entre no Heroku, clique no nome do seu app do Nightscout, clique no menu 'More' e depois em 'Restart all dynos'.

Para outros provedores, siga a documentação do seu provedor.

* Problemas no telefone

O Android pode colocar o seu telefone em modo de suspensão. Verifique se você tem uma exceção para o AAPS nas opções de energia do seu telefone, para permitir que ele rode em segundo plano o tempo todo.

Verifique o NSClient de novo em um local com sinal de rede forte.

Tente outro telefone.

* Nightscout

Se o seu site está hospedado no Azure, muitas pessoas notaram que os problemas de conexão melhoraram depois de mudar para o Heroku.

Uma solução alternativa para problemas de conexão no Azure é definir em Application settings o HTTP protocol para 2.0 e Websockets para ON

    {admonition} O controle remoto precisa de websockets
    :class: important
    Os websockets são **obrigatórios** para o controle remoto pelo **AAPSClient**, nos dois telefones. The main phone uses one only while **Allow client control** is on. Se a conexão websocket cair com frequência, o controle remoto não funciona. A sincronização de dados continua funcionando, mas mais devagar. O seu servidor (host) do Nightscout precisa suportar websockets.

* Nenhuma leitura de glicose do Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Se você ainda recebe um erro...

Verifique o tamanho do seu banco de dados no MongoDB (ou pelo plugin de tamanho do banco de dados no Nightscout). Se você usa o plano gratuito do MongoDB, 496MB significa que ele está cheio e precisa ser limpo. [Siga estas instruções do Nightscout para verificar o tamanho do seu banco de dados e apagar dados](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Antes de apagar dados do seu banco de dados, e se você ainda não fez isso, considere doar os seus dados do AAPS para o projeto Open Humans (para pesquisa). As instruções estão na [página de configuração do Open Humans](../SupportingAaps/OpenHumans.md).