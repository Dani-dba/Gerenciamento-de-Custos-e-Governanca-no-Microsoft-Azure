## 📋 Visão Geral do Projeto
Este projeto explora as estratégias e ferramentas de gerenciamento de custos no ecossistema Azure, abordando desde cálculo de preços e TCO até monitoramento contínuo e otimização de gastos, alinhados aos conceitos da certificação AZ-900.

## 🎯 O que Aprendi

### **1. Fatores que Afetam Custos no Azure**
#### **Principais Drivers de Custo**
```
azurecli
# Verificando custos atual por resource group
az consumption usage list --query "[].{ResourceGroup:instanceName, Cost:pretaxCost}" --output table 
```


- **Tipo de Recurso**: VMs, Storage, Databases, Networking

- **Localização** (Region): Preços variam por região geográfica

- **Tier de Serviço**: Basic, Standard, Premium

- **Utilização**: Consumo real vs. provisionado

- **Duração**: Tempo de execução dos recursos

- **Tráfego de Dados**: Egress vs. ingress data transfer

### **Azure Marketplace**
- **Ofertas**: Imagens de VM, soluções de software, serviços gerenciados

- **Licenciamento**: BYOL (Bring Your Own License) vs. Pay-as-you-go

- **Certificação**: Todos os serviços certificados para execução no Azure

## **2. Ferramentas de Calculação de Custos**
### **Azure Pricing Calculator**

```
bash
# Exemplo de cálculo conceitual para uma VM
# Calculator Azure → Virtual Machines → D2s_v3 → 730 hours → East US
```

- **Estimativas Precisas**: Cálculo detalhado por serviço

- **Configuração Flexível**: Região, tier, opções de billing

- **Cenários Comparativos**: Diferentes configurações side-by-side

### **TCO Calculator (Total Cost of Ownership)**
```
json
// Exemplo de input TCO Calculator
{
  "servers": 50,
  "storage": 20, // TB
  "databases": 10,
  "network": 1, // Gbps
  "location": "East US"
}
```

- **Comparação Cloud vs. On-Premises**: Economia total de migração

- **Análise de 3 anos**: Projeção de longo prazo

- **Customização**: Infraestrutura local específica

## **3. Azure Cost Management + Billing**
### **Monitoramento e Análise**

```
bash
# Configurando orçamento via Azure CLI (exemplo conceitual)
az consumption budget create --amount 1000 --category cost --time-grain monthly --start-date 2024-01-01
```

- **Dashboard de Custos**: Visualização em tempo real

- **Orçamentos**: Alertas de gastos e limites

- **Recomendações**: Sugestões de otimização automática

- **Análise de Tendências**: Padrões de consumo históricos

### **Relatórios Detalhados**
- **Por Recursos**: Breakdown de custos individual

- **Por Departamento**: Alocação organizacional

- **Por Projeto**: Custo por iniciativa específica

- **Por Tag**: Agrupamento personalizado

## **4. Tags para Governança de Custos**
### **Implementação de Tags**
```
azurecli
# Aplicando tags a um resource group
az group update --name meu-rg --tags Environment=Production Project=Finance CostCenter=IT-001

# Listando recursos por tag
az resource list --tag Environment=Production --query "[].{Name:name, Type:type}" --output table
```

- **Metadados Estruturados**: Pares nome-valor

- **Organização Lógica**: Taxonomia consistente

- **Agregação de Custos**: Agrupamento por categorias

- **Automation**: Aplicação em massa via policies

Estratégias de Tagging
|	Tag				|	Valor					|	Propósito	|
|-------------------|---------------------------|---------------|
|	Environment		|	Dev/Test/Prod			|	Controle de acesso e custos	|
|	Project			|	Nome do Projeto			|	Alocação orçamentária	|
|	CostCenter		|	Código departamental	|	Chargeback interno	|
|	Owner			|	email@empresa.com		|	Responsabilidade	|
|	SLA				|	Gold/Silver/Bronze		|	Nível de serviço	|


## **5. Estratégias de Otimização de Custos**
### **Otimização de Recursos**
```
bash
# Identificando VMs subutilizadas (exemplo conceitual)
# Azure Advisor → Cost Recommendations → Right-size underutilized virtual machines
```

- **Right-Sizing**: Ajuste de recursos conforme necessidade real

- **Desligamento Automático**: Shutdown de recursos não produtivos

- **Reserved Instances**: Desconto por compromisso de longo prazo

- **Spot Instances**: Preço reduzido por capacidade não utilizada

### **Monitoramento Contínuo**
- **Alertas Proativos**: Notificações antes de excessos

