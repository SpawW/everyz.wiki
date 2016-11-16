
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

### 2.1.1 Links

### 2.1.2 Área de cobertura



# 3. Modulos descontinuados
O desenvolvimento de software livre tem esta característica: surgem ideias maravilhosas, entretanto, muitas vezes fatores externos impedem que seus idealizadores continuem o desenvolvimento do software. 
É chato, mas temos que lembrar sempre: o software é livre (qualquer um pode assumir e continuar) mas o almoço não (o autor tem contas a pagar e muitas vezes o desenvolvimento é feito nas horas vagas).

## 2.1 Árvore de serviços
O autor original deste plugin infelizmente não está tendo tempo atualmente para atualiza-lo, por isso não estamos adicionando ele neste momento. Caso surja apoio (mão de obra ou financeiro) o desenvolvimento do mesmo poderá ser retomado no futuro.

## 2.2 SNMP Builder
O autor original deste plugin a muito tempo abandonou o projeto e, nos últimos 3... 4 anos, o Adail Horst estava mantendo o mesmo. Mas o código é complexo, extenso (algumas milhares de linhas) e não documentado.
Quem é autor de códigos sabe que uma das situações mais chatas de se fazer é: manter códigos de terceiros, especialmente quando não tem documentação no código.
A priorização de desenvolvimento acabou tirando ele deste build do Zabbix-Extras (e do EveryZ). Caso surja apoio (mão de obra ou financeiro) o desenvolvimento do mesmo poderá ser retomado no futuro.