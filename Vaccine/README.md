# Vaccine

## Plataforma
Hack The Box (Starting Point)

## Dificuldade
Very Easy (Tier 2)

## Ferramentas
- Nmap
- FTP
- John the Ripper
- Burp Suite
- sqlmap
- Netcat
- SSH
- Vim

## Aprendizados
- Identifiquei os serviços FTP, SSH e Apache HTTP em funcionamento nas portas 21, 22 e 80
- Explorei o acesso anônimo ao FTP para obter um arquivo ZIP protegido por senha
- Utilizei o John the Ripper para recuperar a senha do arquivo ZIP
- Analisei o código-fonte PHP da aplicação e compreendi seu mecanismo de autenticação
- Utilizei o Burp Suite para interceptar e salvar uma requisição HTTP autenticada
- Identifiquei e explorei uma vulnerabilidade de SQL Injection no parâmetro `search`
- Identifiquei o PostgreSQL como banco de dados utilizado pela aplicação
- Utilizei o sqlmap com a opção `--os-shell` para obter execução de comandos no sistema operacional como usuário `postgres`
- Utilizei SSH para estabelecer uma sessão remota estável com o usuário `postgres`
- Identifiquei uma configuração de sudo que permitia executar o Vim como root sobre um arquivo específico
- Explorei o recurso de execução de comandos externos do Vim para realizar a escalada de privilégios até root

## Conceitos praticados
- Enumeração de serviços
- FTP Anonymous
- Recuperação de senhas
- Análise de código-fonte PHP
- Interceptação de requisições HTTP
- SQL Injection
- PostgreSQL
- Remote Command Execution (RCE)
- Linux
- SSH
- Sudo Misconfiguration
- Privilege Escalation

## Mitigações
- Desabilitar o acesso anônimo ao FTP e restringir permissões de leitura e download
- Utilizar armazenamento seguro de senhas, com algoritmos modernos de hash e salt
- Utilizar consultas preparadas (Prepared Statements) para impedir SQL Injection
- Validar e sanitizar adequadamente os dados recebidos pela aplicação
- Aplicar o princípio do menor privilégio às contas e permissões do PostgreSQL
- Restringir funcionalidades de execução de comandos do sistema operacional pelo banco de dados
- Revisar regras de sudo e evitar conceder privilégios administrativos a editores de texto
- Restringir o acesso SSH e aplicar políticas adequadas de autenticação

## Tempo de resolução
3 horas, 17 minutos e 23 segundos

## Data
29-11-2026

