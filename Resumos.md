# Resumo Geral:
### Categorias de serviços na nuvem:
> **IaaS: Infraestrutura como Serviço –** A provedora de nuvem fornece  rede, VMs e armazenamento, sem a necessidade de o contratante manter hardware físico  
  
> **PaaS: Plataforma como Serviço –** A provedora fornece uma plataforma onde desenvolvedores podem criar, testar e implantar seus aplicativos, sem a necessidade de manter servidores, sistemas operacionais, armazenamento e rede. Exemplo: instância de banco de dados; azure app servisse / AWS Lambda.  
  >> PaaS não fornece somente sistema operacional, mas também middlewares para o desenvolvimento e operação de sofware, tal como banco de dados, serviço de mensageria (pe. RabbitMQ), autenticação (pe. OAuth), monitoramento (pe. Prometheus), etc

> **SaaS: Software como Serviço –** A provedora entrega um software via internet, sem a necessidade de instalar na máquina física do usuário. Exemplo: Office 365; vscode.dev  

### Glossário:
**Nuvem Híbrida:** Quando a empresa mantém sua própria nuvem privada e a integra a uma nuvem pública  
  
**Confiabilidade:** a capacidade de um sistema de se recuperar de falhas e continuar funcionando  
  
**Lift-and-shift:** estratégia de configurar na nuvem, usando IaaS, máquinas semelhantes às usadas on premise a fim de migrar para a nuvem as aplicações que já estão em execução, garantindo ambientes identicos  

**AKS:** Azure Kubernetes Service. Orquestração de contêineres dentro da Nuvem.

**RPO:** Recovery Point Objective – é o intervalo entre o último backup e a falha, por exemplo. Se a Azure replica seu storage a cada 15 minutos, então um RPO na zona principal pode ter até 15 minutos de perdas de dados

**Azure ExpressRoute:** Ligar o datacenter ou escritório de uma empresa diretamente ao datacenter da Microsoft, usando uma conexão privada - sem acesso à internet pública - fornecida por um provedor de internet, como Claro, Equinix, Lumen.
  

### Dicas rápidas:
* Um recurso precisa estar em um grupo de recursos
* Um recurso pode estar somente em um grupo de recursos por vez
* Um recurso pode ser movido de um grupo para outro
* Não se pode aninhar grupos de recursos (um grupo dentro de outro)
* Ao aplicar uma ação sobre o grupo de recursos (P.E: fornecer acesso a alguma coisa), todos os recursos dentro do grupo são afetadas
* Ao excluir um grupo de recursos, todos os recursos dentro dele são excluídos junto
* Uma conta Azure pode ter várias assinaturas, mas precisa de apenas uma para funcionar
* Cada assinatura pode ter limites de orçamento, acesso a recursos e etc configurados de forma diferente
* Cada assinatura pode ter fatura e cobrança própria
* Recursos ficam dentro de grupos de recursos, que ficam dentro de assinaturas, que ficam dentro de grupos de gerenciamento
* Grupos de gerenciamento podem ser aninhados


  
# Criação de VMs:
### Passo-a-passo para criar uma máquina virtual no Azure:
1. Acessar o portal da Azure
2. Clicar no menu sanduíche (ícone de 3 barras horizontais) no canto superior esquerdo
3. Selecionar “+ Criar um recurso”
4. Máquina Virtual > Criar
### Pontos de atenção dentro da página de criação de VM:
* Precisa criar um grupo de recursos ou usar um já existente. Todos os recursos precisam estar dentro de um grupo de recursos.
* A região em que o recurso é criado impacta no preço.
* Alguns serviços ou recursos de VM só estão disponíveis em algumas regiões.
* Na aba “Discos” é bom deixar marcado o checkbox “Excluir com VM”.
* Na aba “Rede”, é possível adicionar a VM que está sendo criada a um pool de back-end em uma solução de load balancer.
* É importante adicionar marcas (aba “Marcas”) para um melhor gerenciamento financeiro dos recursos.
* É importante habilitar a porta 22 caso Linux, para acessar via SSH, ou a 3389 caso Windows, para acessar via RDP.
* A criação de VMs é um tipo de IaaS.
* Cada VM é associada a um grupo de regras de segurança. Ao criar uma VM, a Azure cria um grupo de regras e endereça ela automaticamente.
  * As regras de segurança são ordenadas por números, sendo as de número mais baixo processadas primeiro.



# Criação de instância de Banco de Dados:
* Bancos de dados podem ser criados em:
  * menu sanduíche >
  * Todos os serviços >
  * Banco de dados >
  * Criar
