# Fundamentos de Cibersegurança

## Conceitos Essenciais
- **Vulnerabilidade:** Fraqueza ou falha no design, implementação, operação ou gerenciamento de um sistema, código ou infraestrutura que pode ser explorada.
- **Ameaça:** Qualquer circunstância, evento ou agente com potencial de causar impacto adverso a um ativo ao explorar uma vulnerabilidade.
- **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade combinada com o impacto técnico e de negócio resultante desse evento.

## Tríade CIA (Confidencialidade, Integridade e Disponibilidade)
- **Confidencialidade:** Garantia de que a informação seja acessada apenas por pessoas ou sistemas autorizados (ex.: controle de acesso, criptografia).
- **Integridade:** Garantia de que os dados não sejam alterados ou destruídos de forma não autorizada (ex.: validação de entrada, hashes, controle de versão).
- **Disponibilidade:** Garantia de que sistemas e dados estejam acessíveis quando necessários (ex.: redundância, rate limiting, backups).

## Boas Práticas de AppSec e Infraestrutura
- **Validação e Sanitização:** Nunca confiar em entradas fornecidas pelo usuário; utilizar consultas parametrizadas (*Prepared Statements*) para evitar injeções.
- **Princípio do Menor Privilégio:** Conceder apenas as permissões estritamente necessárias para cada usuário, serviço ou aplicação.
- **Defesa em Profundidade:** Aplicar múltiplas camadas de proteção (rede, sistema operacional, aplicação e dados) para que a falha de uma camada não comprometa todo o ambiente.
- **Gestão de Configuração:** Desativar serviços desnecessários, alterar credenciais padrão e restringir portas expostas antes de colocar ambientes em produção.
