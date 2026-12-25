# brut-force-medusa-lab
Simulação de Ataque de Brute Force com Medusa e Kali Linux

Este projeto documenta uma simulação controlada de ataques de força bruta e testes de credenciais utilizando o Kali Linux e a ferramenta Medusa, contra uma máquina virtual vulnerável (Metasploitable 2). O objetivo é demonstrar o
entendimento prático de vulnerabilidades de autenticação, técnicas de auditoria de segurança e as respectivas medidas de mitigação.



⚠️ Aviso Legal
Este projeto foi desenvolvido estritamente para fins educacionais e de pesquisa em um laboratório isolado. A realização de testes de intrusão em sistemas sem autorização prévia é ilegal.



📋 Sumário
1. Configuração do Ambiente
2. Reconhecimento de Rede (Nmap)
3. Ataques de Força Bruta
   - Ataque ao Serviço FTP
   - Ataque a Formulários Web (DVWA)
   - Enumeração e Password Spraying em SMB
4. Criação e Gestão de Wordlists
5. Recomendações de Mitigação
6. Conclusão



1. Configuração do Ambiente

O laboratório foi estruturado utilizando o VirtualBox com duas máquinas virtuais em um ambiente totalmente isolado:
* Atacante: Kali Linux
* Alvo: Metasploitable 2 (Ambiente propositalmente vulnerável)
* Rede: Adaptador Host-Only (Rede interna) para garantir isolamento e segurança.



2. Reconhecimento de Rede (Nmap)

Antes de iniciar qualquer teste, realizou-se uma varredura de portas para identificar quais serviços estavam ativos no alvo Metasploitable 2.

bash
nmap -sV -p- <IP_DO_METASPLOITABLE>


Principais serviços identificados:
* 21/tcp - FTP (vsftpd 2.3.4)
* 22/tcp - SSH (OpenSSH 4.7p1)
* 80/tcp - HTTP (Apache / DVWA)
* 445/tcp - SMB (Samba 3.0.20)



3. Ataques de Força Bruta

Ataque ao Serviço FTP
O serviço FTP (vsftpd) foi testado utilizando o Medusa para validar credenciais comuns e fracas de usuário e senha.

bash
medusa -h <IP_ALVO> -u root -P wordlists/password_common.txt -M ftp

* Análise: O Medusa testa em paralelo combinações para encontrar acessos válidos com base na wordlist fornecida.

Ataque a Formulários Web (DVWA)
Em aplicações web mal configuradas ou com defesas fracas contra força bruta (como o DVWA no nível Low), utiliza-se o Medusa apontando para o formulário de autenticação HTTP POST.

bash
medusa -h <IP_ALVO> -U wordlists/users.txt -P wordlists/passwords.txt -m HTTP -M http --url /dvwa/login.php


Enumeração e Password Spraying em SMB
O protocolo SMB foi auditado para enumerar usuários válidos e testar uma senha padrão em massa (password spraying).

bash
medusa -h <IP_ALVO> -U wordlists/users_smb.txt -p senha123 -M smb




4. Criação e Gestão de Wordlists

O uso de dicionários eficientes é essencial para auditorias bem-sucedidas. Foram criados arquivos personalizados contendo variações de nomes de usuários comuns e senhas fracas frequentes em ambientes corporativos.

* users.txt: Contém nomes como admin, root, administrator, guest.
* passwords.txt: Contém senhas padrão comuns (ex: 123456, password, admin, toor).



5. Recomendações de Mitigação

Para proteger sistemas contra ataques de força bruta, recomenda-se a adoção das seguintes práticas:
1. Políticas de Senhas Fortes: Exigir complexidade, tamanho mínimo e expiração periódica de senhas.
2. Bloqueio de Conta (Account Lockout): Bloquear temporariamente contas após um número limitado de tentativas falhas de login.
3. Autenticação Multifator (MFA): Implementar MFA em serviços críticos (SSH, VPNs, painéis web).
4. Ferramentas de Proteção de Perímetro: Utilizar ferramentas como Fail2ban ou Web Application Firewalls (WAF) para banir IPs com comportamento suspeito.
5. Alteração de Padrões: Modificar portas padrão de serviços e desabilitar acessos desnecessários.



6. Conclusão
Este laboratório permitiu compreender na prática como funcionam os ataques automatizados de força bruta e a importância de manter uma postura de segurança defensiva proativa em redes corporativas.

