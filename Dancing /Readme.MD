# Dancing

## Plataforma
Hack The Box (Starting Point)

## Dificuldade
Very Easy

## Ferramentas
- Nmap
- smbclient

## Aprendizados
- Identifiquei o serviço SMB por meio de enumeração com Nmap
- Aprendi que o SMB permite o compartilhamento de arquivos e recursos em sistemas Windows
- Enumerei os compartilhamentos disponíveis no servidor
- Acessei um compartilhamento sem autenticação
- Localizei e capturei a flag
- Reforcei a importância da enumeração antes de qualquer tentativa de exploração

## Comandos utilizados
- `nmap -sV <IP>`
- `smbclient -L //<IP>`
- `smbclient //<IP>/<compartilhamento>`

## Conceitos praticados
- Enumeração de serviços
- SMB (Server Message Block)
- Compartilhamento de rede
- Acesso anônimo

## Mitigações
- Desabilitar o acesso anônimo a compartilhamentos SMB
- Aplicar o princípio do menor privilégio
- Restringir os compartilhamentos desnecessários
- Manter o SMB atualizado e monitorado

## Tempo de resolução
20 minutos

## Data
01-08-2026
