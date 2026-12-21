# *Desafio-DIO-Malware*


> [!WARNING] Nota Ética e de Segurança
> Por boas práticas de segurança e conformidade com os Termos de Uso do GitHub, este portfólio prioriza a **documentação analítica e defensiva (Blue Team)**, sem disponibilizar artefatos maliciosos executáveis ou credenciais.

---

## Objetivos de Aprendizagem

O foco é entender de forma clara como funcionam:
- Mecânica conceitual de **Ransomware** (criptografia simétrica de arquivos) e **Keylogger** (captura de eventos de entrada e exfiltração);
- Identificar vulnerabilidades técnicas, falhas operacionais (como credenciais *hardcoded*) e vetores de engenharia social explorados por essas ameaças;
- Mapear **Indicadores de Comprometimento (IoCs)** e controles de prevenção, detecção, resposta e recuperação para ambientes corporativos e domésticos.

## Ransomware Simulado em Python: como funciona e como se proteger
1. Como o laboratório funciona na prática

No laboratório da DIO, a ideia foi entender a lógica básica de um sequestro de arquivos usando apenas uma pasta de testes isolada (test_files/). Dá para dividir o processo em quatro passos bem diretos:

Geração da chave simétrica
A biblioteca cryptography oferece o Fernet, que por baixo dos panos usa AES-128 (modo CBC) para criptografar o conteúdo e HMAC-SHA256 para garantir que o arquivo não foi alterado.
No exercício, a chave fica salva localmente (chave.key) só para podermos reverter tudo depois e testar a restauração. Em ataques reais, é claro que isso não acontece: criminosos usam criptografia híbrida (simétrica + assimétrica) justamente para a chave não ficar disponível no computador da vítima.
Busca dos arquivos (os.walk)
O script percorre a pasta de testes de forma recursiva, mas pula a própria chave e o próprio código para não quebrar a execução no meio do caminho.
Criptografia no próprio arquivo
Os bytes originais são lidos, transformados em um token cifrado (que inclui timestamp) e gravados por cima do arquivo original. No fim, é criado um arquivo de aviso simulando a nota de resgate.
Restauração
Usando a chave certa, o Fernet valida primeiro o HMAC-SHA256. Se a assinatura bater, ele recupera o conteúdo original e devolve o arquivo ao estado anterior.
2. Como ferramentas de defesa (Blue Team) percebem isso

Antivírus modernos e EDRs não ficam mais só comparando hash de arquivo conhecido — eles olham o comportamento do processo. Nesse tipo de fluxo, vários sinais chamam atenção rápido:

Explosão de leitura/escrita e entropia alta: o processo abre vários arquivos seguidos e regrava tudo quase instantaneamente com dados muito aleatórios (característica de conteúdo criptografado). Na entropia de Shannon, esse valor sobe perto de 
8
8 bits por byte:
𝐻
(
𝑋
)
=
−
∑
𝑖
=
0
255
𝑝
(
𝑥
𝑖
)
log
⁡
2
𝑝
(
𝑥
𝑖
)
H(X)=−
i=0
∑
255
	​

p(x
i
	​

)log
2
	​

p(x
i
	​

)
Arquivos-isca (canary files): algumas soluções deixam arquivos "armadilha" escondidos nas pastas do usuário. Se um script desconhecido mexe neles, o EDR mata e isola o processo na hora.
Notas de resgate repetidas: criação em sequência de arquivos .txt ou .html com texto padrão de extorsão espalhados em várias pastas.
3. O que realmente protege na prática
Backup seguindo a regra 3-2-1-1-0
3 cópias dos dados, em 2 mídias diferentes, 1 fora do local principal (offsite), 1 cópia offline ou imutável (que o ransomware não consegue apagar nem criptografar) e 0 erros quando você testa a restauração.
Travar pastas sensíveis e bloquear scripts soltos
No Windows, ativar o Controlled Folder Access (Windows Defender) impede que programas não autorizados alterem seus documentos.
Em ambientes corporativos, limitar a execução de scripts vindos de %TEMP%, %APPDATA% e Downloads usando AppLocker ou WDAC corta boa parte dos ataques logo no início.
Laboratório sempre isolado
Qualquer teste de segurança tem que rodar dentro de uma VM isolada, com rede Host-Only ou desconectada, sem pasta compartilhada com a máquina real e com snapshot tirado antes de começar.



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
 
 ---
    









