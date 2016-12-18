
***
> > Tanto o ``EveryZ 1.0`` quanto o ``Zabbix Extras 3.0`` não foram lançados ainda!

***

# 1. Modificações
## 1.1. Interface totalmente redesenhada
Todos os módulos do ZE (Zabbix Extras) e o módulo Zab-Geo (Plugin de geolocalização) passaram por um processo de _refactory_.

Eles começaram o seu desenvolvimento em versões bastante antigas do Zabbix e, aproveitando a reescrita quase total do frontend do Zabbix (principalmente das funções internas), já era a hora disso acontecer (e já tinhamos que passar em todos os códigos mesmo para poder fazer eles funcionarem novamente no Zabbix 3.x.

## 1.1 Zab-Geo

O módulo de geolocalização vem agora a resolver um problema antigo: a dependência exclusiva do google maps. É fato que precisamos de uma ferramenta de apresentação de mapas para compor a nossa solução, entretanto, não é mais verdade que precisa ser exclusivamente a solução do google (por melhor que esta seja).

Agora é possível selecionar qual tipo de mapa de fundo se adequa melhor aos requisitos do seu negócio.

# 2. Adições
## 2.1 Zab-Geo 

Durante os anos de utilização deste plugin, como o esperado, a comunidade contribuiu com muidas dicas e pedidos de _new features_. Alguns deles puderam ser desenvolvidos, dentre eles:
- Suporte a links
- Suporte a apresentação de área de cobertura de antenas
- Suporte a representação dos eventos ativos nos hosts

### 2.1.1 Links

### 2.1.2 Área de cobertura

## 2.2 Importação de Hosts

Plugin muito útil para novas instalações de Zabbix em ambientes com muitos legados (coisa rara de se ver... kkkk).
A idéia é simples e funcional: você define um arquivo CSV com os dados dos hosts (nome, ip, tipo de interface, template a utilizar, etc) e este módulo cria automaticamente os hosts para você.

É possível a evolução deste módulo para importar a partir de novas origens de dados (tal qual arquivos de configuração do nagios). Se esta pode ser uma feature interessante de se ter ao seu ver, colabore com o desenvolvimento.

## 2.3 Gerenciamento de grupos

Com o Zabbix 3.2 veio a inovação dos permissionamentos por subgrupos, bastando para isso que os grupos de hosts sejam cadastrados com determinado padrão de nome.

Esta nova funcionalidade, somada à característica comum, em ambientes que monitoram vários clientes / setores,  de repetição de nomes dos grupos de hosts (Muitas empresas tem: Switch, Servidores, Roteadores, Impressoras, etc) veio a necessidade de se criar este módulo. 

Agora é possível visualizar de forma hierárquica os grupos de hosts e demandar a criação de determinado "kit" de grupos a partir de um ponto na árvore.

## 2.4 Tradução

Agora é possível traduzir em tempo real o EveryZ, seus módulos e módulos de comunidade. A partir deste módulo você pode editar a tradução do idioma atual que você está utilizando com o EveryZ.

## 2.5 Gerenciamento de dados

Até então, ao atualizar o Zabbix-Extras / EveryZ, as configurações de ambiente que você havia feito eram perdidas pois a nova instalação sobrepunha as configurações para as configurações padrão do Zabbix Extras. Com este módulo você pode efetuar backup e restauração das suas configurações.

## 2.6 Parametrizações do EveryZ 

Agora as configurações globais do EveryZ (logotipos, hacks de mapas, configurações do ZabGeo, etc) são configuradas a partir deste módulo.

## 2.7 Widgets e módulos

Você teve uma idéia de algo que é interessante ter no seu ambiente, um relatório, uma nova funcionalidade e queria que isso estivesse dentro do Zabbix e não em mais um sistema associado ? 

Com o uso deste módulo é possível:
- manter os Widgets e atalhos para os módulos que você quiser criar;
- esconder módulos que você não deseja usar;

# 3. Modulos descontinuados / em hold
O desenvolvimento de software livre tem esta característica: surgem ideias maravilhosas, entretanto, muitas vezes fatores externos impedem que seus idealizadores continuem o desenvolvimento do software. 
É chato, mas temos que lembrar sempre: o software é livre (qualquer um pode assumir e continuar) mas o almoço não (o autor tem contas a pagar e muitas vezes o desenvolvimento é feito nas horas vagas).

## 2.1 Árvore de serviços
O autor original deste plugin infelizmente não está tendo tempo atualmente para atualizá-lo, por isso não estamos adicionando ele neste momento. 

*Caso surja apoio (mão de obra ou financeiro) o desenvolvimento do mesmo poderá ser retomado no futuro.*

## 2.2 SNMP Builder
O autor original deste plugin a muito tempo abandonou o projeto e, nos últimos 3... 4 anos, o Adail Horst estava mantendo o mesmo. Mas o código é complexo, extenso (algumas milhares de linhas) e não documentado.
Quem é autor de códigos sabe que uma das situações mais chatas de se fazer é: manter códigos de terceiros, especialmente quando não tem documentação no código.

* A priorização de desenvolvimento acabou tirando ele deste build do Zabbix-Extras (e do EveryZ). Caso surja apoio (mão de obra ou financeiro) o desenvolvimento do mesmo poderá ser retomado no futuro.*