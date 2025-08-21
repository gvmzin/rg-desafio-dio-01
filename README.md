# Desafio de Projeto DIO: Provisionando uma VM no Microsoft Azure

Este repositório documenta a experiência prática de provisionar uma Máquina Virtual (VM) do Windows Server no Microsoft Azure, como parte de um Desafio de Projeto para a **Digital Innovation One (DIO)**. O objetivo foi aplicar os conceitos de computação em nuvem em um cenário real, passando por todas as etapas: desde a criação de recursos até o acesso remoto à máquina.

---

## 🚀 Laboratório Prático: Passo a Passo da Experiência

A seguir, a documentação detalhada de cada etapa executada para a criação e acesso da Máquina Virtual, ilustrada com as capturas de tela do processo.

### 1. Criação do Grupo de Recursos e Configuração da VM
O primeiro passo foi a criação de um Grupo de Recursos (`Resource Group`) e a configuração inicial da Máquina Virtual. Foram definidos o nome da VM (`vm-windows-dio`), a região, a imagem do sistema operacional (Windows Server) e as credenciais de administrador.

![Configuração da Máquina Virtual - Parte 1](images/AzureMVCriacao.PNG)

A configuração foi complementada com a definição do tamanho da VM e a confirmação das credenciais. O passo mais importante aqui foi garantir que a porta de entrada para **RDP (3389)** estivesse permitida, para possibilitar o acesso remoto.

![Configuração da Máquina Virtual - Parte 2](images/AzureMVCriacao2.PNG)

### 2. Validação e Implantação
Após a configuração, o Azure realizou uma validação para garantir que todos os parâmetros estavam corretos. Com a "Validação Aprovada", a implantação da VM foi iniciada.

![Validação Aprovada](images/AzureMVValidacao.PNG)

O processo de implantação foi concluído com sucesso, indicando que todos os recursos da VM foram provisionados corretamente na nuvem da Microsoft.

![Implantação Concluída](images/AzureMVCriada.PNG)

### 3. Acesso à Máquina Virtual
Com a VM em execução e ativa, o próximo passo foi navegar até a sua página de "Visão Geral" para obter o endereço de IP público, essencial para a conexão.

![Visão Geral da VM com IP Público](images/AzureMVAcesso1.PNG)

A partir da tela de visão geral, a opção "Conectar" via RDP foi selecionada para baixar o arquivo de conexão necessário.

![Tela de Conexão RDP](images/AzureMVConexao.PNG)

### 4. Conexão Realizada com Sucesso!
Finalmente, utilizando o arquivo RDP e as credenciais de administrador, a conexão com a máquina virtual foi estabelecida com sucesso. A imagem abaixo mostra o painel "Server Manager" da VM do Windows Server, comprovando o acesso remoto bem-sucedido.

![Conexão bem-sucedida à VM](images/AzureMVConectado.jpeg)

---

## 📚 Fundamentos Teóricos Aplicados (Resumo AZ-900)

Esta seção resume os principais conceitos de computação em nuvem que fundamentaram a execução do laboratório prático.

### O que é Computação em Nuvem?
Computação em nuvem é a entrega de serviços de computação—incluindo servidores, armazenamento, bancos de dados, rede, software, análise e inteligência—pela Internet ("a nuvem"). Em vez de possuir e manter sua própria infraestrutura de computação, você pode acessar esses serviços de um provedor de nuvem como a Microsoft (Azure), Amazon (AWS) ou Google (GCP).

**Principais Vantagens:**
* **Custo-benefício:** Paga-se apenas pelo que se usa, eliminando grandes custos iniciais com hardware.
* **Escalabilidade Global:** Capacidade de aumentar ou diminuir recursos conforme a demanda, em qualquer lugar do mundo.
* **Desempenho:** Acesso a datacenters de última geração, garantindo alta performance e baixa latência.
* **Segurança:** Provedores de nuvem investem pesadamente em segurança, oferecendo uma infraestrutura robusta.
* **Velocidade e Agilidade:** Provisionamento de recursos em minutos, acelerando a inovação.
* **Confiabilidade:** Alta disponibilidade, backup e recuperação de desastres simplificados.

### Modelos de Serviço em Nuvem
* **IaaS (Infraestrutura como Serviço):** O modelo mais flexível, onde se aluga a infraestrutura de TI (servidores, redes, armazenamento). A criação da VM neste projeto é um exemplo clássico de IaaS.
* **PaaS (Plataforma como Serviço):** Fornece uma plataforma para desenvolvimento, sem se preocupar com a infraestrutura subjacente. Exemplos: Banco de Dados SQL do Azure, Serviço de Aplicativo.
* **SaaS (Software como Serviço):** Software pronto para uso, entregue pela internet. Exemplos: Microsoft 365, Gmail.

### Modelos de Implantação em Nuvem
* **Nuvem Pública:** Recursos pertencentes e operados por um provedor de nuvem terceirizado (como a Microsoft Azure) e entregues pela internet.
* **Nuvem Privada:** Recursos usados exclusivamente por uma única organização.
* **Nuvem Híbrida:** Uma combinação de nuvens públicas e privadas, conectadas para compartilhar dados e aplicativos.

### Principais Conceitos do Microsoft Azure (AZ-900)
* **Regiões e Zonas de Disponibilidade:** O Azure é composto por uma vasta rede de datacenters organizados em Regiões geográficas. Zonas de Disponibilidade são locais isolados dentro de uma região para aumentar a resiliência.
* **Grupos de Recursos:** Contêineres para gerenciar os recursos de uma solução. Foi o primeiro item criado neste projeto.
* **Principais Serviços:**
    * **Computação:** Máquinas Virtuais (VMs), Serviços de Aplicativos, Azure Functions (Serverless).
    * **Armazenamento:** Blobs, Arquivos, Discos.
    * **Banco de Dados:** SQL do Azure, Cosmos DB.
    * **Rede:** Rede Virtual (VNet), Balanceador de Carga, Gateway de VPN.
* **Segurança e Conformidade:** O Azure oferece ferramentas como Azure Active Directory (Azure AD), Autenticação Multifator (MFA) e Grupos de Segurança de Rede (NSGs) para proteger os recursos. O NSG, por exemplo, foi o que permitiu a liberação da porta 3389 para o acesso RDP.
* **Preços e Gerenciamento de Custos:** O Azure opera principalmente no modelo "pague pelo que usar". Ferramentas como a Calculadora de Preços e o Gerenciamento de Custos auxiliam no planejamento e controle dos gastos.
