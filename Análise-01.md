# Introdução
A análise desse capítulo será sobre todo tráfego de dados em uma instalação do Windows 11 com todas as permissiões possíveis pedidas no ínicio. A instalação foi feita em uma máquina virtual e a captura dos pacotes foram realizados pelo wireshark.

A captura de pacotes foi iniciada a partir do primeiro momento em que a ISO é instalada na máquina virtual e durou até cerca de 1h depois da instalação ser concluída. 

Nesse tempo de 1h hora nada foi feito por parte do usuário a não ser no máximo mover o mouse na tela inicial por alguns instantes.

# Análise

Abaixo faremos uma análise sucinta do arquivo de captura atráves das estatísticas disponibilizadas pelo Wireshark.


### Tempo total de captura

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/cebfc551-0dba-4353-a1e7-761ed5332ef5)

### O tamanho do arquivo de captura em MB

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/b8d47b06-9e11-4401-95a0-ad00a2d0eaf7)

### Resumo do tráfego

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/dcb61c3a-c9b8-47dc-9cf5-ab34e1dec4ca)

### O total de pacotes capturados

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/92134ffd-eaef-472b-9d2d-3d6912e6f567)

### Quantidade de tráfego gerado

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/e4f02d92-79cd-45bb-b9a8-f8dc273337c3)

Na imagem acima tem-se o total 574.776.794 bytes que em conversão direta para MB têm-se **574.77 MB** durante o período de análise e nas condições ditas acima.

### Quantidade de hosts e/ou IP de destino

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/c46a6a50-171b-4196-a6e8-5571bc7d65a0)

**Pode-se perceber pelo print acima que houve 147 comunicações com endereços únicos atráves do IPv4.**

### Hosts e/ou IPs mais usados como destino

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/8bd4d14d-d56f-4605-ae6a-f538b952b524)

Acima tem-se os 10 destinos em que houve maior tráfego durante a análise. 

Detendo-se no IP que houve mais tráfego (**152.199.55.200**), tem-se os seguintes resultados após uma busca atráves da internet:

* Usando o site [What is my ip](https://whatismyip.live/) obtem-se a localização (*obs: foram usadas outras ferramentas e todas elas indicam essa localização*):

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/ad132a9a-c2de-424c-aab2-83b232ea0e1b)

* Fazendo uma busca rápida no google, tem-se as seguintes informações:

![image](https://github.com/Elvis-Almeida/privacidade-no-windows-11/assets/104470835/27207bdc-0840-45c0-babe-785d9708b13b)

A principal informação que tem-se é que se trata de um **CDN** que é subsidiária do Yahoo, pode-se deduzir que ele esteja entregando conteúdo para o menu de notícias e interesses do windows, mas cabe uma análise mais profunda do que está sendo realmente entregue.

### Quais serviços de destino Host e/ou IP

Depois de uma procura minuciosa para saber a origem desses IP's segue a lista:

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