- **Relatórios Agendados**: Email reports periódicos

- **Análise de Anomalias**: Detecção de padrões incomuns

- **Forecasting**: Previsão de gastos futuros

## **🛠️ Ferramentas Utilizadas**
- **Azure Pricing Calculator**

- **TCO Calculator**

- **Azure Cost Management + Billing**

- **Azure Advisor**

- **Azure Policy**

- **Azure CLI e PowerShell**

- **Power BI Integration**

## **📊 Comparativo de Ferramentas de Custo**
|	Ferramenta					|	Propósito					|	Melhor Para	|
|-------------------------------|-------------------------------|---------------|
|	Pricing Calculator			|	Estimativa precisa			|	Planejamento inicial, comparações	|
|	TCO Calculator				|	Economia de migração		|	Business case para cloud	|
|	Cost Management				|	Monitoramento contínuo		|	Controle operacional, otimização	|
|	Azure Advisor				|	Recomendações				|	Melhorias automáticas	|

## **🔧 Implementações Práticas**
### **Criando Orçamento com Alertas**
```
bash
# Criando budget com alertas (exemplo conceitual)
az consumption budget create \
  --name "MonthlyBudget" \
  --amount 5000 \
  --category cost \
  --time-grain monthly \
  --start-date 2024-05-01 \
  --end-date 2024-12-31 \
  --contact-emails "admin@empresa.com" \
  --operator greaterThan \
  --threshold 90
```
### **Aplicando Política de Tags**
```

json
// Azure Policy para enforcement de tags
{
  "if": {
    "field": "tags",
    "exists": "false"
  },
  "then": {
    "effect": "deny"
  }
}
```

## **🚦 Principais Desafios e Soluções**  
|	Desafio						|	Solução Implementada	|
|-------------------------------|---------------------------|
|	Visibilidade de Custos		|	Implementação de Azure Cost Management dashboards	|
|	Alocação de Custos			|	Tags consistentes para agrupamento e reporting	|
|	Otimização Contínua			|	Azure Advisor para recomendações automáticas	|
|	Previsão Orçamentária		|	Relatórios de forecasting e trend analysis	|
|	Governança					|	Azure Policy para enforcement de tags	|

## **📈 Melhores Práticas Aplicadas**
1. **Tagging Consistente**: Metadados padronizados para todos os recursos

2. **Monitoramento Proativo**: Alertas configurados para 80-90% do orçamento

3. **Revisão Regular**: Análise semanal/mensal de custos e otimizações

4. **Right-Sizing**: Ajuste contínuo de recursos conforme utilização real

5. **Reserved Instances**: Compromisso para workloads estáveis e previsíveis

## **💡 Casos de Uso Implementados**
- **Chargeback Departamental**: Tags CostCenter para alocação precisa

- **Orçamento por Projeto**: Monitoring específico por iniciativa

- **Otimização Automática**: Implementação de recomendações do Advisor

- **Compliance Financeiro**: Relatórios detalhados para auditoria

## **🔗 Links Úteis e Materiais de Apoio**
[Azure Pricing Calculator](https://azure.com/e/)

[TCO Calculator](https://azure.com/tco)

[Azure Cost Management Documentation](https://learn.microsoft.com/azure/cost-management-billing/)

[Azure Tagging Strategies](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-tagging)

[Slides do Curso - Gerenciamento de Custos](https://web.dio.me/track/formacao-microsoft-az-900-certification/course/gerenciamento-de-custos/learning/a9356147-1395-41b7-b1de-44ff2f4d772c?autoplay=1)


## **🌐 Integrações e API**
- **Power BI Connector**: Visualizações customizadas de custos

- **REST API**: Automatização de relatórios e alertas

- **Webhooks**: Integração com sistemas internos

- **Export Automático**: Dados brutos para análise avançada

## **📝 Conclusão e Insights**
O laboratório proporcionou uma visão abrangente do gerenciamento financeiro na nuvem:

- O controle de custos é tão importante quanto a performance técnica

- Ferramentas nativas do Azure fornecem visibilidade completa

- Tags são fundamentais para governança e chargeback

- Otimização contínua gera economias significativas

- Previsibilidade é possível com análise e forecasting

## **🎯 Próximos Passos de Aprendizado**
- Explorar Azure Policy para governança avançada

- Estudar Azure Blueprints para compliance

- Aprofundar em FinOps practices

- Aprender Azure Automation para otimização

- Explorar Multi-Cloud Cost Management

*Desenvolvido como parte do Bootcamp Formação Microsoft AZ-900 Certification na DIO*