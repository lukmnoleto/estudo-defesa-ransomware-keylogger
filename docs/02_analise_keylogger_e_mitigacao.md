# Análise Conceitual: Keylogger Simulado, Riscos de Exfiltração e Defesas

## 1. Visão Geral da Mecânica Estudada

O segundo módulo do laboratório aborda como ameaças voltadas ao furto de informações (*infostealers* / *keyloggers*) capturam entradas do usuário e tentam transmiti-las para fora do perímetro:

1. **Interceptação de Eventos de Teclado:**
   - Bibliotecas de automação/acessibilidade em espaço de usuário (como `pynput`) registram *listeners* nas APIs de janela do sistema operacional (ex.: `SetWindowsHookEx` no Windows ou X11/evdev no Linux) para receber eventos `on_press`.
   - O tratamento diferencia caracteres imprimíveis (`key.char`) de teclas de controle (`Space`, `Enter`, `Backspace`, `Esc`) e ignora teclas modificadoras isoladas (`Shift`, `Ctrl`, `Alt`).
2. **Ocultação de Janela no Windows (`.pyw`):**
   - A associação da extensão `.pyw` ao executável `pythonw.exe` suprime a criação de janela de console (`stdout`/`stderr`), porém **o processo permanece totalmente visível** na árvore de processos do sistema operacional (Gerenciador de Tarefas, Sysinternals Process Explorer e telemetria de EDR).
3. **Canal de Exfiltração via SMTP/TLS:**
   - Uso de temporizadores em *threads* (`threading.Timer`) combinados com `smtplib` (`STARTTLS` na porta `587`) para despachar periodicamente buffers acumulados em memória.

---

## 2. Análise de Segurança de Código (OPSEC e DevSecOps)

Durante a revisão do material de referência do curso, observa-se uma lição fundamental de **Segurança de Aplicações**:

- **Risco de Credenciais Hardcoded:** embutir endereços de e-mail e *App Passwords* diretamente no código-fonte permite que qualquer analista de resposta a incidentes (ou varredura automatizada como o *GitHub Secret Scanning*) extraia imediatamente a credencial em texto claro.
- **Boa Prática Defensiva:** em projetos legítimos de automação e envio de notificações, segredos nunca devem constar no código ou no histórico Git; devem ser injetados via cofres de segredos ou variáveis de ambiente (`os.getenv`), acompanhados de regras estritas no `.gitignore` e *pre-commit hooks* de detecção de segredos (ex.: `gitleaks`).

---

## 3. Como Detectar e Mitigar (Blue Team)

1. **Autenticação Multifator (MFA):**
   - Mesmo que uma senha estática seja digitada em um endpoint comprometido, o uso de **MFA** (preferencialmente FIDO2/Passkeys ou TOTP) impede a reutilização direta da credencial capturada.
2. **Filtragem de Egresso (Egress Firewalling):**
   - Estações de usuários finais não devem ter permissão para abrir conexões diretas de saída nas portas `25`, `465` ou `587` para servidores SMTP externos na Internet. O bloqueio no firewall de borda neutraliza imediatamente esse canal de exfiltração.
3. **Auditoria de Processos e Persistência:**
   - Monitoramento de instâncias inesperadas de `python.exe` / `pythonw.exe` em máquinas que não são de desenvolvimento, verificação de chaves de inicialização (`Run` / `RunOnce`, Tarefas Agendadas, pasta *Startup*) via **Sysinternals Autoruns** e políticas de *Application Allowlisting*.
4. **Isolamento de Entrada Sensível:**
   - Uso de gerenciadores de senhas com preenchimento protegido / extensão autenticada (evitando digitação manual de senhas longas no teclado) e atualização constante do sistema operacional e agentes de segurança.
