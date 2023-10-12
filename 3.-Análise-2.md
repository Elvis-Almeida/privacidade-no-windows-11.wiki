# Introdução

* 2.22.124.84 -> Akamai Technologies
* 52.123.128.14 -> Microsoft
* 52.123.129.14 -> Microsoft
* 192.16.48.200 -> Edge Cast
* 45.227.90.0 -> LLNW-LATAM
* 8.241.206.254 -> LEVEL3
* 8.241.204.126 -> LEVEL3
* 2.20.196.11 -> Akamai International B.V.
* 209.197.3.8 -> STACKPATH-CDN

A pergunta seria qual análise é possível fazer a partir disso?

Por quê temos temos envios de pacote para essas entidades?

É interessante analisar que a maioria deles possuem serviço de **CDN**, afinal o que seria **CDN**?

> No site da [AWS](https://aws.amazon.com/pt/what-is/cdn/) ele explica sobre: Uma rede de entrega de conteúdo (CDN) é uma rede de servidores interconectados que aceleram o carregamento de uma página da Web para aplicações com dados pesados. A CDN pode significar rede de entrega de conteúdo ou rede de distribuição de conteúdo. Quando um usuário vista um site, os dados armazenados no servidor do site precisam viajar pela Internet até chegar no computador do usuário...

Então quer dizer que estamos enviando nossos dados como localização, fuso horário, informações do nosso computador para ajudá-los a se conectarem mais rápido?! É possível deduzir mas não afirmar, pois uma empresa como a Akami lida com segurança por exemplo, parece que há venda de informações ou uma troca, pois se todos estivessem indo para os servidores da empresa que fez o sistema primeiramente e só depois fossem "vendidos" então a conversa seria outra, mas o envio acontece diretamente, alguns vão pra Microsoft mas outros vão para outras entidades.

O que mais pode ser enviado depois da captura? Por padrão ele envia dados para terceiros, o que mais pode ser feito? São questionamentos feitos a partir da análise de que nossos dados estão vagando por aí.

Temos outras notícias também:

<div style="display: flex;">
  <img src="https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/28130158/941a14ef-e906-4826-8ca2-4df71c32e3ca" style="width: 50%;" alt="Imagem 1">
  <img src="https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/28130158/57cfbe33-16cc-4da3-b817-99444e71c53a" style="width: 50%;" alt="Imagem 2">
</div>

Alguns apelidam o Windows 11 de _Spyware_, curioso não é?!

> De acordo com o AVG o spyware é definido como um tipo de malware projetado para monitorar secretamente as atividades de seu computador e roubar informações pessoais sem o seu conhecimento.

A **PC Security** fez uma análise a respeito da coleta de dados no Windows 11 e alertou sobre o que ocorria na instalação do sistema. [Em declaração enviada ao Tom’s Hardware](https://www.tomshardware.com/news/windows-11-sends-user-data-to-third-party-services), o porta-voz da Microsoft disse o seguinte sobre a análise do **PC Security**:

> “Como acontece com qualquer sistema operacional moderno, os usuários podem esperar ver os dados fluindo para ajudá-los a permanecer seguros, atualizados e manter o sistema funcionando conforme o previsto. Estamos comprometidos com a transparência e publicamos informações regularmente sobre os dados que coletamos para capacitar os clientes a serem mais informados sobre sua privacidade”

Nesse vídeo [Análise entre Windows XP e Windows 11](https://www.youtube.com/watch?v=IT4vDfA_4NI&t=85s) ele mostra a diferença entre as versões:

<img src="https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/28130158/02b7a50b-4d5d-48cf-87b8-dd3c7035577a" style="width: 50%;" alt="Imagem 3">

No vídeo é possível notar que no Windows XP lançado em 2001 a coleta é baixa visto que era para o Windows Update, até aqui tudo bem, afinal naquela época os dados não era valiosos como eram hoje, então com a valorização dos dados, há uma procura maior pela coleta de dados. Além da valorização a riqueza que os dados trazem principalmente pelo volume absurdo deles como no gráfico abaixo:

![Figura01-Post01](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/28130158/408ef752-24a5-44f6-a3c9-37b7055ec2a9)

Então o que se pode concluir é que a coleta não vai parar tão cedo visto que a grande maioria dos computadores possuem Windows em suas máquinas e pelo visto essa tendência não vai diminuir por enquanto, o conselho que se dá são boas práticas de segurança, uso do **VPN** por exemplo e dentre outras medidas.