* A Azure permite criar instâncias de SQL Server, Oracle Database, PostgreSQL, MongoDB, MySQL, Redis, Azure SQL e outros
* O hardware dedicado ao banco de dados não pode ser selecionado no detalhe como durante a crianção de VMs, mas pode ser alterado significativamente mudando de instâncias de desenvolvimento e produção.
* Mudar de 99,9% para 99,99% de SLA dobra o preço mensal da instância
* Permitir o acesso público a recursos dentro da Azure libera o acesso pra qualquer serviço dentro da Azure, inclusive de assinatura de outros clientes
* Aparentemente sai bem mais barato criar uma VM e instalar e gerenciar o banco de dados manualmente

# Arquitetura da Azure: 
* Azure está em mais de 70 regiões, com mais de 400 datacenters
* Devido a impostos e custos locais, recursos idênticos em regiões diferentes têm preços distintos.
* A Microsoft opera uma das maiores redes privadas do mundo, com uma rede de backbone interconectando os datacenters em diversas regiões.
* Os datacenters têm controle de acesso, vigilância 24 horas por dia, redundância energética e failover automático.
* Algumas regiões são organizadas em pares, geralmente dentro da mesma área geográfica.
	* Nesses pares, costuma ter uma região primária e uma secundária
	* Esses pares oferecem redundância geográfica, replicação de dados e resiliência contra falhas catastróficas
	* As atualizações são feitas em uma região do par de cada vez, mantendo a alta disponibilidade
	* Nem todas as regiões têm pares definidos. Algumas usam zonas de disponibilidade como alternativa para resiliência
### Tipos de redundâncias na Azure:
> **LRS** (Redundância Local): Replicação dentro do mesmo datacenter
>   
> **ZRS** (Redundância de Zona): Replicação em zonas de disponibilidade da mesma região. Normalmente é replicado em um datacenter na mesma cidade ou região metropolitana, mas separados por alguns quilômetros. Dois datacenters no mesmo terreno/lote não configuram ZRS.
>   
> **GRS** (Redundância Geográfica): Replicação entre datacenters de uma região par, separados geograficamente (vários quilômetros de distância)
>   
> **RA-GRS** (Redundância geográfica com acesso de leitura): Igual ao GRS, mas permite acesso de leitura na região secundária
>   
> **GZRS** (Redundância de zona e geográfica): Combina ZRS e GRS. Alta disponibilidade local com proteção geográfica.
>   
> **RA-GZRS** (Redundância de zona e geográfica com acesso de leitura): Igual GZRS (ZRS + GRS), mas com acesso de leitura na região secundária.
>   

# Dimensionamentos, Autoscaling e custos relativos
* As VMs são categorizadas em famílias, cada família contendo máquinas com diferentes configurações de quantidade de CPU, RAM, velocidade de disco, slots para discos de dados
* É possível ativar o autoscaling em VMs para atuar:
  * De forma vertical (scale-up): aumentando os recursos de uma VM existente
  * De forma horizontal (scale-out): criando novas instâncias da VM em uso
* O autoscaling pode ser baseado em métricas, como uso de CPU, ou ser agendado para ativar em momentos específicos, como aos finais de semana.
* Tipos diferentes de VM têm preços diferentes.
* VMs criadas em regiões diferentes têm preços diferentes
* As VMs são cobradas por tempo de uso.
  * É preciso desalocar para garantir a pausa da cobrança.
  * Apenas desligar o sistema operacional não libera os recursos, consequentemente não parando a cobrança
  * O licenciamento de software usado nas VMs, como SQL Server, Windows e etc também tem um custo adicional


# Armazenamento na Azure

* O armazenamento na Azure pode ser avulso ou vinculado a uma VM
### Serviços de armazenamento:
  > **Blob storage (Binary Large Object):** Armazenamento para arquivos não estruturados, como imagens, vídeos e etc.
  
  > **File storage:** compartilha arquivos entre Windows, Linux, MacOS via protocolo SMB, como um servidor de arquivos tradicional
  
  > **Disk storage:** armazenamento para máquinas virtuais. Pode ser escolhido entre HDD standard (basicão), SSD standard ou premium e Ultra Disk
   
  > **Queue storage:** armazena mensagens assíncronas, para sistemas de fila de mensageria
  
  > **Table storage:** armazenamento chave/valor para NoSQL
  
   
### Camadas de acesso:
> Hot: para dados acessados com frequência. Tem o maior custo.
> Cool: para dados acessados esporadicamente. Tem custo médio.
> Archive: dados raramente acessados, como backup
 
*	É possível mover blobs entre camadas manualmente ou criando regras para mover automaticamente
*	É possível automatizar o backup de toda a estrutura da azure, de discos, de VMs e de outros recursos
  
### Grandes volumes de dados podem ser transferidos fisicamente, através de:
> Data Box Disk: Para migrações de até 40 TB (5 discos SSD de 8 GB)
>	Data Box: Para até 80 TB. Parecido com um desktop 
>	Data Box Heavy: Até 770 TB. Parece um carrinho de supermercado
> *	Todos os meios são protegidos por criptografia AES-256
>	* Data Box não tem cobrança adicional até 10 dias
>	* Data Box Heavy não tem cobrança adicional até 20 dias


