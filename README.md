# Auditoria de Força Bruta em Ambiente Controlado (Kali Linux, Medusa e Metasploitable 2)

> ⚠️ **Aviso ético e de escopo:** todos os testes documentados neste repositório foram realizados **exclusivamente em ambiente de laboratório isolado** (VirtualBox em rede *Host-Only*), com máquinas virtuais criadas para fins educacionais. Nunca execute testes de segurança em sistemas sem autorização explícita.

## Sobre o Projeto

Este repositório documenta minha jornada prática no **Desafio de Projeto da DIO**, partindo do zero absoluto na montagem de um laboratório de cibersegurança.

Como o desafio é flexível e prioriza o aprendizado real, optei por aprofundar e documentar dois cenários completos com abordagens contrastantes:
- **Cenário 1 — FTP (sucesso):** configuração, validação manual e teste com *wordlists* simples em ambiente isolado.
- **Cenário 2 — Aplicação Web / DVWA (falha investigada e lições aprendidas):** análise HTTP no DevTools, investigação de **falsos positivos**, limitações práticas da ferramenta frente a redirecionamentos `302` e divergências de versão/documentação.

---

## Objetivos de Aprendizagem

- Montar um laboratório seguro e isolado com **Kali Linux** e **Metasploitable 2** no VirtualBox;
- Validar conectividade, mapear serviços com **Nmap** e entender portas essenciais (FTP, SSH, HTTP e SMB);
- Compreender o funcionamento de ataques de dicionário/força bruta e o risco de **falsos positivos**;
- Analisar requisições HTTP reais (`POST`, `302`, `200`, `404` e cookies de sessão) pelo navegador;
- Propor medidas práticas de **mitigação** para os serviços avaliados;
- Praticar documentação técnica clara e organização de portfólio no GitHub.

---

## Estrutura do Repositório

```text
├── README.md
├── /evidencias
│   ├── 01-nmap-scan.txt
│   └── 02-ftp-resultado.txt
├── /wordlists
│   ├── usuarios.txt
│   └── senhas.txt
└── /images
    ├── 01. Criando Rede Host-Only.png
    ├── 02. Metaspoitable erro 64bit.png
    ├── 03. Erro de metalocalização CPU PaeINX.png
    ├── 04. Testando conexão Meta_Kali.png
    ├── 05. Utilizando nmap para enumeração.png
    ├── 06. Verificando se o FTP está conectado.png
    ├── 07. Criando as pastas projeto-medusa.png
    ├── 08. Resultado teste com lista.png
    ├── 09. Ataque dvwa 01.png
    ├── 10. Ataque dvwa 02.png
    ├── 11. Primeira tentativa.png
    ├── 12. Teste de senhas até dar certo.png
    ├── 13. Verificando modos da Medusa.png
    ├── 14. web_form medusa.png
    ├── 15. Mais testes com falsos positivos.png
    ├── 16. Tentativas com outras ferramentas.png
    ├── 17. Tentivas parte 2.png
    ├── 18. Falha.png
    └── 
```

---

## 1. Configuração do Ambiente

| Item | Configuração utilizada |
|---|---|
| Hipervisor | Oracle VirtualBox |
| Host (PC principal) | 8 GB de RAM (Windows) |
| VM Atacante | Kali Linux (`2 GB` de RAM) |
| VM Alvo | Metasploitable 2 (`Ubuntu 32-bit`, `1 CPU`, IP `192.168.56.101`, MAC `08:00:27:95:9F:8F`) |
| Rede | `Placa de rede exclusiva de hospedeiro (host-only)` — `VirtualBox Host-Only Ethernet Adapter` (apenas Adaptador 1 habilitado em ambas as VMs) |
| Backup | **Snapshot** criado após o boot limpo das configurações iniciais |

**Por que rede *Host-Only*?**  
Essa rede cria um isolamento privado entre o computador host e as VMs. Como o Metasploitable 2 é intencionalmente vulnerável, ele nunca deve ficar exposto à rede local ou à internet.

![Configuração de rede Host-Only](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/01.%20Criando%20Rede%20Host-Only.png)

---

## 2. Conectividade e Reconhecimento

### Teste de conectividade (`ping`)
Com os IPs identificados (`ifconfig` no Metasploitable 2 e `ip addr` no Kali), validei a comunicação entre as duas VMs:

```bash
ping -c 3 192.168.56.101
```

Resultado: `3 packets transmitted, 3 received, 0% packet loss` (latência média de ~3,9 ms).

![Teste de ping](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/04.%20Testando%20conex%C3%A3o%20Meta_Kali.png)

