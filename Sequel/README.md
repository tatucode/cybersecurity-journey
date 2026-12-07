# Sequel

## Plataforma
Hack The Box (Starting Point)

## Dificuldade
Very Easy

## Ferramentas
- Nmap
- MySQL

## Aprendizados
- Descobri com o Nmap que o `MySQL` roda na porta 3306
- Descobri o parâmetro `-sC` do Nmap, que roda scripts padrão para varreduras mais profundas, e o usei junto do `-sV`, que identifica versões
- Aprendi que o usuário `root` do `MariaDB` estava configurado sem senha, o que permitiu o acesso

## Conceitos praticados
- Enumeração de serviços
- Banco de dados MySQL
- Acesso root no MariaDB
- Acesso remoto ao banco de dados

## Mitigações
- Definir uma senha forte para o usuário `root` (autenticação obrigatória)
- Desabilitar o acesso remoto ao banco de dados
- Implementar regras de firewall, caso seja extremamente necessário que o banco de dados receba conexões externas

## Tempo de resolução
41 minutos

## Data
06-09-2026

## Imagens
<img width="616" height="324" alt="image" src="https://github.com/user-attachments/assets/3f35dd4d-8744-4d4a-a3a4-19de44e354d2" />

<img width="855" height="535" alt="image" src="https://github.com/user-attachments/assets/616b7d2d-eda5-490a-ba94-8aba2842c3db" />

