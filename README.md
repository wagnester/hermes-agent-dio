## Hermes Agent: visão técnica para estudo
### O que é
O **Hermes Agent** é um agente de inteligência artificial de código aberto desenvolvido pela Nous Research. Ele combina um modelo de linguagem com ferramentas, memória e um ciclo de execução capaz de interpretar pedidos, escolher ações e usar os resultados dessas ações para continuar o trabalho.

Diferentemente de um chatbot que apenas responde com texto, um agente pode interagir com o ambiente em que está executando: por exemplo, consultar arquivos, rodar comandos ou chamar serviços externos. As ferramentas disponíveis dependem da configuração e das permissões da instalação.

> Este texto descreve a arquitetura em termos gerais. Os detalhes de implementação, comandos e integrações podem variar entre versões e configurações do Hermes Agent.

### Componentes principais
Uma instalação típica de um agente como o Hermes pode ser entendida por estes componentes:
- **Modelo de linguagem:** interpreta a solicitação, analisa o contexto e decide se deve responder ou solicitar uma ação.
- **Orquestrador:** coordena o ciclo entre modelo, ferramentas e resposta final. Mantém o estado da execução e controla quais ações podem ocorrer.
- **Ferramentas:** interfaces para executar tarefas fora do modelo, como operar um terminal, consultar dados ou acessar serviços configurados.
- **Contexto e memória:** informações fornecidas durante a conversa e, quando habilitada, informações persistidas para uso em interações futuras.
- **Camada de execução:** ambiente onde as ferramentas são executadas, sujeito às permissões e aos limites definidos na configuração.
### Ciclo de execução
De forma simplificada, uma interação segue estas etapas:
1. O agente recebe a solicitação e reúne as instruções e o contexto disponíveis.
2. O modelo interpreta o pedido e determina se consegue responder diretamente ou se precisa usar uma ferramenta.
3. Se necessário, o modelo solicita uma chamada de ferramenta com parâmetros.
4. O orquestrador valida e encaminha a chamada à ferramenta correspondente.
5. O resultado da ferramenta é incorporado ao contexto.
6. O modelo analisa o resultado e pode chamar outras ferramentas ou produzir uma resposta.
7. O agente encerra a execução quando considera que há informação suficiente para responder ou quando encontra um limite ou erro.
Esse ciclo pode ser representado assim:

```text
Solicitação
    ↓
Contexto + instruções
    ↓
Modelo de linguagem
    ├── Resposta final
    └── Chamada de ferramenta
              ↓
       Orquestrador e execução
              ↓
        Resultado da ferramenta
              └────────→ Modelo de linguagem
```

### Modelo e ferramentas
O modelo de linguagem não executa diretamente comandos do sistema nem acessa, por si só, serviços externos. Ele produz uma solicitação estruturada para uma ferramenta. O orquestrador é responsável por encaminhar essa solicitação e devolver o resultado ao modelo.

Essa separação permite que o sistema controle quais ferramentas existem e como podem ser usadas. Também significa que o agente só pode realizar ações que estejam disponíveis na configuração e autorizadas pelo ambiente de execução.

---

# 🔍 Passo a Passo da Análise e Mitigação da Vulnerabilidade
### 1. Solicitação de Auditoria de Código (app.py)
Com o agente ativo no terminal, foi solicitado que ele atuasse como especialista em AppSec para inspecionar o arquivo de autenticação app.py, identificar falhas críticas, explicar o cenário de exploração, apontar a técnica no MITRE ATT&CK e reescrever o código de forma segura.

<img width="1309" height="885" alt="image" src="https://github.com/wagnester/hermes-agent-dio/blob/main/imagens/01.png" /> <img width="1309" height="885" alt="image" src="https://github.com/wagnester/hermes-agent-dio/blob/main/imagens/02.png" />

### 2. Diagnóstico de SQL Injection e Mapeamento MITRE ATT&CK
O agente localizou o arquivo agent/app.py e identificou uma vulnerabilidade crítica de Injeção de SQL (SQL Injection) na rotina de login, onde os parâmetros de usuário e senha eram interpolados diretamente na query SQL permitindo que um atacante manipulasse a lógica da consulta para contornar a autenticação ou extrair dados.