### Mapeamento de portas e serviços (`nmap`)
Para acelerar a verificação dos serviços principais (incluindo SSH por iniciativa própria), utilizei `-sV` com `-p` e salvei a saída em arquivo com `-oN`:

```bash
nmap -sV -p 21,22,80,139,445 -oN ~/projeto-medusa/evidencias/01-nmap-scan.txt 192.168.56.101
```

| Porta | Estado | Serviço | Versão identificada |
|---|---|---|---|
| `21/tcp` | open | ftp | `vsftpd 2.3.4` |
| `22/tcp` | open | ssh | `OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)` |
| `80/tcp` | open | http | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` |
| `139/tcp` | open | netbios-ssn | `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` |
| `445/tcp` | open | netbios-ssn | `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` |

![Scan do Nmap](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/05.%20Utilizando%20nmap%20pra%20enumera%C3%A7%C3%A3o.png)

---

## 3. Organização e Wordlists

Organizei o projeto no Kali usando `mkdir -p -v`:

```bash
mkdir -p -v ~/projeto-medusa/evidencias ~/projeto-medusa/wordlists
```

Criei *wordlists* simples em texto puro (uma entrada por linha, sem comandos ou espaços extras) para manter os testes rápidos e educativos:
- `wordlists/usuarios.txt`: 5 usuários de teste (`admin`, `useradmin`, `guest`, `root`, `msfadmin`).
- `wordlists/senhas.txt`: 5 senhas simples de laboratório.

---

## 4. Cenário 1 — FTP (Concluído com sucesso)

Antes de qualquer automação, validei manualmente se o serviço FTP estava respondendo:

```bash
ftp 192.168.56.101
```

O servidor retornou o banner `220 (vsFTPd 2.3.4)` e solicitou autenticação.

![Validação manual do FTP](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/06.%20Verificando%20se%20ftp%20est%C3%A1%20conectado.png)

Em seguida, consultei a ajuda e os módulos do Medusa (`medusa -h` e `medusa -d`) e realizei o teste com as *wordlists* criadas, no ambiente isolado.

Aquivo txt completo na pasta.

![Resultado do teste FTP](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/08.%20Resultado%20teste%20com%20lista.png)

---

## 5. Cenário 2 — Aplicação Web / DVWA (Investigação e Limitações)

### Observação do fluxo HTTP pelo DevTools
Ao abrir `http://192.168.56.101/dvwa/login.php` no Firefox do Kali e enviar propositalmente credenciais inválidas, observei pela aba **Network**:
- O navegador exibiu **`Not Secure`** (`http://`, sem criptografia TLS — credenciais trafegam em texto claro);
- O formulário envia uma requisição **`POST`** para `login.php` com os campos `username`, `password` e `Login`;
- O servidor responde com **`302 Found`** (redirecionamento para `login.php`, sem corpo HTML) seguido por um **`GET login.php`** (`200 OK`), exibindo a mensagem genérica **`Login failed`**;
- No painel interno (após login manual com `admin` / `password`), o **DVWA v1.0.7** apresentou **`Security Level: high`** e **`PHPIDS: disabled`**.

