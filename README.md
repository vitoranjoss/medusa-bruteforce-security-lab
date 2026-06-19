# 🐉🐧 Desafio DIO - Ataque de Força Bruta com Medusa e Kali Linux
**Autor:** Vitor Oliveira  
**Plataforma:** DIO (Digital Innovation One)  
**Projeto:** Laboratório de Segurança Ofensiva
## Introdução

Este projeto foi desenvolvido como parte do desafio proposto pela DIO, com foco na compreensão e aplicação de técnicas de força bruta utilizando o Kali Linux e a ferramenta Medusa em um ambiente controlado. O objetivo principal foi explorar as etapas de reconhecimento, enumeração e validação de credenciais em serviços vulneráveis, utilizando máquinas virtuais configuradas exclusivamente para fins educacionais.

O laboratório foi composto por uma máquina atacante executando o 🐉 Kali Linux e uma máquina alvo executando o 🐧 Metasploitable 2, ambas hospedadas no VirtualBox.

---

# 🎯 Objetivos

* Compreender o funcionamento de ataques de força bruta em diferentes protocolos.
* Utilizar o Medusa para auditoria e validação de credenciais.
* Praticar técnicas de reconhecimento e enumeração de serviços.
* Identificar credenciais fracas em ambientes vulneráveis.
* Documentar todas as etapas do processo de forma técnica e organizada.

---

# 🖥️ Ambiente Utilizado

## 🐉 Máquina Atacante

* Kali Linux
* Medusa
* Nmap
* Enum4linux
* SMBClient

## 🐧 Máquina Alvo

* Metasploitable 2
* DVWA (Damn Vulnerable Web Application)

## 📦 Plataforma de Virtualização

* VirtualBox
* Rede Host-Only

---

# 🔍 Etapa 1 – Reconhecimento com Nmap

A primeira fase consistiu na identificação dos serviços expostos pela máquina alvo por meio de um escaneamento direcionado utilizando o Nmap.

```bash
nmap -sV -p 21,22,80,139,445 192.168.0.204
```

### Portas Identificadas

| Porta | Serviço |
| ----- | ------- |
| 21    | FTP     |
| 22    | SSH     |
| 80    | HTTP    |
| 139   | NetBIOS |
| 445   | SMB     |

Os resultados permitiram mapear a superfície de ataque disponível e direcionar as etapas subsequentes de enumeração e validação de credenciais.

---

# 🐧 Etapa 2 – Enumeração SMB

Para coletar informações detalhadas sobre o serviço Samba, foi utilizada a ferramenta Enum4linux.

```bash
enum4linux -a 192.168.0.204 | tee enum4_output.txt
```

A execução do comando possibilitou a obtenção de informações como:

* Usuários cadastrados no sistema;
* Compartilhamentos SMB disponíveis;
* Informações de domínio;
* Configurações do serviço Samba.

O comando `tee` foi empregado para registrar toda a saída da ferramenta em um arquivo de log, facilitando a análise posterior.

---

# 📂 Etapa 3 – Enumeração de Compartilhamentos

Após a identificação de usuários válidos, foi utilizado o SMBClient para verificar os compartilhamentos disponíveis no serviço SMB.

```bash
smbclient -L //192.168.0.204 -U msfadmin
```

### Compartilhamentos Encontrados

| Compartilhamento |
| ---------------- |
| print$           |
| tmp              |
| opt              |
| IPC$             |
| ADMIN$           |
| msfadmin         |

O resultado confirmou que o serviço SMB estava ativo e acessível, permitindo a enumeração dos recursos compartilhados.

---

# 📝 Etapa 4 – Criação das Wordlists

Para a realização dos testes, foram criadas listas simples contendo usuários e senhas.

### Usuários

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

### Senhas

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

### Lista para Password Spraying

```bash
echo -e "123456\npassword\nWelcome123\nmsfadmin" > senhas_spray.txt
```

---

# 🌐 Etapa 5 – Ataque de Força Bruta no DVWA

Nesta etapa foi utilizado o módulo HTTP do Medusa para automatizar tentativas de autenticação na aplicação DVWA.

```bash
medusa -h 192.168.0.204 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m 'FORM:username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL:Login failed' -t 6
```

Durante a configuração do ataque, foi utilizado o DevTools do navegador para identificar corretamente os parâmetros do formulário de autenticação.

Essa atividade demonstrou como aplicações web podem se tornar vulneráveis a ataques automatizados quando não possuem mecanismos adequados de proteção, como limitação de tentativas, CAPTCHA ou autenticação multifator.

---

# 📡 Etapa 6 – Ataque de Força Bruta no FTP

Em seguida, foi realizado um ataque baseado em dicionário contra o serviço FTP da máquina alvo.

```bash
medusa -h 192.168.0.204 -U users.txt -P pass.txt -M ftp -t 6
```

O Medusa executou automaticamente as combinações de usuários e senhas presentes nas wordlists, permitindo a validação de credenciais válidas de forma automatizada.

---

# 🐧 Etapa 7 – Password Spraying em SMB

Foi conduzido um teste de Password Spraying utilizando o protocolo SMB, técnica que consiste em testar uma mesma senha contra múltiplos usuários para reduzir a probabilidade de bloqueio de contas.

```bash
medusa -h 192.168.0.204 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

### Resultado Obtido

Durante os testes, o Medusa identificou uma credencial válida:

```text
User: msfadmin
Password: msfadmin
```

Após a descoberta da credencial, o acesso foi validado utilizando o SMBClient:

```bash
smbclient -L //192.168.0.204 -U msfadmin
```

A autenticação foi realizada com sucesso e os compartilhamentos disponíveis foram listados corretamente.

---

# 🛡️ Medidas de Mitigação

Para reduzir os riscos associados a ataques de força bruta e Password Spraying, recomenda-se a adoção das seguintes medidas:

* Utilização de senhas fortes e complexas;
* Implementação de autenticação multifator (MFA);
* Bloqueio temporário de contas após múltiplas tentativas de autenticação malsucedidas;
* Monitoramento contínuo de logs e eventos de segurança;
* Restrição de acessos SMB desnecessários;
* Aplicação de políticas de renovação periódica de senhas;
* Utilização de mecanismos de proteção, como CAPTCHA, em aplicações web.

---

# ✅ Conclusão

O laboratório permitiu compreender, na prática, o funcionamento de ataques de força bruta em diferentes serviços, incluindo HTTP, FTP e SMB. Além disso, proporcionou experiência com técnicas de reconhecimento, enumeração e validação de credenciais utilizando ferramentas amplamente empregadas em avaliações de segurança.

Os resultados reforçam a importância da adoção de credenciais robustas e da implementação de mecanismos de proteção capazes de mitigar tentativas automatizadas de autenticação.

Todo o ambiente utilizado foi controlado e configurado exclusivamente para fins acadêmicos e educacionais.

🐉 Kali Linux • 🐧 Linux • 🎓 Projeto desenvolvido para fins acadêmicos e educacionais.
