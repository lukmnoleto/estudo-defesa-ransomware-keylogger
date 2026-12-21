# Estudo de Defesa contra Ransomware e Keylogger (Python)

> [!WARNING]
> **Nota Ética e de Segurança:** Por boas práticas de segurança e conformidade com os Termos de Uso do GitHub, este repositório prioriza a **documentação analítica, evidências visuais de laboratório e medidas defensivas (Blue Team)**. Não são publicados artefatos maliciosos executáveis, chaves criptográficas ou credenciais.

---

## Objetivos de Aprendizagem

- Compreender a mecânica conceitual de **Ransomware** (criptografia simétrica de arquivos) e **Keylogger** (captura de eventos de entrada e exfiltração);
- Identificar vulnerabilidades técnicas, falhas operacionais (como credenciais *hardcoded*) e vetores de engenharia social explorados por essas ameaças;
- Mapear **Indicadores de Comprometimento (IoCs)** e controles de prevenção, detecção, resposta e recuperação para ambientes corporativos e domésticos.

---

## Estrutura do Repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── images/
│   ├── arquivos-pos-encrypt.png
│   ├── run-decrypt.png
│   └── arquivos-pos-decrypt.png
└── docs/
    ├── 01_analise_ransomware_e_mitigacao.md
    └── 02_analise_keylogger_e_mitigacao.md
```

---

## 1. Ransomware Simulado em Python

### 1.1 Como o laboratório funciona na prática

No laboratório da DIO, a ideia foi entender a lógica básica de um sequestro de arquivos usando apenas uma pasta de testes isolada (`Text_files/`), em quatro passos:

1. **Geração da chave simétrica**
   - A biblioteca `cryptography` oferece o `Fernet`, que usa **AES-128 (modo CBC)** para criptografar e **HMAC-SHA256** para validar integridade.
   - No exercício, a chave fica salva localmente (`chave.key`) apenas para testar a restauração. Em ataques reais, usa-se criptografia híbrida (simétrica + assimétrica) para impedir a recuperação local.
2. **Busca dos arquivos (`os.walk`)**
   - O script percorre a pasta de testes recursivamente, pulando a própria chave e o próprio código.
3. **Criptografia no próprio arquivo**
   - Os bytes originais são cifrados (com *timestamp*) e regravados por cima do arquivo, gerando em seguida uma nota de aviso simulada.
4. **Restauração**
   - Com a chave certa, o `Fernet` valida o `HMAC-SHA256` e devolve os bytes originais.

### 1.2 Evidências do Laboratório

**1. Arquivos de teste após criptografia (`Fernet`):**

![Arquivos de teste após criptografia](images/arquivos-pos-encrypt.png)

**2. Execução do processo de descriptografia com validação `InvalidToken`:**

![Execução da descriptografia](images/run-decrypt.png)

**3. Arquivos de teste restaurados ao conteúdo original fictício:**

![Arquivos de teste restaurados](images/arquivos-pos-decrypt.png)

### 1.3 Como o Blue Team detecta

Antivírus modernos e **EDRs** monitoram o *comportamento* do processo:

- **Alta taxa de leitura/escrita e entropia elevada:** dados cifrados elevam a entropia de Shannon para perto de 8 bits por byte:

$$
H(X) = -\sum_{i=0}^{255} p(x_i) \log_2 p(x_i)
$$

- **Arquivos-isca (*canary files*):** alteração em arquivos armadilha dispara bloqueio e isolamento automático pelo EDR.
- **Notas de resgate repetidas:** criação em sequência de arquivos `.txt` ou `.html` com texto padrão de extorsão.

### 1.4 O que protege na prática

1. **Backup 3-2-1-1-0:** 3 cópias, 2 mídias diferentes, 1 *offsite*, 1 **offline/imutável** e 0 erros em testes de restauração.
2. **Travar pastas e scripts:** ativar *Controlled Folder Access* (Windows Defender) e restringir execução em `%TEMP%`, `%APPDATA%` e `Downloads` via **AppLocker** ou **WDAC**.
3. **Laboratório isolado:** rodar sempre em **VM** com rede *Host-Only* ou desconectada, sem pasta compartilhada e com *snapshot* prévio.

- **Aprofundamento:** [docs/01_analise_ransomware_e_mitigacao.md](docs/01_analise_ransomware_e_mitigacao.md)

---

## 2. Keylogger Simulado em Python

### 2.1 Interceptação de teclas

- Bibliotecas em espaço de usuário (como `pynput`) registram *listeners* nas APIs do sistema operacional (Windows/Linux) para capturar eventos `on_press`.
- Diferenciam teclas imprimíveis (`key.char`) de teclas de controle (`Space`, `Enter`, `Backspace`, `Esc`) e ignoram modificadores isolados (`Shift`, `Ctrl`, `Alt`).

### 2.2 Ocultação de janela (`.pyw`)

- Executar com `pythonw.exe` apenas esconde a janela de console (`stdout`/`stderr`). O processo **continua visível** no Gerenciador de Tarefas, no *Process Explorer* e na telemetria de EDR.

### 2.3 Exfiltração via SMTP/TLS

- Temporizadores em *threads* junto com `smtplib` (`STARTTLS`, porta `587`) enviam periodicamente os buffers acumulados.

### 2.4 Lição de DevSecOps

> [!TIP]
> **Risco de credenciais *hardcoded*:** embutir e-mail e *App Passwords* no código permite extração imediata em análise estática ou *Secret Scanning*. Segredos devem ficar em variáveis de ambiente (`os.getenv`) ou cofres, com `.gitignore` e *pre-commit hooks* (ex.: `gitleaks`).

### 2.5 Mitigação

1. **MFA (FIDO2/Passkeys ou TOTP):** impede reutilização direta de senhas capturadas.
2. **Filtragem de egresso (*egress filtering*):** bloquear saída direta nas portas `25`, `465` e `587` para estações de usuário.
3. **Auditoria de processos e persistência:** monitorar `python.exe`/`pythonw.exe` inesperados e revisar `Run`/`RunOnce`, Tarefas Agendadas e *Startup* com **Sysinternals Autoruns**.
4. **Gerenciador de senhas:** evita digitação manual de senhas longas e mantém o SO/EDR atualizados.

- **Aprofundamento:** [docs/02_analise_keylogger_e_mitigacao.md](docs/02_analise_keylogger_e_mitigacao.md)

---

## Autor

**Lucas Marques Noleto** — [GitHub](https://github.com/lukmnoleto)