![Requisição POST no DevTools](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/10.%20Ataque%20dvwa%2002.png)
![Dados do formulário e login no DVWA](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/11.%20Primeira%20tentativa.png)
![Painel do DVWA](https://github.com/Raccoon-Ozzy/dio-lab-medusa-kali/blob/main/Simulando%20um%20Ataque%20de%20Brute%20Force%20de%20Senhas%20com%20Medusa%20e%20Kali%20Linux/12.%20Teste%20de%20senhas%20at%C3%A9%20dar%20certo.png)

### Tentativas de resolução e por que o Medusa gerou falsos positivos
Durante os testes contra `login.php` com o **Medusa v2.3**, enfrentei uma sequência de problemas técnicos que documentei como aprendizado:

1. **Módulo inadequado:** inicialmente usei o módulo `http` (voltado para autenticação HTTP direta, não formulários HTML), gerando `WARNING: Invalid method` e **falsos positivos em massa** (todas as combinações marcadas como `[SUCCESS]`).
2. **Descoberta do módulo correto:** consultando `medusa -d`, identifiquei o módulo específico **`web-form.mod` (v2.1)**.
3. **Divergência entre material/slide e versão instalada:** opções como `DIR`, `PAGE`, `FAIL` e `DENY-STRING` não foram reconhecidas pela versão `v2.3` instalada no Kali, resultando em `WARNING: Invalid method` e `error code 404` (página não encontrada).
4. **Formatação e sintaxe:** espaços ao redor de `=`, diferença entre maiúsculas e minúsculas (`Login.php` vs. `login.php` em servidor Linux), aspas extras e possíveis quebras de linha Windows (`CRLF`) ou linhas em branco em *wordlists* também afetam o envio e a leitura.
5. **Limitação estrutural no `login.php`:** mesmo com sintaxe ajustada, o redirecionamento **`302 Found`** (sem corpo HTML `200 OK`) e o comportamento de sessão/cookie (`security=high`) fazem ferramentas baseadas apenas em busca de texto de falha no corpo da resposta gerarem ruído ou falsos positivos.
6. **Validação manual:** ao testar `admin` / `password` diretamente no navegador, confirmei o acesso real ao painel (`You have logged in as 'admin'`).

### Alternativas estudadas durante a investigação
Para entender como lidar melhor com formulários web com redirecionamento `302` e cookies de sessão, estudei também:
- **Comparação por metadados HTTP** (status `302` vs. `200`, cabeçalho `Location` e tamanho da resposta), em vez de depender só de texto no HTML;
- Conceito de ferramentas visuais de interceptação (como Burp Suite) e automação com bibliotecas HTTP que gerenciam sessões e cookies.

*(Nota técnica: versões mais recentes do DVWA utilizam `user_token` anti-CSRF dinâmico em cada requisição; na VM utilizada neste laboratório — DVWA v1.0.7 — esse campo não foi identificado no HTML inspecionado, sendo registrado aqui apenas como referência conceitual de proteção web.)*

---

## 6. Troubleshooting Real (Erros Enfrentados e Soluções)

| Problema encontrado | Causa | Como foi resolvido |
|---|---|---|
| `Kernel panic - not syncing: IO-APIC + timer doesn't work` | VM criada como `Ubuntu 64-bit` com `I/O APIC` ativo, incompatível com o kernel antigo do Metasploitable 2 | Alterei para `Ubuntu (32-bit)`, desmarquei `I/O APIC` e mantive `1 CPU` |
| `This kernel requires the following features not present on the CPU: 0:6` | Recurso **PAE** desabilitado na VM 32-bit | Habilitei **`PAE/NX`** em *Sistema → Processador* |
| `No such file or directory` ao ler `usuarios.txt` | Terminal estava em `~` (`/home/ozzy`) após `cd ~`, enquanto os arquivos estavam em `~/projeto-medusa/wordlists` | Entendi a diferença entre **caminho relativo** e **caminho absoluto/completo** |
| Falsos positivos e `WARNING: Invalid method` no Medusa | Uso do módulo `http` em vez de `web-form` e opções incompatíveis com a versão `v2.3` | Investiguei com `medusa -d`, documentação local e validei manualmente no navegador |
| `error code 404` no teste web | Opções não reconhecidas fizeram a requisição não atingir `/dvwa/login.php` | Revise a diferença entre códigos HTTP (`200`, `302`, `404`) e a ajuda local da ferramenta |
| `externally-managed-environment` (PEP 668) e falha de DNS no `apt` | Proteção do Kali para pacotes Python globais + VM isolada sem internet externa | Usei a lição para confirmar que o isolamento **Host-Only** bloqueou acesso externo corretamente |

---

## 7. Recomendações de Mitigação

| Serviço / Vetor | Riscos observados | Medidas de defesa recomendadas |
|---|---|---|
| **FTP (`21/tcp`)** | Credenciais trafegam em texto claro; versão antiga (`vsftpd 2.3.4`); vulnerável a tentativas repetidas | Substituir por **SFTP/FTPS**, atualizar ou desativar o serviço se não for necessário, usar senhas fortes/únicas e aplicar **limitação de tentativas / bloqueio** (ex.: Fail2ban) |
| **Web / DVWA (`80/tcp`)** | Tráfego sem criptografia (`http://` — *Not Secure*); ausência de IDS ativo (`PHPIDS: disabled`) | Ativar **HTTPS (TLS)**, implementar ***rate limiting*** e bloqueio temporário após falhas, habilitar **MFA (autenticação em dois fatores)**, manter **mensagens de erro genéricas** (evita enumeração de usuários), usar proteção **anti-CSRF** e ativar WAF/IDS com monitoramento de logs |
| **Geral / Ambiente** | Uso de credenciais fracas ou padrão (`admin/password`, `msfadmin`) | Política de senhas fortes, princípio do menor privilégio, auditoria contínua de logs e revisão de serviços expostos (como SSH e SMB) |

---

## Referências

- [DIO — Digital Innovation One](https://dio.me)
- [Documentação oficial do Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Manual oficial do Nmap](https://nmap.org/book/)
- [Kali Linux](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Guia de Markdown do GitHub](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
