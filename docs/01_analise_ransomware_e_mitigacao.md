# Ransomware Simulado em Python: como funciona e como se proteger

## 1. Como o laboratório funciona na prática

No laboratório da DIO, a ideia foi entender a lógica básica de um sequestro de arquivos usando apenas uma pasta de testes isolada (`test_files/`). Dá para dividir o processo em quatro passos bem diretos:

1. **Geração da chave simétrica**
   - A biblioteca `cryptography` oferece o `Fernet`, que por baixo dos panos usa **AES-128 (modo CBC)** para criptografar o conteúdo e **HMAC-SHA256** para garantir que o arquivo não foi alterado.
   - No exercício, a chave fica salva localmente (`chave.key`) só para podermos reverter tudo depois e testar a restauração. Em ataques reais, é claro que isso não acontece: criminosos usam criptografia híbrida (simétrica + assimétrica) justamente para a chave não ficar disponível no computador da vítima.
2. **Busca dos arquivos (`os.walk`)**
   - O script percorre a pasta de testes de forma recursiva, mas pula a própria chave e o próprio código para não quebrar a execução no meio do caminho.
3. **Criptografia no próprio arquivo**
   - Os bytes originais são lidos, transformados em um token cifrado (que inclui *timestamp*) e gravados por cima do arquivo original. No fim, é criado um arquivo de aviso simulando a nota de resgate.
4. **Restauração**
   - Usando a chave certa, o `Fernet` valida primeiro o `HMAC-SHA256`. Se a assinatura bater, ele recupera o conteúdo original e devolve o arquivo ao estado anterior.

---

## 2. Como ferramentas de defesa (Blue Team) percebem isso

Antivírus modernos e **EDRs** não ficam mais só comparando hash de arquivo conhecido — eles olham o *comportamento* do processo. Nesse tipo de fluxo, vários sinais chamam atenção rápido:

- **Explosão de leitura/escrita e entropia alta:** o processo abre vários arquivos seguidos e regrava tudo quase instantaneamente com dados muito aleatórios (característica de conteúdo criptografado). Na entropia de Shannon, esse valor sobe perto de $8$ bits por byte:

$$
H(X) = -\sum_{i=0}^{255} p(x_i) \log_2 p(x_i)
$$

- **Arquivos-isca (*canary files*):** algumas soluções deixam arquivos "armadilha" escondidos nas pastas do usuário. Se um script desconhecido mexe neles, o EDR mata e isola o processo na hora.
- **Notas de resgate repetidas:** criação em sequência de arquivos `.txt` ou `.html` com texto padrão de extorsão espalhados em várias pastas.

---

## 3. O que realmente protege na prática

1. **Backup seguindo a regra 3-2-1-1-0**
   - **3** cópias dos dados, em **2** mídias diferentes, **1** fora do local principal (*offsite*), **1** cópia **offline ou imutável** (que o ransomware não consegue apagar nem criptografar) e **0** erros quando você testa a restauração.
2. **Travar pastas sensíveis e bloquear scripts soltos**
   - No Windows, ativar o *Controlled Folder Access* (Windows Defender) impede que programas não autorizados alterem seus documentos.
   - Em ambientes corporativos, limitar a execução de scripts vindos de `%TEMP%`, `%APPDATA%` e `Downloads` usando **AppLocker** ou **WDAC** corta boa parte dos ataques logo no início.
3. **Laboratório sempre isolado**
   - Qualquer teste de segurança tem que rodar dentro de uma **VM isolada**, com rede *Host-Only* ou desconectada, sem pasta compartilhada com a máquina real e com *snapshot* tirado antes de começar.