* **Técnica Mapeada:** MITRE ATT&CK T1190 Exploit Public-Facing Application.

* **Ações Executadas pelo Agente:** Substituição da concatenação de strings por consulta parametrizada, inclusão de validação de entrada e garantia de encerramento da conexão com o banco.

### 3. Validação do Código Mitigado (agent/app.py)
Após a refatoração conduzida pelo agente, o código final passou a implementar múltiplas camadas de defesa na função fazer_login:

1. **Validação de Tipo e Presença (isinstance):** Garante que usuario e senha sejam strings válidas e não vazias antes de abrir conexão com o banco.

2. **Consulta Parametrizada (Prepared Statement):** Utiliza placeholders (?) na instrução SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1, impedindo que entradas maliciosas sejam interpretadas como comandos SQL.

3. **Gerenciamento Seguro de Recursos (try...finally):** Assegura que conexao.close() seja sempre executado, evitando vazamento de conexões mesmo em caso de exceção.

```text
import sqlite3

def fazer_login(usuario: str, senha: str) -> str:
    """Autentica usando parâmetros separados do comando SQL."""
    if not isinstance(usuario, str) or not isinstance(senha, str):
        return "Acesso Negado."
    if not usuario or not senha:
        return "Acesso Negado."

    conexao = sqlite3.connect("banco_de_dados.db")
    try:
        resultado = conexao.execute(
            "SELECT 1 FROM usuarios "
            "WHERE username = ? AND password = ? LIMIT 1",
            (usuario, senha),
        ).fetchone()
    finally:
        conexao.close()

    return "Acesso Permitido!" if resultado is not None else "Acesso Negado."
```
<img width="1309" height="885" alt="image" src="https://github.com/wagnester/hermes-agent-dio/blob/main/imagens/03.png" /> <img width="1309" height="885" alt="image" src="https://github.com/wagnester/hermes-agent-dio/blob/main/imagens/04.png" />

# 🛡️ Recomendações Adicionais para Produção
Conforme apontado durante a revisão do agente, embora o vetor de SQL Injection tenha sido completamente mitigado com consultas parametrizadas, em um ambiente real de produção recomenda-se também:

Armazenamento Seguro de Credenciais: Substituir a comparação de senhas em texto claro por algoritmos de hash criptográfico fortes com salt (como bcrypt ou Argon2).

Controle de Tentativas: Implementar bloqueio temporário ou rate limiting para mitigar ataques de força bruta no endpoint de login.

---

## 📚 Referências: 
* https://hermesagent.com/
* **MITRE ATT&CK — T1190 (Exploit Public-Facing Application):** documentação da técnica associada à exploração de vulnerabilidades em aplicações expostas para acesso inicial. (https://attack.mitre.org/techniques/T1190/)
* **MITRE CWE-89 (SQL Injection):** definição técnica de *Improper Neutralization of Special Elements used in an SQL Command*, impactos e estratégias de mitigação. (https://cwe.mitre.org/data/definitions/89.html)
* **OWASP SQL Injection Prevention Cheat Sheet:** guia oficial de prevenção com foco em consultas parametrizadas, uso de *allow-list* para elementos estruturais e princípio do menor privilégio no banco de dados.  (https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
* **OWASP Password Storage Cheat Sheet:** recomendações para armazenamento seguro de senhas com *salting*, *peppering* e algoritmos modernos de *hashing* (priorizando **Argon2id**, seguido de **scrypt**, e **bcrypt** apenas em ambientes legados onde os anteriores não estejam disponíveis). [Acessar guia oficial](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
* **OWASP Authentication Cheat Sheet:** boas práticas de autenticação e proteção contra ataques automatizados (força bruta, *password spraying* e *credential stuffing*). (https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* **Armazenamento Seguro de Credenciais:** Substituir a comparação de senhas em texto claro por algoritmos de *hash* criptográfico com *salt* (preferencialmente `Argon2id` ou `scrypt`, conforme recomendação da OWASP).
