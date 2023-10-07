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