# Identidade, acesso e segurança

*	O principal componente de identidade e acesso na Azure é o Entra ID
*	Entra ID é a evolução do Active Directory, mas cloud native
  *	Antigamente era chamado de Azure AD
  *	Entra ID permite usuários internos e externos
*	É possível criar grupos de segurança
*	A segurança da Azure permite MFA, SSO e acesso condicional
*	O controle de acesso de usuários é feito via RBAC (Role-based access control), e pode ser aplicado a vários escopos:
  *	Grupos de gerenciamento
  *	Assinaturas
  *	Grupos de recursos
  *	Recursos individuais
  	  
* Hierarquia: Grupos de gerenciamento > Assinaturas > Grupos de recursos > Recursos
*	As permissões podem ser atribuídas a qualquer grupo, e são herdadas pelos grupos de hierarquia inferior
*	O controle de acesso privilegiado é feito via PIM (Privileged Identity Management), que gerencia acesso com controle de tempo e aprovação, além de manter dados para auditoria e notificações e alertas
  *	O PIM é uma camada adicional que fornece acesso privilegiado temporário e somente sobre os recursos necessários

### Recursos de Segurança:
*	Firewalls e NSGs (Network Security Groups) para controlar tráfego de entrada e saída
*	MFA
*	Azure DDoS Protection
*	VPN e ExpressRoute (ExpressRoute é um link dedicado oferecido por algumas provedoras parceiras da MicroSoft, sem contato com a internet pública
*	Azure Bastion: Acesso seguro a VMs sem expor IPs públicos (SSH e RDP ativado no portal Azure e acessado pelo navegador
*	Microsoft Defender for Cloud: identifica vulnerabilidades e recomenda ações
*	SIEM - Microsoft Sentinel: Detecção e resposta a ameaças com IA

# Gerenciamento de custos

•	O gerenciamento de custos é feito na central: Azure Cost Management + Billing
•	Os custos podem ser filtrados por grupos de recursos, assinaturas, tags ou recursos 
•	É possível gerar relatórios personalizados e exportar para excel ou power BI
•	Azure Budgets: usado para definir limites de gastos por período (mensal, trimestral, etc)
o	Pode ser aplicado a assinaturas, grupos de recursos ou serviços específicos
•	Cost Alerts: usado para gerar notificações quando os gastos atingem percentuais definitos no orçamento.
o	Pode ser integrado ao Azure Monitor para automações
•	Recomendações de otimização: O Azure analisa o uso e sugere redução de instâncias subutilizadas, troca de tamanhos de VM, uso de reservas ou instâncias spot
•	O gerenciamento de custos pode ser integrado ao Power BI, gerando dashboards interativos
•	Usar tags é uma boa prática na gestão de custos
•	Azure permite o uso de instâncias Spot, que têm descontos de até 90%, mas que podem ser interrompidas a qualquer momento. São ideais para testes, simulações e afins
•	Reserved instances: Economia de até 72% ao reservar e pagar antecipadamente por recursos como VMs, banco de dados e armazenamento.
o	Ideal para workloads previsíveis, como máquinas de produção que ficam ativas 24/7

# Ferramentas de implantação:

•	O cloud shell no portal da Azure vem com Terraform, Python, Node.js, Git, Docker e outras ferramentas pré-instaladas
o	O cloud shell também permite usar duas versões de terminal: Powershell e Bash
•	É possível instalar o Azure CLI para usar comandos da azure direto do Bash de uma máquina Linux
•	As implantações podem ser feitas pelo portal da Azure, através da interface gráfica simples. É a forma ideal para iniciantes
•	ARM: Azure Resource Manager – Arquivos JSON com templates que definem recursos e configurações. Suporta IaC
* Azure Bicep é uma linguagem declarativa de Infraestrutura com Código criada pela Microsoft, no intuito de contornar a complexidade dos códigos do ARM Template
	* O Bicep não substitui o ARM. Ao invés disso, seu código é convertido para os templates JSON ARM

# Monitoramento, dashboards e etc

* A Azure fornece o Azure Monitor para verificar a saúde do ambiente, trazendo informações sobre consumo de CPU, RAM, IOPS (Operações de entrada e saída de dados por segundo - uso de disco)
* Gráficos do Azure Monitor podem ser agregados em uma dashboard
* O Portal Azure também têm uma seção toda dedicada ao monitoramento de custos, trazendo informações sobre gastos agregados por grupo de recursos, tipo de recursos, TAGs ou até mesmo por recursos individualmente, possibilitando assim um melhor gerenciamento sobre os gastos da infraestrutura
* As imagens padrão de máquinas virtuais na Azure já vêm com o agent pré-instalado, facilitando assim o monitoramento e a integração dos recursos com a possibilidade de automação

