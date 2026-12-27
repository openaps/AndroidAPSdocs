(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Resolução de problemas do NSClient

O NSClient precisa de uma comunicação estável com o Nightscout. Uma ligação instável causa erros de sincronização e um elevado consumo de dados.

Se ninguém o segue no Nightscout, pode pausar o NSClient para poupar bateria, ou configurar o NSClient para ligar apenas quando estiver em Wi-Fi e/ou a carregar.

* Como detetar uma ligação instável?

Abra o ecrã do NSClient (**Configuração** > **Comunicação** > **NSClientV3** > **Abrir plugin**) e observe o **Estado** e o registo. Enquanto é usado um websocket (sempre no **AAPSClient**; no telefone principal, enquanto **Permitir controlo pelos clientes** está ligado ou o Nightscout é a fonte da glicose), o estado deve ficar "connected" (ligado), quase sem mensagens de religação no registo. Sem websocket, o telefone principal consulta o Nightscout a cada 5 minutos. Se vir muitas religações, há um problema.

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
    Os websockets são **obrigatórios** para o controlo remoto a partir do **AAPSClient**, nos dois telefones. O telefone principal só usa um enquanto **Permitir controlo pelos clientes** está ligado. Se a ligação websocket cair repetidamente, o controlo remoto não funciona. A sincronização dos dados continua a funcionar, mas mais devagar. O seu servidor (host) do Nightscout tem de suportar websockets.

* Sem valores de glicose do Nightscout

Se o **AAPS** se liga corretamente ao Nightscout mas a glicose aparece como N/D: verifique se **Glicose NSClient** está selecionada em **Configuração** → **Fonte da Glicose**. Só nesse caso o **AAPS** recebe a glicose do Nightscout.

(troubleshooting-nsclient-full-sync-nothing)=

* A sincronização completa não carrega nada, ou só carrega os alimentos

A **Sincronização completa** só recebe os dados que um telefone principal com o **AAPS** escreveu no Nightscout (veja [O que o telefone principal aceita do Nightscout](#client-master-control-hardened-mode)). Se não encontrar esses dados, o registo do NSClient mostra «*No records of an AAPS master found, only food is taken*» (não foram encontrados registos de um telefone principal, só são recebidos os alimentos). Isto acontece quando os seus dados foram escritos por outras apps ou através da antiga API v1 do Nightscout. Para receber tudo o que está no Nightscout, coloque um ficheiro vazio chamado `full_sync_all` (sem extensão) na subpasta `extra` da pasta do AAPS (normalmente `AAPS/extra`) e inicie de novo a **Sincronização completa**. O **AAPS** usa o ficheiro só para esta sincronização completa e depois elimina-o.

* Se continuar a ter um erro...

Verifique o tamanho da sua base de dados no MongoDB (ou através do plugin de tamanho da base de dados no Nightscout). Se usa o plano gratuito do MongoDB, 496MB significa que está cheia e tem de ser limpa. [Siga estas instruções do Nightscout para verificar o tamanho da sua base de dados e apagar dados](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Antes de apagar dados da sua base de dados, e se ainda não o fez, considere doar os seus dados do AAPS ao projeto Open Humans (para investigação). As instruções estão na [página de configuração do Open Humans](../SupportingAaps/OpenHumans.md).