## Documentação do Zab-Geo

**Como criar seu token para API do mapbox**

 Acesse a URL http://www.mapbox.com;

 Crie sua conta clicando em "Sign Up" e informe seus dados de usuário, conforme solicitado;

 Após a criação da sua conta, na página principal do MapBox, clique em "Account";

 Em configurações de sua conta, clique em "API access tokens" e depois em "Create a new token";

 Forneça um nome de identificação para seu token, por exemplo: mytokenzabgeo e depois clique em "Generate".

 Pronto, sua chave foi criada. Copie o token e configure o EveryZ.

**Configurando o Token no EveryZ**

Agora acesse o EveryZ, no menu Extras do Zabbix. Clique no widget Configuration, depois na opção Costumization cadastre o Token gerado no campo ZabGeo Token. 

Observação: 
Plan Start permite 50.000 views/mês sem custos (50,000 map views/mo, for Public & free websites, mobile apps);

MapBox tem estatísticas para você visualizar os views do token.


**Ícones do ZagGeo**

O ZagGeo permite que sejam utilizados ícone padronizados, através da configuração do campo de inventário "Type", associado ao mapeamento de ícones. 

Por exemplo, para configurar ícones onde os hosts são associados ao Sistema Operacional, em "Type" informe o sistema operacional (Linux, Windows, etc), a seguir crie um mapeamento de imagens, onde o campo de inventário deverá ser "Type" e a expressão deve ser igual ao que foi preenchido no inventário do Host, depois selecione a imagem para o ícone correspondente.

O ícone deve ser uma imagem no formato .png e ter tamanho padrão de 32x32 pixels.

**Ícone padrão do ZabGeo**

O ícone padrão do ZabGeo é o ZÉ (mascote do Zabbix-Extras), este será exibido quando a opção <manual> estiver selecionada. 

Esta imagem será incluída nas imagens do Zabbix, durante a instalação do EveryZ, e será identificada como: zbxe_default_icon.








