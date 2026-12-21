# *Desafio-DIO-Malware*


> [!WARNING] Nota Ética e de Segurança
> Por boas práticas de segurança e conformidade com os Termos de Uso do GitHub, este portfólio prioriza a **documentação analítica e defensiva (Blue Team)**, sem disponibilizar artefatos maliciosos executáveis ou credenciais.

---

## Objetivos de Aprendizagem

O foco é entender de forma clara como funcionam:
- Mecânica conceitual de **Ransomware** (criptografia simétrica de arquivos) e **Keylogger** (captura de eventos de entrada e exfiltração);
- Identificar vulnerabilidades técnicas, falhas operacionais (como credenciais *hardcoded*) e vetores de engenharia social explorados por essas ameaças;
- Mapear **Indicadores de Comprometimento (IoCs)** e controles de prevenção, detecção, resposta e recuperação para ambientes corporativos e domésticos.

  ---
  ## Mecanica Estudada - Keylogger
   O modulo aborda como ameaças voltadas ao furto de credenciais e informações sigilosas( infostealers/keyloogers) capturando entradas de usuários e trasmiti-las para fora do perímetro:
  
   ### 1. **Interceptação de dados do Teclado:**
    - Foi Utilizado Bibliotecas de Automação/acessibilidade em espaço de usuário(como `pynput`) que registra listeners nas APIs de janela do Sistema Operacional(Windows Linux, Kali Linux)para receber eventos on_press.
    - O tratamento do código diferenciava teclas imprimiveis ( `key.char`) de teclas de controle (`Space`, `Enter`, `Backspace`, `Esc`) e ignora teclas modificadoras isoladas (`Shift`, `Ctrl`, `Alt`).
      
  ### 2. **Ocultação de Janela no Windows (`.pyw`):**
   - A associação da extensão`.pyw` ao executável `pythonw.exe` suprime a criação de janela de console (`stdout`/`stderr`), porém **o processo permanece totalmente visível** na árvore de processos do sistema operacional (Gerenciador de Tarefas, *Sysinternals Process Explorer* e telemetria de EDR).
     
  ### 3. Canal Exfiltração via SMPT/TLS
    - Foram utilizados temporizadores combinados biblioteca `smtplib` para enviar periodicamente e-mails com os buffers de teclas para o atacante.
 
  ### 4. Análise de Segurança de Código

  > [!TIP] Lição Crítica de Segurança de Aplicações
  > Durante a revisão estática do material de referência do curso, observa-se uma lição fundamental de **DevSecOps**:
  > - **Risco de Credenciais *Hardcoded*:** embutir endereços de e-mail e *App Passwords* diretamente no código-fonte permite que qualquer analista de resposta a incidentes (ou varredura automatizada como o *GitHub Secret Scanning*) extraia imediatamente a credencial em texto claro.
  > - **Boa Prática Defensiva:** em projetos legítimos de automação e envio de notificações, segredos nunca devem constar no código ou no histórico Git; devem ser injetados via cofres de segredos ou variáveis de ambiente (`os.getenv`), acompanhados de regras estritas no `.gitignore` e *pre-commit hooks* de detecção de segredos (ex.: `gitleaks`).

  ### 5. Mitigação
  
  1. **Autenticação Multifator (MFA):**
     -Mesmo que a senha seja vazada por keylogger ou dentre outras formas, o uso de **MFA** (FIDO2/Passkeys ou TOTP)  impede a reutilização direta da credencial capturada de ter final trágico.
     
  3. **Filtragem de Egresso (*Egress Firewalling*):**
     -A restrição de estações de usuários com permissão para abrir conexões diretas de saída nas portas `25`, `465` ou `587` para servidores SMTP externos na Internet. O bloqueio no firewall de borda neutraliza imediatamente esse canal de exfiltração.
 
     
  5. **Auditoria de Processos e Persistência:**//
     -Monitoramento de instâncias inesperadas de `python.exe` / `pythonw.exe` em máquinas que não são de desenvolvimento, verificação de chaves de inicialização (`Run` / `RunOnce`, Tarefas Agendadas, pasta *Startup*) via **Sysinternals Autoruns** e políticas de *Application Allowlisting*.
 
     
  7.  **Isolamento de Entrada Sensível:**
     -Uso de gerenciadores de senhas com preenchimento protegido / extensão autenticada (evitando digitação manual de senhas longas no teclado) e atualização constante do sistema operacional e agentes de segurança(Antivirus).
    









