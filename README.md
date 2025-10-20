
  <p align="center"><b>Anotações sobre a aula AWS CloudFormation</b></p>


O AWS CloudFormation é um serviço que automatiza a criação, configuração e gerenciamento de recursos da AWS por meio de modelos (templates) definidos em arquivos YAML ou JSON. Ele permite que você gaste menos tempo configurando manualmente serviços e mais tempo desenvolvendo seus aplicativos.

Em vez de criar e conectar manualmente recursos como instâncias EC2, grupos de Auto Scaling, bancos de dados RDS e balanceadores de carga (ELB), o CloudFormation executa todo esse processo automaticamente com base no modelo fornecido.

Cada modelo gera uma stack (pilha) — que é um conjunto de recursos criados, configurados e gerenciados como uma única unidade. Assim, é possível criar, atualizar ou excluir toda a infraestrutura de uma vez, de forma simples e segura.

Além disso, o CloudFormation facilita a replicação de ambientes em várias regiões, garantindo consistência e alta disponibilidade das aplicações. Com isso, o mesmo modelo pode ser reutilizado para implantar os mesmos recursos de forma padronizada em diferentes ambientes (como desenvolvimento, teste e produção).

Outro benefício importante é o controle de versão: como os templates são arquivos de texto, podem ser versionados em sistemas como o Git. Isso permite rastrear alterações na infraestrutura, identificar quem fez cada modificação e até reverter versões anteriores, caso seja necessário.

Em resumo, o CloudFormation e os stacks oferecem uma abordagem prática e confiável para gerenciar infraestrutura como código (IaC), proporcionando automação, consistência, rastreabilidade e agilidade em toda a operação na nuvem.


<br><br><br>

 
:point_right: Exemplo simples de template (YAML):

<img width="534" height="216" alt="print_template" src="https://github.com/user-attachments/assets/be25e785-179c-4f57-9912-b265e2b62fb8" />

 :point_right: Ao criar esse template no CloudFormation, ele gera automaticamente um bucket S3 com o nome especificado.

<br><br>

:point_right: Casos de uso:

:red_circle:  Infraestrutura como código (IaC) – Automatizar criação e configuração de recursos.

:red_circle:  Criação de ambientes complexos – Provisionar arquiteturas completas (VPC, EC2, RDS, etc.).

:red_circle:  Padronização de ambientes – Garantir consistência entre dev, teste e produção.

:red_circle:  Deploy de aplicações e stacks – Criar, atualizar ou deletar recursos agrupados.

:red_circle:  Automação de atualizações – Atualizar recursos de forma controlada com Change Sets.

:red_circle:  Integração com CI/CD – Deploy automático via pipelines.

:red_circle:  Gerenciamento de dependências – Criar recursos na ordem correta automaticamente.

:red_circle:  Recuperação de desastres – Recriar rapidamente ambientes inteiros.

:red_circle:  Multi-região e multi-conta – Replicar ambientes em diferentes regiões ou contas.

:red_circle:  Teste de infraestrutura – Criar ambientes temporários para testes.




